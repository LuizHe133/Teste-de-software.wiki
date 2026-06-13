# Plano de Controle de Risco
Este documento estabelece as ações de controle de qualidade e os testes obrigatórios que devem ser executados no pipeline de Integração Contínua (CI) ou pela equipe de QA para mitigar os riscos mapeados na matriz FMEA.

---

## Ações de Controle e Cobertura de Testes

### Teste de Resiliência da Fila de Mensagens (Retry & Fallback)
* **Descrição sucinta do teste:** Simular uma queda intencional (injeção de falha) na API de disparo de mensagens do WhatsApp/SMS durante o envio de um lote de lembretes. O teste valida se o sistema move as mensagens para uma fila de processamento posterior (*Dead Letter Queue*) e se executa as 3 tentativas automáticas de reenvio antes de disparar um alerta crítico de infraestrutura.
* **Modo de Falha Controlado:** *Lembrete de consulta não é enviado ao cliente.*

### Teste de Mutação de Fuso Horário (Timezone Matrix)
* **Descrição sucinta do teste:** Criar casos de teste automatizados (testes unitários) simulando agendamentos feitos por um cliente em Fernando de Noronha (UTC-2) para uma clínica localizada no Acre (UTC-5). O teste valida se o horário gravado no banco de dados permanece em UTC e se o lembrete enviado ao cliente final exibe o horário correto convertido para o fuso local do dispositivo dele.
* **Modo de Falha Controlado:** *Lembrete é enviado com horário ou data incorreta.*

### Teste de Estresse por Concorrência de Agendamento (Race Conditions)
* **Descrição sucinta do teste:** Utilizar ferramentas de teste de carga (como o k6 ou JMeter) para disparar 100 requisições simultâneas de agendamento exatamente para a mesma vaga de horário de um mesmo profissional. O teste é considerado aprovado se o banco de dados processar apenas a primeira requisição com sucesso (Código 201 Created) e retornar erro de conflito (Código 409 Conflict) para as outras 99.
* **Modo de Falha Controlado:** *Dois clientes conseguem agendar o mesmo horário (Overbooking).*

### Teste de Usabilidade Assistida (Onboarding Checklist)
* **Descrição sucinta do teste:** Conduzir testes de aceitação do usuário (UAT) com um grupo de 5 profissionais autônomos sem familiaridade com tecnologia. A validação consiste em observar se o usuário consegue completar a configuração inicial de sua grade de horários em menos de 3 minutos, guiado exclusivamente pelo componente de *Wizard/Tour* do sistema, sem precisar consultar o suporte humano.
* **Modo de Falha Controlado:** *Profissional autônomo não entende como configurar seus horários disponíveis.*

### Teste de Integração e Persistência do Estado do WebSocket
* **Descrição sucinta do teste:** Abrir a tela de agenda do prestador em um navegador e, através de uma sessão separada do cliente (via API), realizar o cancelamento de uma consulta. O teste valida se o evento é transmitido via WebSocket e se a interface do prestador remove o agendamento visualmente em menos de 2 segundos, sem a necessidade de atualizar a página (F5).
* **Modo de Falha Controlado:** *Cancelamento feito pelo cliente não atualiza a agenda do prestador.*

### 6. Varredura Automatizada de Segurança Baseada em Funções (RBAC Scan)
* **Descrição sucinta do teste:** Executar scripts de testes de integração de API utilizando credenciais de um usuário com perfil "Recepcionista". O teste tenta forçar o acesso a rotas protegidas que deveriam ser exclusivas de "Administradores" (como exportação de relatórios financeiros ou logs de acesso). O teste valida se a API bloqueia a requisição imediatamente com o status 403 Forbidden.
* **Modo de Falha Controlado:** *Vazamento de dados de agendamento e informações do paciente.*
