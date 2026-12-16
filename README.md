## GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Especialização do **DIO Agent** transformado em um mentor de Cibersegurança e AppSec, capaz de avaliar contexto, impacto, probabilidade, severidade e orientar correções baseadas no framework **MITRE ATT&CK**.

## Customizações Implementadas

* **Skill de Análise de Vulnerabilidades (`skills/vulnerability-analysis/SKILL.md`):** Roteiro defensivo estruturado que instrui o agente a coletar contexto do ambiente antes de sugerir comandos, classificar severidade/risco e mapear técnicas no MITRE ATT&CK.
* **Base de Conhecimento (`agent/knowledge/security-basics.md`):** Documentação de referência cobrindo a tríade CIA (Confidencialidade, Integridade e Disponibilidade), conceitos de ameaça, vulnerabilidade, risco e boas práticas de codificação segura.
* **Persona Especializada (`agent/persona.md`):** Atualização do perfil do agente para atuar como especialista em segurança ofensiva/defensiva e inclusão da nova skill na tabela de roteamento.

## Cenários de Teste Validados
1. **Revisão de Código Vulnerável (`app.py`):** Identificação de falha de *SQL Injection* em rotina de autenticação e validação da correção via consultas parametrizadas.
2. **Análise Contextual:** Simulação de diagnóstico em servidor Ubuntu exposto, validando a coleta prévia de contexto antes da recomendação de comandos.
