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
| Evidência | [CT03.png](evidencias/funcionais/CT03.png) |

Classifiquei como alta porque o participante está sendo cobrado acima do previsto pela regra M5.

![Evidência do BUG-01](evidencias/funcionais/CT03.png)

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
| Evidência | [CT05.png](evidencias/funcionais/CT05.png) |

Classifiquei como alta porque permitir mais de duas inscrições pode prejudicar a disponibilidade de vagas para os demais participantes.

![Evidência do BUG-02](evidencias/funcionais/CT05.png)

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
| Evidências | [CT07](evidencias/funcionais/CT07.png), [CT08](evidencias/funcionais/CT08.png), [CT09](evidencias/funcionais/CT09.png) e [CT15](evidencias/funcionais/CT15.png) |

Classifiquei como alta porque o sistema permite ultrapassar a capacidade do minicurso e não respeita o funcionamento da lista de espera.

Outras ocorrências do mesmo problema:

| Caso | Resultado esperado | Resultado obtido |
|---|---|---|
| CT08 | Lista de espera | Confirmada, R$ 0,00 |
| CT09 | Recusada | Confirmada, R$ 0,00 |
| CT15 | Lista de espera, R$ 0,00 | Confirmada, R$ 15,00 |

![Evidência CT07](evidencias/funcionais/CT07.png)

![Evidência CT08](evidencias/funcionais/CT08.png)

![Evidência CT09](evidencias/funcionais/CT09.png)

![Evidência CT15](evidencias/funcionais/CT15.png)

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
| Evidência | [CT12.png](evidencias/funcionais/CT12.png) |

Classifiquei como alta porque o sistema impede que os participantes façam inscrições dentro do prazo permitido.

![Evidência do BUG-04](evidencias/funcionais/CT12.png)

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

## Parte 6 - Testar a segurança

### 6a. Entradas inválidas

| ID | Campo | Valor digitado | Resultado esperado | Resultado obtido | Passou? |
|---|---|---|---|---|---|
| SEG-T01 | Vagas ocupadas | -5 | Recusar e informar valor inválido | Inscrição confirmada, R$ 0,00 | Não |
| SEG-T02 | Pessoas na lista de espera | abc | Recusar entrada sem numero | Inscrição confirmada, R$ 0,00 | Não |
| SEG-T03 | Dias restantes | Vazio | Solicitar o preenchimento do campo | Inscrição recusada: inscrições encerradas | Não |
| SEG-T04 | Vagas ocupadas | 2.5 | Recusar valor decimal | Inscrição confirmada, R$ 0,00 | Não |
| SEG-T05 | Pessoas na lista de espera | 999999 | Recusar valor acima do limite | Inscrição confirmada, R$ 0,00 | Não |

Os testes mostraram falhas na validação de entradas. O sistema aceitou valores que não eram pra serem aceitos, de acordo com as regras e, no caso do campo vazio, apresentou uma mensagem inadequada. A aceitação de uma quantidade negativa de vagas ocupadas pode gerar informações incorretas sobre a disponibilidade de vagas e comprometer o controle das inscrições.

### 6b. Entradas maliciosas

| ID | Entrada testada | Resultado esperado | Resultado obtido | Passou? |
|---|---|---|---|---|
| SEG-T06 | Marcação HTML em negrito | Exibir a entrada como texto, sem interpretar HTML | O horário 14h apareceu em negrito | Não |
| SEG-T07 | Entrada com código JS, conforme o enunciado | Exibir como texto, sem executar código | O navegador executou o código e exibiu um alerta com a mensagem XSS | Não |

Nos dois testes, o sistema interpretou o conteúdo digitado em vez de tratar ele apenas como texto. No primeiro, o horário apareceu em negrito e no segundo, ocorreu a execução de JS. Em um sistema real, essa falha poderia permitir a exposição de informações pessoais a terceiros sem o conhecimento ou a autorização dos participantes.

### 6c. Exposição de dados

Ao verificar a lista de inscritos, identifiquei que o sistema mostra nome, CPF, e-mail e telefone dos participantes para todos que acessam a lista. Informações como CPF, e-mail e telefone não precisam estar disponíveis publicamente, pois não são necessárias para a consulta de uma lista de presença. Em um sistema real, essa exposição seria contrária aos princípios de necessidade e segurança previstos no artigo 6º da LGPD, podendo comprometer a privacidade dos participantes. Uma solução seria restringir o acesso a essas informações apenas aos responsáveis autorizados pelo evento. Os dados do simulador são fictícios. Mesmo assim, ocultei os valores de CPF, e-mail e telefone na evidência.

