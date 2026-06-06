# Plano de Qualidade (ISO 25010)

Este documento define o Plano de Qualidade para o **Agendex**, estabelecendo os atributos de qualidade de software relevantes com base na norma **ISO 25010**, suas metas quantitativas, métricas de medição e as metodologias de validação aplicadas tanto no âmbito deste projeto académico quanto em um cenário profissional real.

---

## 1. Identificação e Justificativa dos Atributos de Qualidade

Com base na ISO 25010, foram selecionados os seguintes atributos como críticos para o sucesso do Agendex:

* **1.1. Eficiência de Desempenho (Performance Efficiency):**
    * *Justificativa:* Como o sistema lida com agendamentos em tempo real, lentidões podem causar marcações duplicadas (double-booking) e frustração nos utilizadores (clínicas e clientes).
* **1.2. Segurança (Security):**
    * *Justificativa:* O sistema manipula dados pessoais e históricos médicos/estéticos sensíveis dos clientes, exigindo conformidade com a LGPD/RGPD para garantir confidencialidade.
* **1.3. Confiabilidade (Reliability):**
    * *Justificativa:* Clínicas dependem do sistema para operar no dia a dia. Indisponibilidades significam perda financeira direta e caos organizacional.
* **1.4. Usabilidade (Usability):**
    * *Justificativa:* O portal de autoatendimento será utilizado por clientes de diversas faixas etárias e níveis de literacia digital, exigindo uma interface autoexplicativa.

---

## 2. Metas Quantitativas e Critérios Mensuráveis

| Atributo de Qualidade | Meta Quantitativa / Critério de Aceitação |
| :--- | :--- |
| **Eficiência de Desempenho** | Tempo de resposta do endpoint de agendamento < 1.5 segundos para até 100 requisições simultâneas. |
| **Segurança** | Zero (0) vulnerabilidades de criticidade "Alta" ou "Crítica" no código e dependências. |
| **Confiabilidade** | Taxa de sucesso de requisições à API superior a 99.5% em ambiente de homologação. |
| **Usabilidade** | Taxa de conclusão de um agendamento por novos utilizadores superior a 90% sem auxílio de suporte. |

---

## 3. Metodologia de Validação e Descrição das Métricas (Âmbito do Projeto)

Esta seção descreve como o grupo validará a qualidade do software durante o desenvolvimento da disciplina.

### 3.1. Métricas Utilizadas
* **Tempo de Resposta Médio (TRM):** Tempo decorrido entre o envio da requisição de agendamento e o retorno do sucesso pelo servidor.
* **Densidade de Vulnerabilidades (DV):** Quantidade de falhas de segurança detetadas por análise estática de código.
* **Taxa de Sucesso de Testes (TST):** Percentagem de testes automatizados de integração que passam sem erros.
* **Taxa de Sucesso na Tarefa (TST-U):** Percentagem de utilizadores que conseguem finalizar um agendamento num teste de usabilidade simulado.

### 3.2. Ferramentas e Procedimentos de Medição
* **Para Desempenho:** Utilização da extensão *Network* do Google Chrome DevTools para medir o tempo de resposta de requisições isoladas.
* **Para Segurança:** Execução de ferramentas de análise estática gratuitas integrada ao repositório, como o **GitHub CodeQL** ou **npm audit** (para validar dependências).
* **Para Confiabilidade:** Implementação de testes unitários e de integração utilizando frameworks como **Jest** (JavaScript/TypeScript) ou **PyTest** (Python). A meta é atingir no mínimo 80% de cobertura de código (*Code Coverage*).
* **Para Usabilidade:** Aplicação de um teste de guerrilha com 3 a 5 utilizadores externos (colegas ou familiares), observando e anotando se conseguem concluir o fluxo de agendamento sozinho.

---

## 4. Métodos de Medição e Validação Avançados (Cenário Real Profissional)

Devido às restrições de tempo, infraestrutura e orçamento do ambiente académico, os seguintes métodos não serão executados neste projeto, mas seriam aplicados num cenário corporativo real conforme descrito abaixo:

### 4.1. Testes de Carga e Stress (Eficiência de Desempenho)
* *Inviabilidade no Projeto:* Exige infraestrutura dimensionada na nuvem (AWS/Azure) e ferramentas pagas para simular milhares de acessos concorrentes, o que geraria custos e complexidade fora do escopo.
* *Aplicação num Cenário Real:* Utilização da ferramenta **Apache JMeter** ou **K6** integrada à esteira de CI/CD. Seria simulado um cenário de "pico" (ex: segunda-feira de manhã, quando muitas pessoas marcam consultas) com 5.000 utilizadores simultâneos para avaliar o ponto de rutura do servidor e configurar o auto-escalamento (*Autoscaling*).

### 4.2. Testes de Penetração - Pentest (Segurança)
* *Inviabilidade no Projeto:* Análise estática (SAST) não deteta falhas lógicas complexas de autenticação. Um Pentest exige a contratação de profissionais certificados ou softwares especializados de proteção.
* *Aplicação num Cenário Real:* Contratação de uma empresa externa de cibersegurança para realizar um *Pentest Black Box* (ataque simulado sem conhecimento prévio do código) antes do lançamento oficial, tentando contornar a autenticação, forjar agendamentos e aceder a dados de outros pacientes.

### 4.3. Monitorização em Produção e SLA - Service Level Agreement (Confiabilidade)
* *Inviabilidade no Projeto:* O projeto não ficará publicado num ambiente produtivo real exposto a utilizadores comerciais diários para acumular métricas de *uptime*.
* *Aplicação num Cenário Real:* Integração de ferramentas de Observabilidade como **Datadog**, **New Relic** ou **Grafana/Prometheus**. Definição de um SLA de disponibilidade de 99.9% (máximo de 43 minutos de queda por mês), com alertas automáticos via Slack/PagerDuty para a equipa de engenharia caso o sistema fique instável.