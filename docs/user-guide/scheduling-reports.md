# Agendamento de relatórios

O agendamento de geração de relatórios é feita por meio de uma Tarefa.

Depois de [criada a tarefa](), o agendamento é configurado na aba "Triggers".

## Novo agendamento

Para criar um novo agendamento, clicar em "Create trigger".

Atribua um nome para este agendamento, por exemplo "Semanal".

Na seção "Schedule" (Calendário), escolha o tipo de schedule:

- **One**: a tarefa é executada uma única vez apenas.
- **Daily**: a tarefa é executada todos os dias.
- **Weekly**: a tarefa é executada uma vez por semana.
- **Monthly**: a tarefa é executada uma vez por mês.
- **Yearly**: a tarefa é executada uma vez por ano.

Defina a recorrência da execução em "Repeat every". Por padrão, o valor é "1", ou seja, será executada em períodos sequenciais, sem pular. Caso seja informado "2", um período será "pulado".

Cada opção permite configurações adicionais. Por exemplo, caso selecione a opção "Weekly" (Semanal), a página exibe os dias da semana para você selecionar quando deverá ser executado, podendo selecionar mais de um.

Definido o tipo de calendário, é necessário indicar a "Daily frequency" (Frequência diária) de execução. Ou seja, quantas vezes ela será executada no dia da execução da tarefa.

- **Once** (Uma vez): para executar a tarefa uma única vez no horário indicado.
- **Multiple times** (Muitas vezes): para executar a cada X horas ou minutos no dia, permitindo indicar o horário de início e fim.

Após indicar a frequência, você precisa indicar a partir de quando o sistema deve começar a executar a tarefa. 

Além disso, deve indicar o **Time zone** (Fuso-horário). No caso da SINFRA, deve ser America/Cuiaba.

É possível indicar regras para finalizar este agendamento, seja por quantidade de execuções (Event count), quanto por dia e hora.

## Executar uma tarefa

Para executar uma tarefa fora do calendário programado:

1. Abra a página de tarefas Task > Publish Task e localize a tarefa desejada.

2. Clique na engrenagem da coluna "Actions" e então **"Run now"**.

O sistema irá executar a tarefa imediatamente. 

Acompanhe a execução na página Admin > Task executions.