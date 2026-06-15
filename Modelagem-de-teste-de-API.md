# Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** `POST /validar`

## Partições de Equivalência — Data de Nascimento

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Data inválida | Data em formato incorreto ou inexistente | Data de nascimento inválida |
| **P2** | Data válida | Usuário com idade maior ou igual a 18 anos | Registrado com sucesso |

---

## Casos de teste

### CT01 — Partição P1: Data inválida
**Body:**
```json
{"data": "32/13/2024"}
```
<img width="1044" height="346" alt="image" src="https://github.com/user-attachments/assets/dc1c3ddc-e51f-44e0-8ed9-7f184a7332a4" />

### CT02 — Partição P2: Data válida
**Body:**
```json
{"data": "15/06/2025"}
```
<img width="844" height="185" alt="image" src="https://github.com/user-attachments/assets/8508237d-dcdc-4fd6-b8a4-3ae463a363ec" />

