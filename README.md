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
| CT10 | Recusada | Inscrição recusada: conflito de horário | Sim |
| CT11 | Confirmada, R$ 0,00 | Confirmada, R$ 0,00 | Sim |
| CT12 | Confirmada, R$ 0,00 | Inscrição recusada: inscrições encerradas | Não |
| CT13 | Recusada | Inscrição recusada: inscrições encerradas | Sim |
| CT14 | Recusada | Inscrição recusada: inscrições encerradas | Sim |
| CT15 | Lista de espera, R$ 0,00 | Confirmada, R$ 15,00 | Não |

### Resumo dos testes

Foram executados os 15 casos de teste planejados na Parte 1.
Desses testes, 8 passaram e 7 apresentaram resultados diferentes
do esperado.

As principais falhas encontradas estão relacionadas ao valor
da segunda inscrição, ao limite de inscrições por participante,
ao controle de vagas e ao prazo de inscrição.

As evidências dos testes estão disponíveis na pasta `evidencias`.

## Parte 3 - Relatar os bugs

### BUG-01 - Cobrança incorreta na segunda inscrição

| Campo | Descrição |
|---|---|
| ID | BUG-01 |
| Título | Valor incorreto na segunda inscrição da comunidade externa |
| Regra | M5 |
| Caso de teste | CT03 |
| Passos | Selecionar comunidade externa, informar uma inscrição às 10h, solicitar o minicurso das 14h, informar 12 vagas ocupadas, 0 pessoas na lista de espera e 5 dias restantes. Clicar em Inscrever |
| Esperado | Inscrição confirmada, R$ 7,50 |
| Obtido | Inscrição confirmada, R$ 15,00 |
| Gravidade | Alta |
| Evidência | [CT03.png](evidencias/CT03.png) |

Classifiquei como alta porque o participante está sendo cobrado acima do previsto pela regra M5.

![Evidência do BUG-01](evidencias/CT03.png)

### BUG-02 - Limite de inscrições não respeitado

| Campo | Descrição |
|---|---|
| ID | BUG-02 |
| Título | Sistema permite confirmar uma terceira inscrição |
| Regra | M1 |
| Caso de teste | CT05 |
| Passos | Selecionar aluno do IFCE, informar inscrições às 8h e 10h, solicitar o minicurso das 14h, informar 6 vagas ocupadas, 0 pessoas na lista de espera e 7 dias restantes. Clicar em Inscrever |
| Esperado | Inscrição recusada |
| Obtido | Inscrição confirmada, R$ 0,00 |
| Gravidade | Alta |
| Evidência | [CT05.png](evidencias/CT05.png) |

Classifiquei como alta porque permitir mais de duas inscrições pode prejudicar a disponibilidade de vagas para os demais participantes.

![Evidência do BUG-02](evidencias/CT05.png)

### BUG-03 - Inscrições confirmadas em minicursos lotados

| Campo | Descrição |
|---|---|
| ID | BUG-03 |
| Título | Sistema confirma inscrições mesmo com todas as vagas ocupadas |
| Regra | M2 |
| Casos de teste | CT07, CT08, CT09 e CT15 |
| Passos | Selecionar aluno do IFCE, deixar as inscrições anteriores vazias, informar horário das 9h, 20 vagas ocupadas, 0 pessoas na lista de espera e 5 dias restantes. Clicar em Inscrever |
| Esperado | Entrada na lista de espera, sem cobrança |
| Obtido | Inscrição confirmada, R$ 0,00 |
| Gravidade | Alta |
| Evidências | [CT07](evidencias/CT07.png), [CT08](evidencias/CT08.png), [CT09](evidencias/CT09.png) e [CT15](evidencias/CT15.png) |

Classifiquei como alta porque o sistema permite ultrapassar a capacidade do minicurso e não respeita o funcionamento da lista de espera.

Outras ocorrências do mesmo problema:

| Caso | Resultado esperado | Resultado obtido |
|---|---|---|
| CT08 | Lista de espera | Confirmada, R$ 0,00 |
| CT09 | Recusada | Confirmada, R$ 0,00 |
| CT15 | Lista de espera, R$ 0,00 | Confirmada, R$ 15,00 |

