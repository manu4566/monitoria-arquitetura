# MonitoriaBase

App de console (in-memory) para gestão de monitoria.

## Comandos

Rodar a partir da raiz do projeto (onde está `MonitoriaBase.sln`):

```bash
dotnet run --project src/MonitoriaBase
```

Antes de dar uma mudança por concluída, rode `dotnet build` e `dotnet test`.

## Arquitetura (não violar)

- `Models/` não depende de nada do projeto. Nunca importe `Services/` ou `Helpers/` em `Models/`.
- `Services/` depende só de `Models/` e de **interfaces** de outros serviços.
- `Program.cs` é o único lugar que instancia serviços concretos (`new ...Service()`). Em qualquer outro lugar, receba a interface pelo construtor.
- Todo serviço novo tem sua interface `I<Nome>Service` em `Services/`.

## Convenções

- Código, identificadores e comentários em **inglês**.
- Mensagens de exceção e texto exibido ao usuário em **português**.
- Campos privados: `_camelCase` + `readonly`, no topo da classe. Métodos privados no final.
- Namespaces com file-scoped (`namespace MonitoriaBase.Models;`).
- Construtor valida dependências: `x ?? throw new ArgumentNullException(nameof(x))`.
- Testes (xUnit): `Metodo_Condicao_ResultadoEsperado`.

## Tratamento de erro

- Erro de domínio (serviços e modelos): lance `ArgumentException` com `nameof(param)`.
- Validação de entrada do console (`ConsoleHelper`): retorne `bool` no padrão `TryParse...`/`Validate...`. Não lance exceção.

## Armadilhas

- Mensagens de exceção em `Services/` e `Models/` ainda estão em inglês. Código novo deve usar português; não copie o idioma das mensagens existentes.
- O `README.md` está desatualizado (não lista `Feedback`, `FeedbackService`, `Helpers/`). Confie no código, não nele.
