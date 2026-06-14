# Requisitos Funcionais

## [RF1] Configuração de Horários de Atendimento

Descrição: O sistema deve permitir que o prestador de serviço configure seus dias da semana e horários disponíveis para atendimento, incluindo intervalos de almoço e bloqueios de agenda (ex: férias ou recessos).

Critérios de Aceitação:

O sistema não deve permitir que clientes agendem consultas em horários configurados como indisponíveis ou bloqueados.

## [RF2] Cadastro de Serviços e Procedimentos

Descrição: O sistema deve permitir o cadastro dos serviços/procedimentos oferecidos, associando a cada um deles um nome, uma descrição, o valor e o tempo de duração estimado.

Critérios de Aceitação:

A duração do procedimento deve ser usada pelo sistema para bloquear o bloco de tempo correto na agenda quando um agendamento for realizado.

## [RF3] Agendamento de Consultas pelo Cliente

Descrição: O sistema deve disponibilizar uma interface para o cliente selecionar o profissional, o procedimento desejado e os horários disponíveis para realizar a marcação.

Critérios de Aceitação:

O sistema deve atualizar a disponibilidade da agenda em tempo real para evitar agendamentos duplicados (overbooking).

O cliente deve receber uma tela de confirmação com o resumo dos dados imediatamente após a finalização.

## [RF4] Painel de Controle de Agendamentos do Prestador

Descrição: O sistema deve fornecer uma visão diária, semanal e mensal dos agendamentos para o prestador de serviço.

Critérios de Aceitação:

O prestador deve conseguir remarcar ou cancelar um agendamento diretamente pelo painel.

Cada agendamento deve exibir visualmente o status atual (ex: Confirmado, Aguardando Confirmação, Cancelado, Concluído).

## [RF5] Envio de Lembretes Automáticos

Descrição: O sistema deve disparar lembretes automáticos sobre a consulta para o cliente por meio de canais integrados (WhatsApp, SMS e/ou E-mail).

Critérios de Aceitação:

Os avisos devem ser configuráveis pelo prestador (ex: enviar 24 horas e 2 horas antes do atendimento).

## [RF6] Relatório de Taxa de Absenteísmo (Faltas)

Descrição: O sistema deve gerar relatórios estatísticos demonstrando a taxa de comparecimento e o impacto dos lembretes na redução de faltas.

Critérios de Aceitação:

O relatório deve permitir filtros por período (mensal/anual) e por tipo de procedimento.