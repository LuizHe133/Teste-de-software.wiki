# Análise de Modo e Efeito de Falha (FMEA) - Agenda Prática

Este documento apresenta o mapeamento de riscos, impactos e ações mitigatórias para o sistema de automatização e otimização de agendamentos e lembretes inteligentes.

## Legenda de Índices
* **S (Severidade):** Gravidade do impacto no cliente/sistema (1 a 10)
* **O (Ocorrência):** Frequência com que a falha pode acontecer (1 a 10)
* **D (Detecção):** Facilidade de detectar a falha antes que chegue ao usuário final (1 a 10, onde 1 é fácil e 10 é quase impossível)
* **NPR (Número de Prioridade de Risco):** Resultado da multiplicação $S \times O \times D$. Quanto maior, mais crítica é a ação.

---

## Tabela FMEA

| Função do Sistema | Modo de Falha (O que pode dar errado?) | Efeito da Falha (Qual o impacto?) | S | Causa Potencial (Por que aconteceu?) | O | Controles Atuais (Como prevenimos?) | D | NPR | Ações Recomendadas / Mitigação |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **Lembrete Inteligente** | Lembrete de consulta não é enviado ao cliente. | Cliente esquece da consulta; ociosidade do profissional; perda de receita. | **8** | Instabilidade na API de disparos (WhatsApp/SMS) ou falha no CRON job. | **4** | Logs de erro no servidor. | **5** | **160** | Implementar sistema de retentativas (*retry*) e alertas em tempo real (ex: PagerDuty/Slack) para falhas na fila de envios. |
| **Lembrete Inteligente** | Lembrete é enviado com horário ou data incorreta. | Cliente comparece no horário errado; insatisfação extrema; conflito de agenda. | **8** | Erro de fuso horário (*timezone*) no servidor ou no cadastro do cliente. | **3** | Testes automatizados de formato de data. | **4** | **96** | Normalizar o banco de dados para UTC e tratar o fuso horário no *frontend* com base na localização da clínica. |
| **Agendamento de Consultas** | Dois clientes conseguem agendar o mesmo horário (Overbooking). | Constrangimento no atendimento; atrasos em cascata na clínica; quebra de confiança. | **9** | Falha de concorrência no banco de dados (falta de trava/lock na tabela). | **2** | Validação simples via código no backend. | **5** | **90** | Implementar transações isoladas no banco de dados (*Database Locks/Transactions*) para garantir exclusividade do horário. |
| **Interface/Uso** | Profissional autônomo não entende como configurar seus horários disponíveis. | Sistema deixa de ser usado (churn); configuração errada bloqueia agendamentos legítimos. | **6** | Interface complexa, falta de onboarding ou UX ruim. | **5** | Central de ajuda (FAQ) em texto. | **3** | **90** | Criar um assistente passo a passo (*Wizard/Tour guiado*) no primeiro acesso do profissional à plataforma. |
| **Sincronização** | Cancelamento feito pelo cliente não atualiza a agenda do prestador. | Profissional fica esperando um cliente que não vai; horário fica bloqueado para novos agendamentos. | **7** | Falha na atualização de estado da aplicação em tempo real (WebSockets/Polling). | **3** | Atualização manual da página (Refresh). | **4** | **84** | Implementar mensageria em tempo real e notificações push na tela do prestador de serviço quando houver alterações. |
| **Segurança/Privacidade** | Vazamento de dados de agendamento e informações do paciente. | Violação da LGPD; processos jurídicos; destruição da reputação da plataforma. | **10** | Falha de autenticação/autorização nas rotas da API. | **1** | Uso de tokens JWT e criptografia básica. | **6** | **60** | Realizar testes de intrusão (PenTests) periódicos e implementar controle de acesso baseado em funções (RBAC). |

---

## Próximos Passos
1. **Revisão Técnica:** A equipe de desenvolvimento deve priorizar a correção dos itens com **NPR acima de 100**.
2. **Monitoramento:** Atualizar esta tabela a cada nova *release* majoritária do sistema.