**Referência:** [Lei nº 13.709/2018 - LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)

![Evidência da exposição de dados](evidencias/seguranca/SEG-T08.png)

### 6d. Registrar e proteger

#### SEG-01 - Validação inadequada de entradas

| Campo | Descrição |
|---|---|
| ID | SEG-01 |
| Título | Sistema não valida corretamente os campos numéricos |
| Tipo | Entrada inválida |
| Regra | Validação de entradas e integridade dos dados |
| Casos de teste | SEG-T01, SEG-T02, SEG-T03, SEG-T04 e SEG-T05 |
| Passos | Selecionar aluno do IFCE, deixar as inscrições anteriores vazias, informar horário das 14h, -5 vagas ocupadas, 0 pessoas na lista de espera e 10 dias restantes. Clicar em Inscrever |
| Esperado | Recusar o valor negativo e informar o erro |
| Obtido | Inscrição confirmada, R$ 0,00 |
| Gravidade | Alta |
| Evidências | [SEG-T01](evidencias/seguranca/SEG-T01.png), [SEG-T02](evidencias/seguranca/SEG-T02.png), [SEG-T03](evidencias/seguranca/SEG-T03.png), [SEG-T04](evidencias/seguranca/SEG-T04.png) e [SEG-T05](evidencias/seguranca/SEG-T05.png) |

Classifiquei como alta porque a falta de validação permite que informações inválidas sejam utilizadas no processamento das inscrições.

![Evidência SEG-T01](evidencias/seguranca/SEG-T01.png)

![Evidência SEG-T02](evidencias/seguranca/SEG-T02.png)

![Evidência SEG-T03](evidencias/seguranca/SEG-T03.png)

![Evidência SEG-T04](evidencias/seguranca/SEG-T04.png)

![Evidência SEG-T05](evidencias/seguranca/SEG-T05.png)

#### SEG-02 - Vulnerabilidade XSS

| Campo | Descrição |
|---|---|
| ID | SEG-02 |
| Título | Sistema interpreta HTML e permite a execução indevida de JS |
| Tipo | XSS |
| Regra | Tratamento seguro das entradas do usuário |
| Casos de teste | SEG-T06 e SEG-T07 |
| Passos | Preencher o formulário com dados válidos, inserir os exemplos da Parte 6b do enunciado no campo de horário do minicurso e clicar em Inscrever. Realizar um teste por vez |
| Esperado | Exibir o conteúdo como texto, sem interpretar HTML ou executar o JS |
| Obtido | No primeiro teste, o horário apareceu em negrito e no segundo, o navegador exibiu um alerta com a mensagem XSS |
| Gravidade | Alta |
| Evidências | [SEG-T06](evidencias/seguranca/SEG-T06.png) e [SEG-T07](evidencias/seguranca/SEG-T07.png) |

Classifiquei como alta porque a execução indevida de código no navegador pode comprometer a segurança e a privacidade dos usuários em um sistema real.

![Evidência SEG-T06](evidencias/seguranca/SEG-T06.png)

![Evidência SEG-T07](evidencias/seguranca/SEG-T07.png)

#### SEG-03 - Exposição indevida de dados pessoais

| Campo | Descrição |
|---|---|
| ID | SEG-03 |
| Título | Dados pessoais dos participantes disponíveis na lista de inscritos |
| Tipo | Exposição de dados |
| Regra | Privacidade e proteção de dados |
| Caso de teste | SEG-T08 |
| Passos | Abrir a página do sistema e visualizar a seção "Inscritos no minicurso" |
| Esperado | Exibir apenas as informações necessárias para a consulta da lista de presença |
| Obtido | A lista apresenta nome, CPF, e-mail e telefone dos participantes |
| Gravidade | Alta |
| Evidência | [SEG-T08.png](evidencias/seguranca/SEG-T08.png) |

Classifiquei como alta porque, em um sistema real, a exposição desnecessária dessas informações poderia comprometer a privacidade dos participantes.

![Evidência SEG-T08](evidencias/seguranca/SEG-T08.png)

#### Teste automatizado para evitar regressão

**Falha escolhida:** SEG-01 - Validação inadequada de entradas.

Utilizaria testes unitários para verificar a validação dos campos numéricos. Os testes enviariam valores negativos, textos, valores decimais, campos vazios e números acima dos limites permitidos. O resultado esperado seria a rejeição de todas as entradas inválidas. Também testaria valores válidos para garantir que a correção não impeça o funcionamento normal do sistema. Esses testes seriam executados automaticamente a cada push, utilizando o GitHub Actions, para identificar possíveis regressões.

