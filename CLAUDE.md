@AGENTS.md

<!-- supercerebro:inicio -->
## SuperCerebro

Este projeto (`skills`) usa o SuperCerebro, a memória central de todos os projetos do Fernando. As regras completas chegam no início da sessão. Se você não as recebeu (subagente, outra ferramenta), valem estas e o manual: `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/00 Painel/Manual do SuperCerebro.md`.

- **Antes de abrir ou varrer o código**, rode `node C:/Users/ferna/Downloads/Projetos/SuperCerebro/sistema/consultar.mjs '<pergunta>' --projeto skills`. Traz decisões, memórias, docs e o mapa do código (arquivos prováveis, com funções e linha). Abra os arquivos apontados; Grep, Glob e Explore no repositório inteiro só se eles não bastarem.
- **Mapa do código fora do assunto?** Repita com `--codigo '<nomes de função, arquivo ou tabela>'`.
- **Ao delegar para um subagente**, diga o assunto com os nomes certos: no Claude Code, a consulta entra sozinha no fim do pedido (bloco `<supercerebro>`). Em outra ferramenta, ou se ela não vier, ponha no prompt a resposta da consulta e esse comando.
- **Se você é o subagente**, comece pelo bloco `<supercerebro>` do seu pedido e abra os arquivos que ele aponta.
- **Memórias e decisões** deste projeto: `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/10 Projetos/Meta/Skills/Memorias` e `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/10 Projetos/Meta/Skills/Decisoes`. Segredos nunca entram lá.
- **Use as skills, os agentes e os padrões que já existem** antes de criar algo novo. Entrega relevante passa por um revisor independente (skill `revisao-em-par`).
- **Git**: branch por pedido a partir de `origin/develop`, numa worktree, e PR para `develop`. Nada direto em `main` ou `develop`.
- **Ao fechar uma entrega**, atualize a memória e as decisões e rode `node C:/Users/ferna/Downloads/Projetos/SuperCerebro/sistema/manutencao.mjs --projeto skills`.
<!-- supercerebro:fim -->
