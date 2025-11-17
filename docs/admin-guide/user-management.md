# Gestão de Usuários

O Qlik NPrinting possui um cadastro próprio de usuários e grupos, desvindulado aos usuários do Qlik Sense.

## Criar usuário

Para criar um usuário, no console Qlik NPrinting, acesso o menu Admin > Users.

Selecione **"Create user"**.

Preencha as informações básicas como email, nome, fuso-horário (America/Cuiaba) e locale (Português).

A aba "Details" possui campos que ajudam a identificar o usuário e setor. Não é obrigatório seu preenchimento.

Na aba "Distribution", é possível definir a pasta e subpasta no NPriting onde os relatórios do usuário serão salvos.

> O usuário pode acessar seus relatórios no portal [NewsStand](/user-guide/news-stand.md) do Qlik NPrinting.

Em "Groups", selecione o grupo de usuários que ele pertence. É possível ser adicionado em mais de um grupo.

Na aba "Filters", é possível selecionar filtros específicos para o usuário. Por padrão, pode ser deixado em branco.

Por fim, na aba "Roles" (Funções), é preciso selecionar qual perfil o usuário terá. Por padrão, para usuários comuns, selecionar "User" e "NewsStand User".