## Parte 7 - Testar o desempenho

### 7a. Carga crescente

Executei sete testes de carga simulados, aumentando a quantidade de usuários simultâneos. Cada teste representa um período de 30 segundos.

| Usuários | Vazão (req/s) | Média (ms) | p95 (ms) | Erros (%) |
|---|---|---|---|---|
| 10 | 17 | 81 | 152 | 0,0 |
| 50 | 83 | 100 | 220 | 0,0 |
| 100 | 151 | 163 | 408 | 0,0 |
| 150 | 164 | 427 | 1270 | 9,8 |
| 200 | 217 | 436 | 1569 | 31,6 |
| 300 | 327 | 432 | 1996 | 53,8 |
| 400 | 442 | 421 | 2309 | 66,0 |

Evidências: [10 usuários](evidencias/desempenho/DES-T01.png), [50 usuários](evidencias/desempenho/DES-T02.png), [100 usuários](evidencias/desempenho/DES-T03.png), [150 usuários](evidencias/desempenho/DES-T04.png), [200 usuários](evidencias/desempenho/DES-T05.png), [300 usuários](evidencias/desempenho/DES-T06.png) e [400 usuários](evidencias/desempenho/DES-T07.png).

![Resultados dos testes de carga](evidencias/desempenho/DES-T07.png)

### 7b. Critério de aceitação

Para 200 usuários simultâneos, o sistema devia ter apresentado um p95 de até 500 ms e uma taxa de erros abaixo de 1%.

| Critério | Esperado | Obtido | Passou? |
|---|---|---|---|
| p95 | Até 500 ms | 1569 ms | Não |
| Taxa de erros | Menor que 1% | 31,6% | Não |

O sistema foi reprovado nos dois critérios de aceitação.

#### DES-01 - Desempenho insuficiente com 200 usuários simultâneos

| Campo | Descrição |
|---|---|
| ID | DES-01 |
| Título | Sistema não atende aos critérios de desempenho com 200 usuários simultâneos |
| Regra | Critérios de aceitação de desempenho |
| Caso de teste | DES-T05 |
| Passos | Abrir a seção de teste de carga, escolher 200 usuários simultâneos e clicar em Rodar teste de carga |
| Esperado | p95 de até 500 ms e taxa de erros inferior a 1% |
| Obtido | p95 de 1569 ms e taxa de erros de 31,6% |
| Gravidade | Alta |
| Evidência | [DES-T05.png](evidencias/desempenho/DES-T05.png) |

Classifiquei como alta porque em um sistema real, a demora nas respostas e a quantidade de erros poderiam prejudicar as inscrições de vários participantes.

![Evidência DES-01](evidencias/desempenho/DES-T05.png)

### 7c. Limite de capacidade

Entre as cargas testadas, a maior quantidade de usuários que atendeu aos dois critérios foi 100, com p95 de 408 ms e nenhum erro. A primeira carga que apresentou resultados fora dos limites foi a de 150 usuários, com p95 de 1270 ms e 9,8% de erros. Isso mostra que o desempenho começa a apresentar problemas entre 100 e 150 usuários simultâneos, considerando os cenários testados. Não é possível determinar o limite exato sem testar outras quantidades nesse intervalo. A partir de 150 usuários, o p95 e a taxa de erros continuaram aumentando conforme a carga cresceu, chegando a 2309 ms e 66% de erros com 400 usuários simultâneos.

### 7d. Análise das métricas

**1. A média de resposta praticamente não muda entre 150 e 400 usuários. Isso significa que o sistema continua funcionando bem?**

Não. A média passou de 427 ms para 421 ms, mas o p95 aumentou de 1270 ms para 2309 ms e a taxa de erros passou de 9,8% para 66%. A média pode esconder respostas muito lentas e falhas, por isso é importante dá uma olhada as outras métricas.

**2. A vazão continua aumentando até 400 usuários. Isso é um bom sinal?**

Não necessariamente. A vazão aumentou de 164 para 442 requisições por segundo entre 150 e 400 usuários, mas a quantidade de erros também subiu. Requisições que falham rapidamente podem contribuir para uma vazão maior, sem representar uma melhoria no desempenho.

### 7e. Tipo de teste de desempenho

Utilizaria um teste de pico (Spike Test), pois na abertura das inscrições, centenas de participantes podem acessar o sistema de forma repentina. Esse teste permitiria verificar como o sistema se comporta diante de um aumento brusco na quantidade de usuários simultâneos.