# Fundamentos de Segurança da Informação (Security Basics)

Este documento serve como base de conhecimento para análise de riscos, vulnerabilidades e boas práticas de defesa.

## 1. Tríade CIA (Confidencialidade, Integridade e Disponibilidade)
* **Confidencialidade:** Garante que a informação seja acessada apenas por pessoas ou sistemas autorizados (ex: criptografia, controle de acesso, autenticação forte).
* **Integridade:** Assegura que os dados não sejam alterados ou destruídos de forma não autorizada ou acidental (ex: hashes, assinaturas digitais, validação de entrada).
* **Disponibilidade:** Garante que sistemas e dados estejam acessíveis sempre que necessários pelos usuários legítimos (ex: redundância, backups, proteção contra DDoS).

## 2. Vulnerabilidade, Ameaça e Risco
* **Vulnerabilidade:** Uma fraqueza ou falha em um sistema, código, configuração ou processo que pode ser explorada (ex: falta de validação de entrada em um formulário de login).
* **Ameaça:** Qualquer agente, evento ou circunstância com potencial de explorar uma vulnerabilidade e causar dano (ex: um atacante automatizado buscando falhas de SQL Injection).
* **Risco:** A probabilidade de uma ameaça explorar uma vulnerabilidade combinada com o impacto negativo resultante para o negócio ou sistema.

## 3. Boas Práticas de Codificação Segura e Defesa
* **Prevenção contra SQL Injection:** Nunca concatene entradas do usuário diretamente em comandos SQL. Utilize sempre **consultas parametrizadas (*Prepared Statements*)** ou ORMs seguros.
* **Princípio do Menor Privilégio:** Usuários, aplicações e serviços devem operar apenas com as permissões estritamente necessárias para executar suas funções.
* **Defesa em Profundidade:** Aplicar múltiplas camadas de controle (firewall, autenticação multifator, validação no servidor, logs e monitoramento contínuo).
* **Endurecimento de Servidores (*Hardening*):** Desativar serviços desnecessários, manter o sistema atualizado, restringir portas expostas na internet e usar chaves SSH em vez de senhas.
