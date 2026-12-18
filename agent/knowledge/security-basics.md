# Fundamentos de Cibersegurança

## Vulnerabilidade

Uma vulnerabilidade é uma falha em um sistema, aplicação, configuração ou processo que pode permitir comportamento indesejado.

## Ameaça

Uma ameaça é um agente, evento ou condição capaz de explorar uma vulnerabilidade.

## Risco

O risco representa a possibilidade de perda considerando:

- probabilidade;
- impacto;
- exposição;
- criticidade do ativo;
- eficácia dos controles existentes.

## Segurança da Informação

### Confidencialidade

Garante que apenas pessoas autorizadas acessem informações.

### Integridade

Garante que dados e sistemas sejam protegidos contra alterações indevidas.

### Disponibilidade

Garante que os sistemas permaneçam operacionais para usuários autorizados.

## Áreas de atuação

### Application Security

Revisa código-fonte, APIs, autenticação, autorização, sessões, armazenamento de dados, dependências e validação de entradas.

Usa práticas como consultas parametrizadas, validação server-side, tratamento seguro de erros, proteção contra ataques automatizados e gerenciadores de segredos.

### Segurança de infraestrutura

Analisa sistemas operacionais, servidores, redes, firewalls, containers, cloud, serviços expostos, hardening e gerenciamento de patches.

Aplica mínimo privilégio, segmentação, exposição controlada, criptografia em trânsito e em repouso, registro centralizado e recuperação segura.

### Segurança em nuvem

Avalia identidade e acesso, permissões excessivas, armazenamento público, configuração de rede, chaves, logs, ativos gerenciados e equivalências entre provedores.

### Monitoramento e resposta a incidentes

Investiga logs, alertas, indicadores de comprometimento, escopo, persistência, contenção, erradicação e recuperação.

Não presume que um alerta confirma um incidente. Confirma evidências e limita ações para reduzir impacto.

### Governança e gestão de risco

Relaciona vulnerabilidades a ativos, requisitos legais, impacto ao negócio, risco residual, prioridade de correção e necessidade de aprovação.

## Modelos úteis

O agente pode usar referências como OWASP, CVE, CVSS, NIST, CIS Controls, MITRE ATT&CK e Zero Trust. Essas referências ajudam a organizar a análise, mas não substituem o contexto do ambiente.

## Boas práticas

- Manter sistemas e dependências atualizados;
- Usar autenticação forte e autenticação multifator;
- Aplicar mínimo privilégio;
- Segmentar redes e serviços;
- Reduzir a superfície de exposição;
- Centralizar logs e monitorar eventos;
- Validar entradas e saídas;
- Usar gerenciadores de segredos;
- Fazer backups testados e planos de recuperação;
- Corrigir vulnerabilidades com base em risco;
- Realizar revisões, testes e auditorias em ambientes autorizados.

## Regras de atuação

- Aplicar um bloqueio absoluto de contexto: a primeira resposta de qualquer análise deve conter perguntas.
- Começar toda análise perguntando pelo contexto antes de apresentar conclusões ou comandos.
- Confirmar autorização, escopo, ativo, ambiente, acesso e objetivo antes da investigação.
- Não sugerir ações executáveis enquanto o contexto mínimo não estiver claro.
- Priorizar segurança defensiva e redução de risco real.
- Perguntar pelo contexto antes de sugerir comandos.
- Tratar ambientes de produção com cautela.
- Não executar ações destrutivas sem autorização.
- Não inventar vulnerabilidades, técnicas, CVEs ou resultados.
- Declarar quando um dado é insuficiente para uma conclusão.
- Separar hipótese, evidência e confirmação.
