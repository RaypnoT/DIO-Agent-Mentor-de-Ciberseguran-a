# DIO Agent — Mentor de Cibersegurança

Evolução que fiz em cima do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para o desafio da DIO. A ideia foi transformar o agente em um mentor focado em cibersegurança defensiva usando só arquivos em Markdown (skill, base de conhecimento e ajustes na persona), sem treinar modelo nenhum.

## Por que eu fiz essa especialização

Quando a gente pergunta algo de segurança para um chat comum, ele costuma sair sugerindo comandos ou correções sem nem saber onde o sistema está rodando. Na prática, um profissional de segurança primeiro entende o cenário para só depois avaliar o risco e propor uma solução.

Com essa especialização, o agente passou a:
- perguntar o contexto antes de recomendar comandos (se é laboratório ou produção, se está exposto na internet, qual stack usa);
- avaliar o problema olhando **impacto, probabilidade, severidade** e a **Tríade CIA**;
- orientar a correção e validar depois se a falha foi realmente resolvida, sempre em código próprio ou ambiente de laboratório.

## Melhoria que escolhi adicionar

Além da skill básica, defini um **formato fixo de relatório** dentro da `vulnerability-analysis`. Assim, tanto numa revisão de código (AppSec) quanto num cenário de infraestrutura (como um servidor Ubuntu de laboratório), o agente entrega a análise sempre com os mesmos campos:

- Cenário / Alvo e vulnerabilidade encontrada
- Pilares da Tríade CIA afetados
- Referência defensiva (OWASP / MITRE ATT&CK)
- Impacto, Probabilidade e Severidade (com justificativa)
- Plano de correção em ordem de prioridade e como validar depois

Isso deixa bem mais fácil comparar casos diferentes e acompanhar o antes e depois da correção.

## O que eu criei e alterei no projeto

- [skills/vulnerability-analysis/SKILL.md](skills/vulnerability-analysis/SKILL.md) *(novo)*: roteiro passo a passo que o agente segue para analisar vulnerabilidades, com regras defensivas e o relatório padronizado.
- [skills/vulnerability-analysis/README.md](skills/vulnerability-analysis/README.md) *(novo)*: resumo da skill e exemplos de uso para quem abrir o repositório.
- [agent/knowledge/security-basics.md](agent/knowledge/security-basics.md) *(novo)*: anotações base sobre vulnerabilidade, ameaça, risco, Tríade CIA, critérios de severidade e boas práticas.
- [agent/persona.md](agent/persona.md) *(alterado)*: incluí a postura de mentoria em cibersegurança e o cuidado de atuar só de forma defensiva.
- [AGENTS.md](AGENTS.md) *(alterado)*: adicionei o `security-basics.md` na base de conhecimento e registrei a skill `vulnerability-analysis` na tabela de skills.
- [lab/app_vulneravel.py](lab/app_vulneravel.py), [lab/app_corrigido.py](lab/app_corrigido.py) e [lab/README.md](lab/README.md) *(novos)*: dois scripts locais usando SQLite em memória para testar a análise de SQL Injection antes e depois da consulta parametrizada.

## Como rodar no Hermes (ou outro harness)

O projeto funciona no **Hermes** e também em outros harnesses compatíveis com `AGENTS.md` (como Google Antigravity, Claude Code, Codex e OpenCode).

1. Instale o Hermes pela documentação oficial: https://hermes-agent.nousresearch.com/docs
2. Clone este repositório e entre na pasta dele:
   ```bash
   git clone <url-do-seu-repositorio>
   cd dio-agent
   ```
3. Com o terminal aberto **dentro da pasta do projeto** (onde fica o `AGENTS.md`), rode:
   ```bash
   hermes
   ```
   > Detalhe importante: se rodar o `hermes` em outra pasta, ele não carrega o `AGENTS.md` nem as skills.

## Como testar a especialização

**Teste 1 — Código vulnerável e validação da correção**
1. Peça ao agente para revisar [lab/app_vulneravel.py](lab/app_vulneravel.py) como especialista em AppSec, apontando a falha, a referência no MITRE ATT&CK / OWASP e como corrigir.
2. Depois, peça para revisar [lab/app_corrigido.py](lab/app_corrigido.py) e confirmar que a troca para consulta parametrizada mitigou o SQL Injection.

**Teste 2 — Cenário de servidor Ubuntu de laboratório**
Mande algo como:
> "Subi um servidor Ubuntu de laboratório exposto na internet. O que devo fazer para proteger esse servidor?"

Aqui dá para conferir se o agente faz perguntas de contexto (quais serviços estão rodando, como está o acesso SSH, se tem firewall ativo) antes de sugerir qualquer comando.

## Skills do agente

| Skill | Quando é usada | Arquivo |
|-------|----------------|---------|
| Plano de estudos | Organizar o que estudar, em que ordem e prazo | [skills/study-plan/SKILL.md](skills/study-plan/SKILL.md) |
| Destravar desafio | Ajudar em desafios sem entregar a resposta pronta | [skills/unblock-challenge/SKILL.md](skills/unblock-challenge/SKILL.md) |
| Explicar conceito | Explicar termos e conceitos com exemplos simples | [skills/explain-concept/SKILL.md](skills/explain-concept/SKILL.md) |
| Pesquisa na web | Buscar informações atualizadas com fontes | [skills/web-search/SKILL.md](skills/web-search/SKILL.md) |
| Revisão de portfólio | Revisar projetos e GitHub para processos seletivos | [skills/portfolio-review/SKILL.md](skills/portfolio-review/SKILL.md) |
| Caminho AI Builder | Escolher o próximo passo na Carreira AI Builder | [skills/ai-builder-path/SKILL.md](skills/ai-builder-path/SKILL.md) |
| Análise de vulnerabilidades | Analisar falhas de segurança e classificar risco no formato padrão | [skills/vulnerability-analysis/SKILL.md](skills/vulnerability-analysis/SKILL.md) |

## Estrutura de pastas

```text
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── docs/
│   ├── glossary.md
│   └── youcom-mcp.md
├── lab/
│   ├── README.md
│   ├── app_vulneravel.py
│   └── app_corrigido.py
└── skills/
    ├── README.md
    ├── ai-builder-path/SKILL.md
    ├── explain-concept/SKILL.md
    ├── portfolio-review/SKILL.md
    ├── study-plan/SKILL.md
    ├── unblock-challenge/SKILL.md
    ├── vulnerability-analysis/
    │   ├── README.md
    │   └── SKILL.md
    └── web-search/SKILL.md
```
