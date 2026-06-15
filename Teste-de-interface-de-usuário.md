# Modelagem de Teste Web — Tabela de Decisão

### Interface

<img width="873" height="637" alt="image" src="https://github.com/user-attachments/assets/b45db496-5532-49b5-80b5-35a595e2e94b" />

| Regras | CT1| CT2 |
| :--- | :--- | :--- 
| **Nome preenchido** | S | S |
| **Telefone Preenchido** | S | S |
| **E-mail preenchido** | S | S |
| **Data preenchida** | S | S |

# Casos de Teste Derivados da Tabela de Decisão

### CT1

| Campo | Valor|
| :--- | :--- 
| **Nome preenchido** | (vazio) |
| **Telefone Preenchido** | 123456789 |
| **E-mail preenchido** | sla@gmail.com |
| **Data preenchida** | 29/09/2026 |

### Resultado esperado
```json
Preencha nome e telefone.
```
<img width="879" height="570" alt="image" src="https://github.com/user-attachments/assets/b7913e04-c27f-4208-805c-f8ca245f65ab" />


### CT2


| Campo | Valor|
| :--- | :--- 
| **Nome preenchido** | luiz |
| **Telefone Preenchido** | 123456789 |
| **E-mail preenchido** | luiz@gmail.com |
| **Data preenchida** | 29/09/2026 |

### Resultado esperado
```json
Cadastrado com sucesso
```
<img width="860" height="597" alt="image" src="https://github.com/user-attachments/assets/e14cf0ca-cea4-46d5-b712-a97a7d305c0d" />


