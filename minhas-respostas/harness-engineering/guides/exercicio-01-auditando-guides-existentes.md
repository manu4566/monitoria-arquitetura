# 🟢 Exercício 1 (Guides): Auditando Guides Existentes

**Projeto auditado:** `ferramentas-ia/spec-kit/codigo-exemplo/projeto-base/` (MonitoriaBase)

---

## 🧠 Conceitos-chave da conversa

| Conceito | Resumo |
|---|---|
| **Guide** (feedforward) | Direciona o agente **antes** de agir. Persistente, versionado, vale para toda sessão. |
| **Sensor** (feedback) | Detecta **depois** que o agente agiu (compilador, linter, testes, CI). |
| **Agente = pessoa nova sem memória** | Toda sessão começa do zero. Regra que não está escrita onde ele lê, para ele não existe. |
| **Auditar antes de escrever** | Mede-se o que existe para não duplicar, contradizer nem documentar o que o compilador já garante. |
| **Guide desatualizado é pior que nenhum** | Sem guide o agente explora o código e descobre a verdade. Com guide errado, segue a mentira com confiança. |
| **Guide é dívida de manutenção** | Documente o que o código **não** mostra (porquê, regras, convenções), não o que ele já mostra (lista de arquivos). |
| **README ≠ guide para agente** | README responde "o que é o projeto". Guide responde "o que preciso saber para **não errar** ao mexer aqui". |

---

## 🗺️ Parte 1: Mapa de guides existentes

| Guide | Força | Fraqueza |
|---|---|---|
| `README.md` | Comandos (`dotnet run/test/build`), visão geral, contrato do `IMonitoriaService` | **Desatualizado** e sem convenções (ver abaixo) |
| `.csproj` (`Nullable`, `ImplicitUsings`) | Contrato de nulidade e usings | Só cobre isso |
| Estrutura de pastas | Separação `Models/Services/Helpers` | Não explica as regras |
| Nomes e testes | Padrão `Metodo_Condicao_Resultado` | Implícito, precisa ser descoberto |
| `CLAUDE.md`, `AGENTS.md`, `.editorconfig`, `Directory.Build.props`, `.ruleset`, `global.json` | n/a | **Não existem** |

### README: o que documenta e o que está desatualizado

- Documenta: descrição, objetivo, estrutura de pastas, como rodar, operações do `IMonitoriaService`.
- Categorias: tem **comandos** e **arquitetura superficial**, mas **zero convenções**.
- Desatualizado em relação ao código real:

| README diz | Código real tem a mais |
|---|---|
| `Models/`: 3 arquivos | `Feedback`, `EvaluationStatus`, `SeedDataResult`, `ConsoleAttemptView`, `ConsoleFeedbackView` |
| `Services/`: só `IMonitoriaService`/`MonitoriaService` | `IFeedbackService`, `FeedbackService` (feature de feedback inteira) |
| Sem `Helpers/` | `ConsoleHelper.cs` |
| Testes: só `MonitoriaServiceTests` | `FeedbackServiceTests`, `ConsoleHelperTests` |

**Risco:** um agente que confiasse só no README concluiria que não existe sistema de feedback e poderia recriá-lo do zero com nomes diferentes.

### O que são os arquivos de configuração buscados

| Arquivo | O que faz |
|---|---|
| `.editorconfig` | Estilo de código: indentação, convenções de nome. Lido por IDE e `dotnet format`. |
| `Directory.Build.props` | MSBuild: configurações aplicadas a **todos** os projetos abaixo (ex.: `Nullable`, `TreatWarningsAsErrors`). |
| `.ruleset` | Formato antigo de regras de analisadores Roslyn (severidade de cada regra). |
| `global.json` | Fixa a versão do SDK do .NET. |

### `Nullable=enable`: guide **e** sensor, em papéis diferentes

- A configuração `<Nullable>enable</Nullable>` é o **guide**: declara o contrato ("`string` nunca é null, `string?` pode ser") antes do código existir.
- O warning do compilador é o **sensor**: detecta depois que o contrato foi quebrado.
- Mesmo mecanismo, duas metades. Observação: gera **warning**, não erro, pois não há `TreatWarningsAsErrors`.

### Testes e nomes como guides

