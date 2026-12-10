## Tasks e PRs da Ereemby

Vale para qualquer agente (Claude Code, Traycer, harness próprio) e para pessoas.

- As tasks moram em `ereemby/tasks`. A regra é o `PADRAO.md` de lá. Leia com:
  `gh api repos/ereemby/tasks/contents/PADRAO.md -H "Accept: application/vnd.github.raw"`
- Todo trabalho começa numa task. Sem task, crie uma pelo formulário (Task, Feature ou Bug), seguindo o PADRAO.md.
- Branch: `<numero-da-task>-<resumo-curto>`. Ex.: `29-status-do-cache`.
- A descrição do PR começa com `Closes ereemby/tasks#<numero>` (fecha a task no merge) ou `Parte de ereemby/tasks#<numero>` (só cita). Sem isso, o check "Task ligada" reprova.
- Preencha o modelo do PR: o que mudou, como testou, print se mudou tela.
- Abra o PR (fora de rascunho) só quando estiver pronto para revisão: abrir o PR ligado leva a task para "Em revisão" no quadro.
- Mudou uma rota da API? Mude a spec (`api/*.openapi.yaml`) no mesmo PR.
