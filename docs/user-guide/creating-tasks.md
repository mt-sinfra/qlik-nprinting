# Criação de Tarefas

Uma tarefa permite configurar um serviço de entrega de um ou mais relatórios de uma aplicação do Qlik NPrinting, aplicar filtros específicos, especificar os destinatários, o formato de entrega e o agendamento.

Você precisa ter a função de Administrador, Desenvolvedor ou uma função personalizada para criar tarefas de publicação.

Para criar uma tarefa, faça o seguinte:

1. Acessar o menu principal **Tasks** e então **Publish task**. 
2. Clicar em **Create task**.
3. Informar um nome (**Name**) para a tarefa. Dica: use um nome que resuma o assunto, os destinatários e o formato.
4. Selecionar um **App** a partir da lista de seleção.
5. Deixe **Days to keep**, **Reports to keep**, and **Enabled** com seus valores padrão.
6. Na seção **Report security**, é possível definir uma senha para abrir (Password to open), uma senha para gravar (**Password to write**), ou ambos.
    - Esta parte é opcional. Esta senha será exigida para o usuário abrir o relatório anexado no e-mail.
7. Clicar em **Create**.

Após criar a tarefa, as demais abas ficam disponíveis para configuração.

## Adicionar relatórios

Para adicionar um ou mais relatórios, na aba **Reports** clicar em **Add report**.

1. Selecione um relatório da lista **Choose report**.
2. Ajuste o nome do relatório em **Friendly name** para refletir particularidades desta tarefa.
3. Selecione um formato de entrega em **Output format**.
3. Na lista **Quality**, selecione a qualidade de resolução das imagens no relatório, se existirem.
4. Deixe as caixas de seleção **Attach to email** and **Enabled** selecionadas.
5. Clique em **Add report**.

## Atribuindo um usuário a uma tarefa

Faça o seguinte:

1. Acesse a guia **Users/groups** e clique em **Add user or group**.
2. Clique na lista suspensa **Choose recipient** e selecione o usuário ou grupo ao qual a tarefa deve ser atribuída.
3. Marque as caixas de seleção **Enabled**, **NewsStand destination** e **E-mail destination**.
4. Clique em **Add recipient** para incluir destinatário.

O usuário está agora listado em **Users/groups**.

## Atribuindo filtros a uma tarefa

Faça o seguinte:

* Acesse a guia **Filters**.
* Use os botões de seta para mover os filtros para a caixa Itens selecionados. Esses filtros serão aplicados à tarefa.
* Clique em **Update task filters** para atualizar filtros da tarefa.

## Definindo um destino

Você pode definir NewsStand e e-mail como destinos. Todos os usuários adicionados no NewsStand têm acesso aos relatórios associados aos seus perfis.

Faça o seguinte:

1. Acesse a guia Destinos.
2. Habilite a caixa de seleção NewsStand para todos os usuários que devem acessar relatórios via NewsStand.
3. Habilite a caixa de seleção E-mail para todos os usuários que devem receber relatórios via e-mail.
4. Clique em Salvar.

## Mensagem de e-mail

Configure o e-mail que o sistema usará para enviar o relatório.

No assunto (**Subject**), informe o assunto do e-mail.

> É possível usar variávies em qualquer campo de configuração. Por exemplo: 
>
> `[Sinfralog] Contratos a vencer em 90 dias - SAAS - Situação em %%Variable_ContratosVenc90d_vDataHoraExecucao%%`.

No caso de um relatório HTML, para embutí-lo no corpo do e-mail, clique na caixa de texto de ***Body** e selecionar a tag **Reports**.

Clicar em **Save**.

## Agendando uma tarefa

Veja em [Agendando um relatório](scheduling-reports.md)