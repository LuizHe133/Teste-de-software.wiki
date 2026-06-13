# Monitoramento: Rastreabilidade

Este documento apresenta a Matriz de Rastreabilidade do sistema Agenda Prática. Ela conecta nossos requisitos de negócio e os modos de falha mapeados no FMEA diretamente aos seus respectivos testes de validação, permitindo acompanhar o estado atual de qualidade do projeto.

---

## Dicionário de Índices

### Requisitos (R) e Modos de Falha (F)
* **R1:** Automatização de agendamentos.
* **R2:** Envio de lembretes inteligentes.
* **R3:** Painel/Interface do profissional autônomo.
* **F1:** Falha no envio do lembrete (API/Cron).
* **F2:** Lembrete enviado com horário incorreto (Timezone).
* **F3:** Dois clientes agendando o mesmo horário (Overbooking).

### Testes de Aceite (T) e Testes de Controle de Falha (TF)
* **T1:** Validar fluxo completo de agendamento pelo cliente.
* **T2:** Validar disparo do gatilho de lembrete pós-agendamento.
* **T3:** Validar personalização da grade de horários pelo profissional.
* **TF1:** Teste de resiliência e fila do lembrete (*antigo CT-01*).
* **TF2:** Teste de mutação e validação de Timezone (*antigo CT-02*).
* **TF3:** Teste de estresse e concorrência de banco de dados (*antigo CT-03*).

---

## Legenda dos Estados
* **P:** Pendente (Não iniciado)
* **C:** Em construção
* **I:** Implementado (Pronto para rodar)
* **A:** Aprovado (Passou nos testes)
* **R:** Reprovado (Falhou nos testes)
* **-:** Não se aplica

---

## Matriz de Rastreabilidade

| Teste ↓ | R1 | R2 | R3 | F1 | F2 | F3 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** | **A** | - | - | - | - | - |
| **T2** | - | **I** | - | - | - | - |
| **T3** | - | - | **C** | - | - | - |
| **TF1** | - | - | - | **A** | - | - |
| **TF2** | - | - | - | - | **R** | - |
| **TF3** | - | - | - | - | - | **P** |

---

## Observações

* **T1 (Aprovado):** O fluxo base de agendamento está estável e integrado à API.
* **T2 (Implementado):** O código de disparo do lembrete foi escrito, aguardando execução na pipeline de homologação.
* **T3 (Em construção):** A equipe de frontend está refinando os componentes visuais do *Wizard* de onboarding do profissional.
* **TF1 (Aprovado):** O mecanismo de *Dead Letter Queue* (fila de reenvio) segurou com sucesso as quedas simuladas da API.
* **TF2 (Reprovado):** **Atenção!** O teste falhou. Agendamentos feitos a partir do fuso horário de Fernando de Noronha quebraram a exibição no painel local da clínica. *Issue de correção aberta (#42).*
* **TF3 (Pendente):** O script de carga concorrente via k6 está planejado para a próxima Sprint.