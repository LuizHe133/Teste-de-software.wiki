# Matriz de Riscos FMEA (Severidade × Ocorrência)

Esta matriz posiciona visualmente os modos de falha identificados na análise FMEA. O objetivo é priorizar o desenvolvimento com base na criticidade visual (Frequência vs. Impacto), independentemente do fator de detecção.

## Quadrantes de Risco
*  **Crítico (Zona Vermelha):** Exige ação imediata e bloqueia o lançamento.
*  **Moderado (Zona Amarela):** Precisa de plano de mitigação a curto/médio prazo.
*  **Baixo (Zona Verde):** Monitorar ou tratar com melhorias contínuas de UX/Processo.

---

## Representação Gráfica

| Severidade (Impacto) ↓ | Ocorrência (Frequência) → | | | |
| :---: | :---: | :---: | :---: | :---: |
| | **1 (Rara)** | **2 (Pouco Provável)** | **3/4 (Moderada)** | **5+ (Frequente)** |
| **10 (Catastrófica)** |  Vazamento de Dados *(LGPD)* | | | |
| **8 / 9 (Alta)** | |  Overbooking *(Concorrência)* |  Lembrete Não Enviado <br>  Lembrete c/ Erro de Data | |
| **6 / 7 (Média)** | | |  Falha na Sincronização |  Dificuldade no Onboarding |
| **1 a 5 (Baixa)** | | | | |

---

## Mapeamento dos Itens na Matriz

Para facilitar o rastreamento entre o gráfico e as ações de engenharia, os riscos foram distribuídos nos seguintes blocos de prioridade:

### 1. Zona Vermelha  (Ação Imediata)
* **Falha no Envio de Lembretes (S:8, O:4):** Alto impacto (ociosidade da clínica) e ocorrência moderada por depender de APIs externas. 
* **Lembrete com Dados Incorretos (S:8, O:3):** Gera retrabalho imediato para a recepção e frustração do paciente.

### 2. Zona Amarela  (Atenção e Planejamento)
* **Vazamento de Dados (S:10, O:1):** Embora a ocorrência seja considerada muito baixa devido às travas de segurança iniciais, a severidade jurídica e de imagem é máxima.
* **Overbooking de Horários (S:9, O:2):** Severidade alta por quebrar a confiança no produto principal (a agenda), mas controlável via travas de banco de dados.
* **Interface Complexa / Onboarding (S:6, O:5):** Severidade média para o software, mas com altíssima frequência se o público-alvo (médicos/psicólogos autônomos) não tiver afinidade com tecnologia.
* **Falha de Sincronização / Tela sem Atualizar (S:7, O:3):** Impacto moderado que pode causar gargalos operacionais se o profissional não atualizar a página.

---

## Como interpretar para o desenvolvimento
1. **Design de UX:** Deve focar em eliminar a falha de *Dificuldade no Onboarding* (mover a linha amarela para a verde).
2. **Infraestrutura e DevOps:** Devem focar em criar caminhos redundantes para as APIs de envio de mensagens para mover a *Falha no Envio* para a esquerda (reduzir ocorrência).