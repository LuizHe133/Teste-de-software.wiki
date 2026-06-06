# Requisitos Funcionais (Priorizados)

> **Foco da Escrita:** Comportamento do sistema e seus componentes.

---

### [RF1] Agendamento de Consultas pelo Cliente
* **Prioridade:** Alta
* **Classificação:** Funcional
* **Referências:** RN2, RN4 | US01

**Descrição:** O sistema deve permitir que o usuário selecione um profissional, uma data, um horário disponível e confirme a reserva do serviço. O componente de calendário deve atualizar em tempo real para evitar duplicidade.

#### Critério de Aceitação (Gherkin):
```gherkin
Cenário: Agendamento realizado com sucesso
  Dado que o cliente está na tela de agendamento do profissional "Dr. Silva"
  E selecionou o procedimento "Consulta Geral" para o dia "10/10/2026"
  Quando o cliente escolher o horário disponível das "14:00" e clicar em "Confirmar"
  Então o sistema deve registrar o agendamento no banco de dados
  E deve exibir a mensagem "Agendamento confirmado com sucesso"
  E deve bloquear o horário das "14:00" às "14:45" (tempo do procedimento + setup) na agenda do Dr. Silva.