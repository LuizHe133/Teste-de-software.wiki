# Modelagem de Testes - Sistema Agenda Prática

Este documento apresenta a modelagem de testes para o sistema **Agenda Prática**, cujo objetivo geral é automatizar e otimizar o processo de agendamento de consultas e procedimentos para prestadores de serviços (clínicas, consultórios e profissionais autónomos), reduzindo o esquecimento de clientes por meio de lembretes inteligentes.

---

## Partição de Equivalência (PE)
A técnica de Partição de Equivalência divide os dados de entrada em classes que devem ser tratadas da mesma forma pelo sistema. Selecionamos um valor de cada classe para testar.

### Caso de Teste PE 01: Horário de Agendamento da Consulta
* **Contexto:** Clínicas definem o seu horário de funcionamento (ex: das 08:00 às 18:00). O sistema só deve permitir agendamentos dentro desse intervalo.
* **Classes Identificadas:**
  * **Inválida:** Horário antes da abertura (00:00 às 07:59).
  * **Válida:** Horário comercial/funcionamento (08:00 às 18:00).
  * **Inválida:** Horário após o fechamento (18:01 às 23:59).

| ID | Classe de Entrada | Valor de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **PE01-01** | Horário Antes da Abertura (Inválido) | 07:30 | Bloquear agendamento e exibir mensagem de erro. |
| **PE01-02** | Horário de Funcionamento (Válido) | 14:00 | Confirmar o agendamento com sucesso. |
| **PE01-03** | Horário Após o Fechamento (Inválido) | 19:15 | Bloquear agendamento e exibir mensagem de erro. |

### Caso de Teste PE 02: Tempo de Antecedência para Lembrete de WhatsApp
* **Contexto:** O profissional autónomo configura com quantas horas de antecedência o lembrete inteligente deve ser enviado (permitido entre 1 e 72 horas).
* **Classes Identificadas:**
  * **Inválida:** Menos de 1 hora (0 ou valores negativos).
  * **Válida:** Intervalo permitido (1 a 72 horas).
  * **Inválida:** Mais de 72 horas (73 ou mais).

| ID | Classe de Entrada | Valor de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **PE02-01** | Abaixo do permitido (Inválido) | 0 horas | Exibir mensagem: "O tempo mínimo é de 1 hora". |
| **PE02-02** | Dentro do intervalo (Válido) | 24 horas | Salvar configuração com sucesso. |
| **PE02-03** | Acima do permitido (Inválido) | 80 horas | Exibir mensagem: "O tempo máximo é de 72 horas". |

---

## Análise de Valor Limite (BVA)
A técnica BVA foca nos limites (fronteiras) das partições de equivalência, onde a maioria dos bugs de lógica costuma esconder-se.

### Caso de Teste BVA 01: Janela de Cancelamento Gratuito
* **Contexto:** O cliente pode cancelar a consulta sem custos até **24 horas antes** do horário agendado.
* **Fronteira:** O limite exato é 24 horas (1440 minutos). Testamos os limites ao redor dessa marca.

| ID | Cenário | Valor de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **BVA01-01** | Um minuto a menos que o limite | 23h 59min antes | Cancelamento com retenção de taxa / aviso de multa. |
| **BVA01-02** | Exatamente no limite | 24h 00min antes | Cancelamento gratuito permitido. |
| **BVA01-03** | Um minuto a mais que o limite | 24h 01min antes | Cancelamento gratuito permitido. |

### Caso de Teste BVA 02: Limite de Caracteres nas Observações do Procedimento
* **Contexto:** O campo de observações para o procedimento médico/estético aceita no máximo **500 caracteres**.

| ID | Cenário | Valor de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **BVA02-01** | Campo vazio (Limite inferior) | 0 caracteres | Sucesso (campo opcional). |
| **BVA02-02** | Próximo ao limite máximo | 499 caracteres | Sucesso ao salvar. |
| **BVA02-03** | Exatamente no limite máximo | 500 caracteres | Sucesso ao salvar. |
| **BVA02-04** | Acima do limite máximo | 501 caracteres | Bloquear digitação ou exibir erro de limite excedido. |

---

## Tabela de Decisão (TD)
A Tabela de Decisão é ideal para testar combinações de regras de negócio complexas que geram diferentes ações do sistema.

### Caso de Teste TD 01: Disparo de Lembrete Inteligente
* **Objetivo:** Definir se o sistema deve enviar um lembrete (SMS/WhatsApp) para o cliente.

| Condições / Regras | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| Cliente quer receber notificações? | Não | Sim | Sim | Sim |
| Consulta está confirmada? | Irrelevante | Não | Sim | Sim |
| Está no horário do disparo? | Irrelevante | Irrelevante | Não | Sim |
| **Ações** | | | | |
| **Enviar Lembrete** | **Não** | **Não** | **Não** | **Sim** |
| **Logar motivo do não envio** | **Sim** | **Sim** | **Não** | **Não** |

### Caso de Teste TD 02: Política de Agendamento Online por Clientes Inadimplentes
* **Objetivo:** Determinar se o sistema permite que um cliente finalize um agendamento sozinho pelo link da clínica.

| Condições / Regras | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| Cliente é inadimplente? | Não | Não | Sim | Sim |
| Procedimento exige sinal? | Não | Sim | Irrelevante | Irrelevante |
| Pagou o sinal? | Irrelevante | Não | Não | Sim |
| **Ações** | | | | |
| **Confirmar Agendamento** | **Sim** | **Não** | **Não** | **Sim** |
| **Redirecionar para Tela de Pagamento**| **Não** | **Sim** | **Sim** | **Não** |
| **Exibir Alerta de Restrição Financeira**| **Não** | **Não** | **Sim** | **Não** |