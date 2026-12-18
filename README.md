# DIO Agent - Especialista em Cibersegurança

Este projeto especializa o DIO Agent para apoiar estudantes da DIO em conceitos e práticas defensivas de cibersegurança.

O agente combina a orientação educacional original da DIO com uma skill de análise de vulnerabilidades, conhecimento sobre fundamentos de segurança e uma persona voltada a Application Security, infraestrutura, cloud e resposta a incidentes.

## Especialização

A evolução adiciona um mentor de segurança que:

- coleta contexto antes de sugerir comandos;
- avalia vulnerabilidades e riscos;
- explica impacto, probabilidade e severidade;
- separa evidências de hipóteses;
- relaciona riscos a OWASP, CVE, CVSS, CIS, NIST, MITRE ATT&CK e Zero Trust;
- orienta correções e formas de validação;
- incentiva ambientes próprios, laboratórios ou testes autorizados.

O agente não substitui uma avaliação profissional nem deve ser usado para atacar sistemas reais.

## Arquivos criados ou alterados

- `skills/vulnerability-analysis/SKILL.md`: processo seguido pela skill;
- `skills/vulnerability-analysis/README.md`: explicação da skill para pessoas;
- `agent/knowledge/security-basics.md`: fundamentos de vulnerabilidade, ameaça, risco, CIA e boas práticas;
- `agent/persona.md`: postura de mentor especialista em cibersegurança defensiva;
- `AGENTS.md`: registro da skill e instruções de ativação;
- `README.md`: documentação da especialização;
- `app.py`: código usado para demonstrar e corrigir uma vulnerabilidade em laboratório.

## Como executar

1. Instale o Hermes pelo terminal do VS Code.
2. Abra o terminal na pasta que contém `AGENTS.md`.
3. Execute:

```powershell
hermes
```

4. Converse naturalmente com o agente. Faça perguntas sobre vulnerabilidades, código, infraestrutura, cloud ou incidentes.

Exemplo:

```text
Atue como especialista em cibersegurança defensiva.
Analise o cenário descrito em um ambiente próprio ou autorizado, pergunte pelo contexto necessário e avalie o risco antes de sugerir correções.
```

## Skills disponíveis

| Skill | Quando usar |
|-------|-------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organizar o que estudar e em quanto tempo |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Resolver dificuldades sem receber uma solução pronta |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Entender conceitos técnicos |
| [Pesquisa na web](skills/web-search/SKILL.md) | Consultar informações atuais |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Avaliar portfólio e GitHub |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Escolher o próximo passo na Carreira AI Builder |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisar vulnerabilidades, riscos e correções defensivas |

## Evidências do projeto

Os registros visuais do desenvolvimento estão em `docs/prints/`:

- `01-app-vulneravel.JPG`: código vulnerável de laboratório;
- `02-analise-hermes-app-vulneravel.JPG`: análise da vulnerabilidade pelo Hermes;
- `03-codigo-app-corrigido.JPG`: consulta corrigida com parâmetros;
- `04-analise-hemers-app-corrigido.JPG`: nova análise após a correção;
- `05-teste-skill-agent.JPG`: teste da skill de análise de vulnerabilidades;
- `06-agent-dio-atualizado.JPG`: agente atualizado com a especialização.

Os prints demonstram o fluxo completo: vulnerabilidade identificada, correção aplicada e nova verificação pelo agente.

## Segurança dos testes

Todos os testes devem usar código próprio, servidores locais e ambientes autorizados. Não execute payloads contra sistemas públicos, infraestrutura de terceiros ou serviços que você não tenha permissão para analisar.

## Estrutura do repositório

```text
.
├── app.py
├── AGENTS.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
└── docs/
```

## Limites

O projeto demonstra como arquivos de instrução podem especializar um agente. Nenhum modelo foi treinado ou ajustado. O comportamento depende das regras registradas em `AGENTS.md`, `persona.md`, `security-basics.md` e `vulnerability-analysis/SKILL.md`.
