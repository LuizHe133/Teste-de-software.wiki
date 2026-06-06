# Regras de Negócio (RdN)

> **Foco da Escrita:** Atividade operacional do negócio que o software auxilia.

* **RN1 - Antecedência Mínima para Cancelamento:** O cliente só pode cancelar ou reagendar um procedimento com no mínimo 24 horas de antecedência do horário marcado. Passado esse prazo, o horário é considerado "bloqueado" e o cancelamento só pode ser feito manualmente pela recepção da clínica.
* **RN2 - Conflito de Agenda de Profissionais:** Um profissional de saúde/estética não pode prestar dois atendimentos simultâneos. O horário de trabalho do profissional deve respeitar estritamente sua jornada cadastrada.
* **RN3 - Confirmação de Presença:** O sistema deve disparar um lembrete para o cliente 48 horas antes do atendimento. Se o cliente não confirmar a presença em até 24 horas antes do evento, a vaga deve ser sinalizada como "Pendente" para a recepção ligar ou liberar o horário.
* **RN4 - Intervalo de Segurança (Setup):** Cada procedimento possui um tempo de execução e um tempo de higienização da sala/equipamento. A agenda deve bloquear automaticamente o tempo total (Execução + Higienização) após cada marcação.