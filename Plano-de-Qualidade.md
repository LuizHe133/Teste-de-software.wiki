# Plano de Qualidade

Este plano define as metas de qualidade para o **Agendex** com base na norma ISO 25010, como serão medidas no projeto e como seriam validadas em um cenário profissional real.

---

## Atributos de Qualidade Relevantes e Justificativa

* **Eficiência de Desempenho:** O sistema precisa ser rápido para evitar agendamentos duplicados no mesmo milissegundo.
* **Segurança:** O sistema lida com dados pessoais e de saúde, exigindo proteção contra vazamentos (LGPD).
* **Confiabilidade:** A agenda não pode ficar fora do ar, pois a clínica depende disso para trabalhar.
* **Usabilidade:** Pacientes de todas as idades devem conseguir agendar uma consulta sozinhos.

---

## Metas e Como Medir (No Projeto da Disciplina)

| Atributo | Meta Quantitativa | Como Medir (Ferramentas/Procedimento) |
| :--- | :--- | :--- |
| **Desempenho** | Resposta da tela em menos de 1.5 segundos. | Testando o clique e olhando a aba *Network* do Chrome DevTools. |
| **Segurança** | Zero falhas graves de segurança no código. | Usando o alerta automático de vulnerabilidades do GitHub (Dependabot/CodeQL). |
| **Confiabilidade** | Sistema funcionando em 100% dos testes da equipe. | Criando testes unitários automatizados (ex: com Jest ou PyTest). |
| **Usabilidade** | 9 em cada 10 pessoas conseguem agendar sem ajuda. | Teste rápido de observação com 3 amigos/familiares usando o sistema. |

---

## Validação Avançada (Apenas em Cenário Real / Profissional)

Estes métodos não serão feitos na disciplina por limitações de tempo e custo, mas seriam obrigatórios em uma empresa real:

* **Testes de Carga (Desempenho):** Usar ferramentas como o **K6** ou **JMeter** para simular 5.000 pacientes agendando consultas ao mesmo tempo na segunda-feira de manhã.
* **Pentest / Teste de Invasão (Segurança):** Contratar um hacker ético (especialista em segurança) para tentar invadir o sistema e roubar o histórico médico dos pacientes.
* **Monitoramento 24/7 (Confiabilidade):** Usar ferramentas como **Datadog** ou **New Relic** para avisar a equipe por SMS/Telegram se o servidor cair no meio da madrugada.