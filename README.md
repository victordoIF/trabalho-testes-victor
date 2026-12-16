# Trabalho - Testando a Semana de Tecnologia

**Instituição:** IFCE - Campus Umirim  
**Curso:** Análise e Desenvolvimento de Sistemas - S4  
**Disciplina:** Testes e Qualidade de Software  
**Professor:** Roney Reis de Castro e Silva  
**Aluno:** Victor Manuel Cunha Santos  
**Semestre:** 2026.2

## Parte 1 - Pensar nos testes

O planejamento dos testes foi feito antes de acessar o sistema, usando as regras de negócio apresentadas no enunciado.

### 1a. Valores de borda

| Regra | Último valor aceito | Primeiro valor recusado ou que muda o resultado |
|---|---|---|
| M1 - Inscrições já confirmadas | 1 - Permite a segunda inscrição | 2 - Recusa a terceira inscrição confirmada |
| M2 - Vagas ocupadas | 19 - Inscrição confirmada | 20 - Lista de espera, se houver espaço |
| M2 - Pessoas na lista de espera | 4 - Aceita na lista de espera | 5 - Inscrição recusada |
| M4 - Dias que faltam | 2 - Inscrição permitida | 1 - Inscrição recusada |

### 1b. Tabela de decisão: quanto paga?

| Perfil | 1ª inscrição | 2ª inscrição | Lista de espera |
|---|---|---|---|
| Aluno do IFCE | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| Comunidade externa | R$ 15,00 | R$ 7,50 | R$ 0,00 |

A regra M5 diz que os alunos do IFCE são isentos de pagamento. Já os participantes da comunidade externa pagam R$ 15,00 na primeira inscrição e R$ 7,50 na segunda. A entrada na lista de espera é de graça, independentemente do perfil.

### 1c. Casos de teste

| ID | Entradas | Resultado esperado | Regra |
|---|---|---|---|
| CT01 | Aluno, sem inscrições, horário 14h, 5 vagas ocupadas, espera 0, faltam 10 dias | Confirmada, R$ 0,00 | M1, M5 |
| CT02 | Externo, sem inscrições, horário 10h, 8 vagas ocupadas, espera 0, faltam 6 dias | Confirmada, R$ 15,00 | M5 |
| CT03 | Externo, inscrito às 10h, solicita 14h, 12 vagas ocupadas, espera 0, faltam 5 dias | Confirmada, R$ 7,50 | M1, M5 |
| CT04 | Aluno, inscrito às 8h, solicita 10h, 3 vagas ocupadas, espera 0, faltam 4 dias | Confirmada, R$ 0,00 | M1, M5 |
| CT05 | Aluno, inscrito às 8h e 10h, solicita 14h, 6 vagas ocupadas, espera 0, faltam 7 dias | Recusada | M1 |
| CT06 | Aluno, sem inscrições, horário 9h, 19 vagas ocupadas, espera 0, faltam 5 dias | Confirmada, R$ 0,00 | M2 |
| CT07 | Aluno, sem inscrições, horário 9h, 20 vagas ocupadas, espera 0, faltam 5 dias | Lista de espera, R$ 0,00 | M2 |
| CT08 | Aluno, sem inscrições, horário 15h, 20 vagas ocupadas, espera 4, faltam 3 dias | Lista de espera, R$ 0,00 | M2 |
| CT09 | Aluno, sem inscrições, horário 15h, 20 vagas ocupadas, espera 5, faltam 3 dias | Recusada | M2 |
| CT10 | Aluno, inscrito às 14h, solicita 14h, 7 vagas ocupadas, espera 0, faltam 8 dias | Recusada | M3 |
| CT11 | Aluno, inscrito às 14h, solicita 16h, 7 vagas ocupadas, espera 0, faltam 8 dias | Confirmada, R$ 0,00 | M3 |
| CT12 | Aluno, sem inscrições, horário 11h, 10 vagas ocupadas, espera 0, faltam 2 dias | Confirmada, R$ 0,00 | M4 |
| CT13 | Aluno, sem inscrições, horário 11h, 10 vagas ocupadas, espera 0, falta 1 dia | Recusada | M4 |
| CT14 | Externo, sem inscrições, horário 13h, 2 vagas ocupadas, espera 0, faltam 0 dias | Recusada | M4 |
| CT15 | Externo, inscrito às 9h, solicita 15h, 20 vagas ocupadas, espera 2, faltam 4 dias | Lista de espera, R$ 0,00 | M2, M5 |


## Parte 2 - Executar os testes

| ID | Resultado esperado | Resultado obtido | Passou? |
|---|---|---|---|
| CT01 | Confirmada, R$ 0,00 | Confirmada, R$ 0,00 | Sim |
| CT02 | Confirmada, R$ 15,00 | Confirmada, R$ 15,00 | Sim |
| CT03 | Confirmada, R$ 7,50 | Confirmada, R$ 15,00 | Não |
| CT04 | Confirmada, R$ 0,00 | Confirmada, R$ 0,00 | Sim |
| CT05 | Recusada | Confirmada, R$ 0,00 | Não |
| CT06 | Confirmada, R$ 0,00 | Confirmada, R$ 0,00 | Sim |
| CT07 | Lista de espera, R$ 0,00 | Confirmada, R$ 0,00 | Não |
| CT08 | Lista de espera, R$ 0,00 | Confirmada, R$ 0,00 | Não |
| CT09 | Recusada | Confirmada, R$ 0,00 | Não |
| CT10 | Recusada | Inscrição recusada: conflito de horário. | Sim |
| CT11 | Confirmada, R$ 0,00 | Confirmada, R$ 0,00 | Sim |
| CT12 | Confirmada, R$ 0,00 | Inscrição recusada: inscrições encerradas. | Não |
| CT13 | Recusada | Inscrição recusada: inscrições encerradas. | Sim |
| CT14 | Recusada | Inscrição recusada: inscrições encerradas. | Sim |
| CT15 | Lista de espera, R$ 0,00 | Confirmada, R$ 15,00 | Não |

### Resumo dos testes

Foram executados os 15 casos de teste planejados na Parte 1.
Desses testes, 8 passaram e 7 apresentaram resultados diferentes
do esperado.

As principais falhas encontradas estão relacionadas ao valor
da segunda inscrição, ao limite de inscrições por participante,
ao controle de vagas e ao prazo de inscrição.

As evidências dos testes estão disponíveis na pasta `evidencias`.