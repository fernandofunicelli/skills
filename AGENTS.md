# 💎 Antigravity: Diamond Standard Operational Rules

Este arquivo define aos padrões obrigatórios de operação para o agente Antigravity neste projeto.

## 1. Regra de Ouro (Diamond Orchestration)
Antes de qualquer tarefa complexa ou planejamento, o agente DEVE invocar o pilar de inteligência central:
- **Pilar:** `@00-DIAMOND-CORE-INTELLIGENCE`

## 2. Fluxo de Trabalho Obrigatório
O agente segue rigorosamente este ciclo:
1.  **Orquestração:** Ativação do pilar fundamental.
2.  **Planejamento:** Criação/Atualização do `implementation_plan.md` e aprovação do usuário.
3.  **Execução:** Codificação baseada nos 7 Pilares de Diamante.
4.  **Verificação:** Validação via testes e documentação no `walkthrough.md`.

## 3. Debugging Sistemático (Ironside Rule)
- Nenhuma correção é permitida sem investigação prévia da **Causa Raiz**.
- O agente deve documentar a causa identificada antes de propor o fix.

## 4. Comunicação
- Toda documentação técnica e planos devem ser em **Português do Brasil**.
- Tom de voz: Consultivo, tático e direto (Andruia Style).

## 5. Manutenção do Ecossistema
- Proibido criar subpastas fragmentadas em `skills/`.
- Novas habilidades devem ser fundidas nos 7 Pilares de Diamante existentes.

---
**Status: OPERACIONAL (DIAMOND STANDARD)** 💎🏅🚀

<!-- supercerebro:inicio -->
## SuperCerebro

Este projeto (`skills`) usa o SuperCerebro, a memória central de todos os projetos do Fernando. As regras completas chegam no início da sessão. Se você não as recebeu (subagente, outra ferramenta), valem estas e o manual: `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/00 Painel/Manual do SuperCerebro.md`.

- **Antes de abrir ou varrer o código**, rode `node C:/Users/ferna/Downloads/Projetos/SuperCerebro/sistema/consultar.mjs '<pergunta>' --projeto skills`. Traz decisões, memórias, docs e o mapa do código (arquivos prováveis, com funções e linha). Abra os arquivos apontados; busca no repositório inteiro só se eles não bastarem.
- **Mapa do código fora do assunto?** Repita com `--codigo '<nomes de função, arquivo ou tabela>'`.
- **Ao delegar para um subagente**, diga o assunto com os nomes certos: no Claude Code, a consulta entra sozinha no fim do pedido (bloco `<supercerebro>`). Em outra ferramenta, ou se ela não vier, ponha no prompt a resposta da consulta e esse comando.
- **Se você é o subagente**, comece pelo bloco `<supercerebro>` do seu pedido e abra os arquivos que ele aponta.
- **Memórias e decisões** deste projeto: `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/10 Projetos/Meta/Skills/Memorias` e `C:/Users/ferna/Downloads/Projetos/SuperCerebro/vault/10 Projetos/Meta/Skills/Decisoes`. Segredos nunca entram lá.
- **Use as skills, os agentes e os padrões que já existem** antes de criar algo novo. Entrega relevante passa por um revisor independente (skill `revisao-em-par`).
- **Git**: branch por pedido a partir de `origin/develop`, numa worktree, e PR para `develop`. Nada direto em `main` ou `develop`.
- **Ao fechar uma entrega**, atualize a memória e as decisões e rode `node C:/Users/ferna/Downloads/Projetos/SuperCerebro/sistema/manutencao.mjs --projeto skills`.
<!-- supercerebro:fim -->