![Evidência CT07](evidencias/CT07.png)

![Evidência CT08](evidencias/CT08.png)

![Evidência CT09](evidencias/CT09.png)

![Evidência CT15](evidencias/CT15.png)

### BUG-04 - Inscrições encerradas antes do prazo

| Campo | Descrição |
|---|---|
| ID | BUG-04 |
| Título | Sistema recusa inscrição faltando exatamente dois dias |
| Regra | M4 |
| Caso de teste | CT12 |
| Passos | Selecionar aluno do IFCE, deixar as inscrições anteriores vazias, informar horário das 11h, 10 vagas ocupadas, 0 pessoas na lista de espera e 2 dias restantes. Clicar em Inscrever |
| Esperado | Inscrição confirmada, R$ 0,00 |
| Obtido | Inscrição recusada: inscrições encerradas |
| Gravidade | Alta |
| Evidência | [CT12.png](evidencias/CT12.png) |

Classifiquei como alta porque o sistema impede que os participantes façam inscrições dentro do prazo permitido.

![Evidência do BUG-04](evidencias/CT12.png)

## Parte 4 - Planejar o TDD

Escolhi seis casos de teste da Parte 1, começando pelos mais simples e acrescentando as outras regras aos poucos.

| Ciclo | Caso | Por que este agora? | O que mudar no código |
|---|---|---|---|
| 1 | CT01 | É o cenário mais simples de inscrição | Retornar inscrição confirmada com valor de R$ 0,00 |
| 2 | CT02 | Permite diferenciar os perfis dos participantes | Adicionar a cobrança de R$ 15,00 na primeira inscrição da comunidade externa |
| 3 | CT05 | Verifica o limite de inscrições por participante | Recusar uma terceira inscrição confirmada |
| 4 | CT07 | Verifica o que acontece quando não existem vagas disponíveis | Encaminhar o participante para a lista de espera quando o minicurso estiver lotado e houver espaço na lista de espera |
| 5 | CT10 | Verifica se os horários das inscrições são compatíveis | Recusar a confirmação quando existir conflito de horário |
| 6 | CT13 | Acrescenta a validação do prazo de inscrição | Recusar inscrições quando faltarem menos de dois dias |

Em cada ciclo, escreveria primeiro o teste, verificaria a falha e faria apenas a implementação necessária para passar. Depois melhoraria o código, mantendo os testes anteriores aprovados.

## Parte 5 - Pensar na automação

### 5a. Pirâmide de testes

| Caso | Nível de teste | Por quê? |
|---|---|---|
| CT03 | Unitário | Verifica o cálculo do valor da segunda inscrição, sem precisar acessar a interface |
| CT12 | Unitário | Verifica a regra do prazo de inscrição a partir da quantidade de dias restantes |
| CT07 | API | Verifica se o servidor retorna corretamente a entrada na lista de espera quando o minicurso está lotado |
| CT01 | E2E | Verifica o processo de inscrição pela interface, desde o preenchimento dos campos até a confirmação apresentada ao participante |

### 5b. Planejamento de um teste E2E

**Caso escolhido:** CT01 - Inscrição de aluno do IFCE.

1. Abrir a página de inscrições;
2. Aguardar o formulário ficar disponível;
3. Selecionar o perfil Aluno do IFCE;
4. Deixar o campo de inscrições anteriores vazio;
5. Informar o horário das 14h;
6. Informar 5 vagas ocupadas, 0 pessoas na lista de espera e 10 dias restantes;
7. Clicar no botão Inscrever;
8. Aguardar a mensagem de resultado aparecer na tela;
9. Verificar se a inscrição foi confirmada no minicurso das 14h;
10. Verificar se o valor apresentado é R$ 0,00.

Utilizaria o Playwright para automatizar esse fluxo, pois ele permite simular as ações do usuário no navegador e verificar o resultado apresentado na interface.

### 5c. Integração contínua (CI)

| Tipo de teste | Quando executar |
|---|---|
| Unitários | A cada push |
| API | A cada pull request |
| E2E | Toda noite |

Executaria os testes unitários a cada push por serem mais rápidos. Os testes de API seriam executados antes da integração das alterações, e os testes E2E durante a noite, pois levam mais tempo.