# 🟡 Exercício 2 (Guides): Escrevendo um CLAUDE.md

**Projeto:** `ferramentas-ia/spec-kit/codigo-exemplo/projeto-base/` (MonitoriaBase)
**Resultado:** `projeto-base/CLAUDE.md`

---

## 🧠 Conceitos-chave da conversa

| Conceito | Resumo |
|---|---|
| **Mínimo possível, máximo necessário** | O guide cobre o que o agente erra com frequência, não tudo o que o projeto tem. |
| **Cortar o que o agente infere** | Nome de métodos, versão do .NET e comandos genéricos (`dotnet build`) o agente descobre pelo código ou já conhece. |
| **Guide orienta, não garante** | O agente lê e decide seguir. Nada o obriga a rodar o que está escrito. |
| **Lacuna do pedido ≠ lacuna do guide** | Decisão que depende do caso (ex.: `init` ou `set`) é do pedido. Regra que vale sempre é do guide. |
| **Carregamento do CLAUDE.md** | Pastas **acima** da sessão carregam na inicialização. Pastas **abaixo** só carregam sob demanda, quando o agente mexe em arquivos de lá. |

---

## 🏗️ Parte 1: Estrutura do guide

O `CLAUDE.md` cobre as 4 seções pedidas, mais uma de tratamento de erro:

| Seção | O que registra |
|---|---|
| **Comandos** | Só o `dotnet run --project src/MonitoriaBase` (caminho específico do projeto), a pasta de onde rodar e a regra "rode build e test antes de concluir". |
| **Arquitetura (não violar)** | `Models/` não depende de `Services/` nem `Helpers/`. Só `Program.cs` instancia serviços concretos. Todo serviço tem interface `I<Nome>Service`. |
| **Convenções** | Código em inglês, mensagens ao usuário em português, campos privados `_camelCase` + `readonly`, namespace file-scoped, validação no construtor, padrão de nome de teste. |
| **Tratamento de erro** | `ArgumentException` com `nameof` nos serviços e modelos. `bool` no padrão `TryParse...`/`Validate...` no console. |
| **Armadilhas** | Mensagens de exceção antigas estão em inglês (não copiar). O `README.md` está desatualizado (confiar no código). |

---

## 🔍 Parte 2: Teste na prática

**Pedido feito ao Claude Code:** "adicione uma propriedade `Bio` opcional ao `Student`".

**O que aconteceu:** ele alterou **uma linha** em `Models/Student.cs`:

```csharp
public string? Bio { get; set; }
```

**O que respeitou**
- Mexeu só no `Student`, sem tocar em testes, console ou README.
- Usou `string?`, coerente com `Nullable` habilitado.
- Não inventou validação e ofereceu criar uma se eu quisesse.
- Rodou `dotnet build` (0 erros).

**O que o guide não cobria**
1. **`init` ou `set`:** ele usou `set` na `Bio`, enquanto `Name` e `Email` são `init`. A escolha foi razoável (a bio é opcional e fora do construtor, então só dá para preencher depois), mas quebrou o padrão visual da classe.
2. **`dotnet test` não foi rodado:** o guide dizia **como** rodar, mas não **quando**.

### Lacuna do pedido ou do guide?

| Caso | Lacuna de | Por quê | Ação |
|---|---|---|---|
| `init` vs `set` | **Pedido** | Se um campo pode mudar depois é decisão por campo, não regra do projeto. Escrever no guide ficaria errado em metade dos casos. | Dizer no pedido: "mutável depois da criação". |
| Quando rodar o teste | **Guide** | É regra que vale para toda mudança. | Acrescentei: "Antes de dar uma mudança por concluída, rode `dotnet build` e `dotnet test`." |

**Build ou test?** O build pega erro de compilação. O test pega erro de **comportamento** (compila, mas faz a coisa errada). No caso do `Bio` o build bastava, mas em geral só o teste mostra que nada quebrou sem eu perceber.

---

## 💭 Reflexões

### O CLAUDE.md ficou mais perto de "documentação completa" ou de "mínimo necessário"?

**Mínimo necessário.** Já estava enxuto, e no teste real o agente seguiu as convenções sem erro.

### Se eu cortasse 50%, o que sobraria?

Não cortaria muita coisa, mas o critério foi: **tirar o que o agente já sabe ou infere do código**.

| Cortei | Por quê |
|---|---|
| `.NET 8` na descrição | O `.csproj` já diz. |
| `dotnet build` e `dotnet test` na lista de comandos | Ele já conhece. Ficam só na frase "antes de concluir". |
| Exemplo do nome de teste (`SubmitFeedback_...`) | O agente lê os testes existentes. Mantive a **regra** `Metodo_Condicao_ResultadoEsperado`, porque sem testes ele não adivinharia o padrão. |
| "Nada no compilador impede essas violações" | É o **porquê**, não uma regra nova. Removê-la não muda o comportamento, as regras continuam dizendo o que fazer. |

**Mantive** o `dotnet run --project src/MonitoriaBase` porque o caminho é específico do projeto e o agente teria que descobri-lo.

---

## 🔗 Ligação com os próximos módulos

- **Guide é sugestão, não garantia.** Hoje o teste roda só se o agente lembrar e obedecer. O compilador também só trabalha se alguém o chamar.
- **Ideia para hooks:** um hook que roda `dotnet test` ao final do turno ou antes do commit, em vez de depender da memória do agente. Ainda assim eu manteria a linha no guide, para o agente entender **por que** o hook barrou e como corrigir.
- **Ideia para sensores:** a regra "`Models/` não depende de `Services/`" vive só no guide, porque tudo é um único projeto. Um sensor (teste de arquitetura) a verificaria automaticamente.

---

## ✅ Critérios de sucesso

- [x] `CLAUDE.md` criado, cobrindo as 4 seções da Parte 1
- [x] Testado com um pedido real ao Claude Code (`Bio` no `Student`)
- [x] Nada duplica o que linter ou compilador já garante (cortei o que o agente infere)
