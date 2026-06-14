# Tabela FMEA

Este documento apresenta a análise de modos de falha e seus efeitos para o sistema **Agenda Prática**, priorizando os riscos associados à automatização de agendamentos e envio de lembretes inteligentes.


---

## Tabela FMEA

| Função do Sistema | Modo de Falha Potencial | Efeito Potencial da Falha | S | Causa Potencial | O | Controles Atuais / Prevenção | D | RPN | Ações Recomendadas |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **Envio de Lembretes** | Lembrete de consulta não é enviado (SMS/WhatsApp/E-mail). | Cliente esquece da consulta; ociosidade do profissional; perda financeira. | **8** | Instabilidade na API de terceiros (ex: Twilio, Evolution API). | **4** | Logs de erro no servidor e monitoramento de status da API. | **3** | **96** | Implementar fila de re-tentativa (*retry queue*) com fallback para outro canal (ex: se WhatsApp falhar, envia SMS). |
| **Envio de Lembretes** | Lembrete enviado com horário ou data errada. | Cliente comparece no horário errado; insatisfação extrema; confusão na agenda. | **7** | Erro de fuso horário (*timezone*) no servidor ou na conversão de dados. | **3** | Testes unitários de formatação de data/hora. | **4** | **84** | Normalizar todas as datas no banco em UTC e testar exaustivamente a conversão no Front-end e Back-end. |
| **Agendamento** | Permitir duplo agendamento (*double booking*) no mesmo horário. | Conflito de horários para o profissional; constrangimento com os clientes. | **8** | Falha de concorrência no banco de dados (duas requisições simultâneas). | **2** | Validação de horário livre no Back-end antes de salvar. | **5** | **80** | Adicionar restrição de unicidade (*unique constraint*) composta ou travas de concorrência (*locking*) no banco de dados. |
| **Interface do Cliente** | Lentidão ou indisponibilidade ao carregar horários disponíveis. | Cliente desiste de agendar; perda de novos contratos/consultas. | **6** | Consultas pesadas no banco de dados sem indexação correta. | **4** | Monitoramento de performance simples. | **3** | **72** | Implementar sistema de cache (ex: Redis) para os horários disponíveis e criar índices nas colunas de data/ID do profissional. |
| **Segurança / LGPD** | Vazamento de dados cadastrais ou históricos de consultas. | Processos jurídicos; quebra de confiança; violação grave da LGPD. | **10**| Falha de autenticação ou permissão nas rotas da API. | **1** | Uso de tokens JWT e middlewares de autenticação. | **5** | **50** | Realizar testes de penetração (PenTests) automatizados na esteira de CI/CD e mascaramento de dados sensíveis. |
| **Sincronização** | Agenda do profissional não atualiza em tempo real. | Profissional atende atrasado ou perde a atualização feita pelo cliente de última hora. | **6** | Falha na conexão WebSocket ou pooling de dados travado. | **3** | Atualização manual via botão de "recarregar". | **2** | **36** | Implementar reconexão automática do WebSocket com aviso visual discreto para o usuário caso ele esteja offline. |

---

## Critérios de Pontuação (Escala de 1 a 10)

### Severidade (Impacto)
* **10-9 (Catastrófico):** Violação legal/LGPD, vazamento de dados, parada total do sistema.
* **8-7 (Alto):** Duplo agendamento, falha crítica no envio de lembretes (gera prejuízo direto).
* **6-4 (Moderado):** Lentidão na interface, falhas visuais, inconvenientes contornáveis.
* **3-1 (Baixo):** Pequenos bugs estéticos que não afetam a operação.

### Ocorrência (Frequência da operação falhar)
* **10-9 (Quase Certa):** Ocorre constantemente em produção.
* **8-6 (Frequente):** Falhas que se repetem semanalmente.
* **5-3 (Ocasional):** Falhas esporádicas (geralmente ligadas a quedas de serviços externos).
* **2-1 (Remota):** Raramente acontece ou a arquitetura previne de forma robusta.

### Detecção (Complexidade do teste para detectar a falha antes da produção)
* **10-9 (Quase Impossível):** Só é detectado pelo cliente final em produção.
* **8-6 (Alta Complexidade):** Exige testes de carga pesados ou simulações complexas de concorrência.
* **5-3 (Média Complexidade):** Detectável via testes unitários bem estruturados ou em ambiente de homologação.
* **2-1 (Muito Fácil):** Erros capturados facilmente por linters, compiladores ou testes básicos de sintaxe.