# AGENTS.md

## Mandatory development checklist
Before claiming a task is complete, run and confirm all relevant checks:

- [ ] Lint/format validation if a linter or formatter is configured
- [ ] `dotnet build SocOps/SocOps.csproj`
- [ ] `dotnet test` (if tests exist for the change)
- [ ] Manual app verification in the browser at http://localhost:5166 when UI behavior changes

## Project snapshot
This repo is a Blazor WebAssembly app called Soc Ops: a social bingo game for in-person mixers. It targets .NET 10 and keeps the frontend lightweight with a small service layer and static question data.

## Key paths
- `SocOps/Program.cs` — startup and DI
- `SocOps/App.razor` — app shell
- `SocOps/Pages/` — screens
- `SocOps/Components/` — board, modal, and tile UI
- `SocOps/Services/` — game state and logic
- `SocOps/Data/Questions.cs` — bingo prompt data
- `SocOps/wwwroot/css/app.css` — shared utility CSS

## Run locally
```bash
cd SocOps
dotnet build
dotnet run
```

Local app URL: http://localhost:5166

## Working rules for agents
- Match the existing Blazor component structure and naming in `Pages` and `Components`.
- Keep gameplay logic in `Services`; keep Razor focused on rendering.
- Prefer the custom utility classes in `SocOps/wwwroot/css/app.css` before adding new styling systems.
- Do not introduce framework churn or broad architecture changes for small fixes.
- Treat `workshop/` as reference material for lab flow, not production code.

## Helpful references
- [README.md](README.md)
- [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
- [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md)

## Notes
- Verify the machine is on .NET 10 before debugging build issues.
- Keep the UX polished and readable; social bingo interactions should stay clear and accessible.