- Testes são **especificação executável** e ensinam comportamento (ex.: lança `ArgumentException` para ID inválido).
- ⚠️ **Correção:** eu havia dito que o padrão era Given/When/Then. **Não é.** O padrão real é `Metodo_Condicao_ResultadoEsperado`, ex.: `MarkExerciseAsCompleted_WithInvalidStudentId_ThrowsArgumentException`.
- Lição: **não escreva no guide uma convenção que você não conferiu.** Isso ensinaria o agente errado.
- Limite: testes não explicam o **porquê** nem **onde colocar código novo**, e o agente só os lê se tiver motivo para abrir.

---

## 🔍 Parte 2: Lacunas (convenções implícitas)

1. **Direção de dependência:** `Models` não depende de nada; `Services` só depende de `Models` e de interfaces; `Helpers` depende de `Models`; `Program` é o *composition root*.
2. **Dependência por interface:** `FeedbackService` recebe `IMonitoriaService` (interface) pelo construtor, com `?? throw new ArgumentNullException(...)`.
3. **Nomenclatura:** campos privados `_camelCase` + `readonly`, no topo da classe; métodos privados no final; interfaces `I...Service`; testes `Metodo_Condicao_Resultado`.
4. **Tratamento de erro:** exceção (`ArgumentException` com `nameof(param)`) para erro de domínio em serviços/modelos; retorno `bool` (`TryParse...`, `Validate...`) para validação de entrada no `ConsoleHelper`. **Duas convenções coexistem.**
5. **Idioma:** código e comentários em inglês, texto de tela em português. **Regra indefinida** para mensagens de exceção: inglês nos serviços (`"Student ... not found."`), português no helper (`"Status inválido"`).

---

## 🧭 Sensores por lacuna

| Lacuna | Sensor existe hoje? | Poderia ter sensor? | Prioridade no guide |
|---|---|---|---|
| 1. Direção de dependência | **Não** | Sim: teste de arquitetura (ex.: NetArchTest) ou separar em projetos | Alta |
| 2. Dependência por interface | **Não** | Pouco: exigiria regra customizada | Alta |
| 3. Nomenclatura | **Não** | **Sim**, bem: regras de nome no `.editorconfig` | Média (guide pode só apontar para o `.editorconfig`) |
| 4. Tratamento de erro | **Não** | Quase nada (decisão de design) | Alta |
| 5. Idioma | **Não** | Quase nada (decisão de design) | Alta |

### ⚠️ Correção: "o compilador impede dependência circular"

- Vale **entre projetos** (`.csproj`).
- Aqui `Models/`, `Services/` e `Helpers/` são **pastas de um único projeto**. Um `using MonitoriaBase.Services;` dentro de `Models/` **compila sem erro**.
- Lição: regra de arquitetura que **parece protegida e não está**.

---

## 💭 Reflexões

**Se um agente trabalhasse aqui sem guide, quais erros provavelmente cometeria?**
Os que **compilam e não têm sensor**: escolher um idioma/estratégia de erro por conta própria (4 e 5), instanciar a classe concreta em vez da interface (2), importar `Services` em `Models` (1) e usar outro padrão de nome (3). Ele não erra, ele **escolhe**, e a escolha pode divergir do projeto sem ninguém notar.

**Lacuna com sensor ainda precisa virar guide?**
Em geral sim, com prioridade menor: o sensor avisa que errou, o guide evita o erro. Quando o feedback é caro ou tardio (build lento, CI longo), um guide de uma linha economiza iterações. Não gaste o guide repetindo o que o compilador já grita claramente. Um linter **só cobra o que alguém ensinou a ele**: sem `.editorconfig`, não há nada para cobrar.

---

## ✅ Critérios de sucesso

- [x] Mapeei o que funciona como guide no projeto, mesmo informalmente
- [x] Tenho uma lista concreta de 5 lacunas para o Exercício 2

## ➡️ Para o Exercício 2 (escrever o `CLAUDE.md`)

Prioridade: lacunas **1, 2, 4 e 5** (alta, sem sensor). Na nomenclatura (3), apontar para um `.editorconfig` em vez de repetir as regras. Antes de escrever, decidir (e registrar) qual idioma vale para mensagens de exceção e quando usar exceção vs `bool`.
