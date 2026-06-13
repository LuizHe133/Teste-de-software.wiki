# Controle de Risco

Este documento consolida as ações de controle de risco baseadas em engenharia de qualidade. Cada ação está diretamente vinculada a um modo de falha crítico identificado no FMEA, garantindo a validação contínua através do nosso pipeline de CI/CD.

---

## Tabela de Controles e Validações

| ID | Modo de Falha Referenciado | Tipo de Teste | Descrição Sucinta do Teste (Ação de Controle) | Critério de Aceite (Sucesso) |
| :---: | :--- | :---: | :--- | :--- |
| **CT-01** | *Lembrete de consulta não é enviado ao cliente.* | **Resiliência / Integração** | Injetar uma falha de conexão simulada (timeout) na API de disparos durante o envio de lembretes. Validar se o sistema move as requisições para a fila de retentativas (*Dead Letter Queue*). | O sistema executa até 3 tentativas automáticas e dispara alertas no Slack se a falha persistir após a última tentativa. |
| **CT-02** | *Lembrete é enviado com horário ou data incorreta.* | **Unitário / Regressão** | Executar cenários de teste simulando agendamentos em fusos horários distintos (ex: Cliente em UTC-3 reservando em clínica configurada em UTC-5). | O payload gravado no banco mantém-se rigidamente em UTC, e a renderização no cliente final faz a conversão exata baseada no fuso local do dispositivo. |
| **CT-03** | *Dois clientes conseguem agendar o mesmo horário (Overbooking).* | **Carga / Concorrência** | Utilizar ferramentas de estresse (ex: k6) para disparar 100 requisições simultâneas de reserva para o mesmo slot de horário de um mesmo profissional. | Apenas a primeira requisição recebe `201 Created` e grava no banco. As 99 requisições restantes recebem imediatamente `409 Conflict`. |
| **CT-04** | *Profissional autônomo não entende como configurar seus horários.* | **Usabilidade (UAT)** | Aplicar testes de aceitação monitorados com 5 usuários do público-alvo que possuam baixa afinidade com ferramentas digitais. | 100% dos usuários conseguem parametrizar a grade de horários em menos de 3 minutos guiados exclusivamente pelo *Wizard/Tour* de onboarding. |
| **CT-05** | *Cancelamento feito pelo cliente não atualiza a agenda do prestador.* | **E2E / Tempo Real** | Simular o cancelamento de uma consulta via API externa e monitorar a interface administrativa do painel do profissional em um navegador ativo. | O componente visual da agenda remove o agendamento em menos de 2 segundos via conexão WebSocket estável, sem necessidade de recarregar a página (F5). |
| **CT-06** | *Vazamento de dados de agendamento e informações do paciente.* | **Segurança (RBAC)** | Executar scripts automatizados de intrusão tentando acessar rotas de dados sensíveis (médicos/faturamento) utilizando tokens JWT de usuários de nível básico (Recepcionista). | A API bloqueia todas as requisições não autorizadas, retornando estritamente o status `403 Forbidden` e registrando a tentativa inválida nos logs de auditoria. |

---

## Política de Execução de Controles
> ⚠️ **Bloqueio de Pull Requests (PR):** Os testes automatizados vinculados aos IDs **CT-01, CT-02, CT-03, CT-05 e CT-06** são executados obrigatoriamente a cada commit via GitHub Actions. Falhas em qualquer um desses blocos impedem automaticamente o deploy em ambientes de Staging e Produção.