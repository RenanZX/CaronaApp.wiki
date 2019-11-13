## Processo de Desenvolvimento
O processo adotado pela equipe de desenvolvimento foi a de [desenvolvimento ágil](https://pt.wikipedia.org/wiki/Desenvolvimento_%C3%A1gil_de_software), acolhemos o método ágil por ser o método mais eficaz em alguns aspectos em relação produtividade. Para fins de comunicação e discussões da equipe, temos um canal IRC na plataforma discord, específico para os desenvolvedores discutirem sobre o desenvolvimento do projeto. 

**Canal de Desenvolvimento:** [Discord CaronaApp](https://discord.me/caronaapp)

## Estórias de Usuário

É necessário que a estória seja implementadas tão bem quanto transmitidas.Se o contexto e os objetivos estiverem claros, será mais fácil para ser desenvolvida,testada e referenciada.

### Sumário
A estrutura segue esta forma:
1. Eu como um [usuário preocupado com a história]
2. Desejo/quero [objetivo da história]
3. Para que [a razão da história]

exemplo: Eu como usuario do sistema, desejo me autenticar como cliente para fazer uma reserva.

### Descrição
Adotamos este template para criar estorias:

*Como foi mencionado tanto o tipo quanto a estória do usuário podem ser referência pelo pronome pessoal 'Eu'. Isto é útil para consistência da estória e evitar repetições no critério de aceitação.*

Mais informações a respeito podem ser consultadas neste [guia](https://github.com/AlphaFounders/style-guide/blob/master/agile-user-story.md)

## Requisitos de Sistema
Estes são os softwares que precisam ser instalados para o desenvolvimento da aplicação:

* [Git](https://git-scm.com/downloads) versão `2.24.0`
* [Ruby](https://www.ruby-lang.org/pt/downloads/) versão `2.6.5`
* [Ruby Gems](https://rubygems.org/pages/download) versão `2.6`
* [Rails](http://installrails.com/) versão `6.0.1`
* [PostgreSQL](https://www.postgresql.org/download/)

## Github

Sistema pelo qual a equipe utiliza para o controle de versões do sistema, é possível consultar [o guia para iniciantes](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners), para conhecer melhor a plataforma. A equipe também consulta este [guia rápido](https://rogerdudler.github.io/git-guide/index.pt_BR.html) para comandos de utilização e instalação do software git, oque facilita bastante sua utilização. [Clique aqui](https://github.com/RenanZX/CaronaApp) para acessar o link do repositório do software.

### Branches

As branches normalmente são nomeadas de acordo com a funcionalidade a ser implementada, ou defeito a ser consertado, de preferência utilize `caixa baixa`, isso facilita a digitação e o acesso as branches do repositório.

## Linguagem Ruby on Rails
A linguagem adotada pela equipe, é a linguagem ruby on rails, é necessário que siga o [Estilo de Codificação](https://github.com/RenanZX/CaronaApp/wiki/Estilo-de-Codifica%C3%A7%C3%A3o) definido pela equipe, também pode ser consultado o documento [cheetsheets](https://gist.github.com/mdang/95b4f54cadf12e7e0415) para o auxílio na implementação das estórias. Para os testes consulte a página de [informações sobre os testes](https://github.com/RenanZX/CaronaApp/wiki/Teste-Info) na própria wiki deste projeto.

### Instalação e Execução da Aplicação
1. Clone o repositorio: `git clone https://github.com/RenanZX/CaronaApp.git`.
2. Entre no reposítorio do projeto `cd CaronaApp`.
3. Execute o comando `bundle install` para gerenciar as dependências.
4. Se for a primeira vez que estiver executando, crie o banco de dados e faça a migração usando o comando  `bundle exec rake db:create` e `bundle exec rake db:migrate`.
5. Implante o servidor da aplicação executando o comando `rails s` na raiz do projeto.
6. A aplicação irá executar por padrão no endereço `localhost:3000`
7. Caso deseje ver se a aplicação está funcionando corretamente, vá para o endereço `http://localhost:3000` no seu navegador de internet.
8. Se deseja hospedar a aplicação em um IP ou porta diferente, apenas use o comando `run rails server -b $IP -p $PORTA`

### Criação do Banco de Dados
Esteja certo de que o postgres está efetivamente instalado em sua máquina.

1. Instale a interface da gema do rails: `run $ gem install pg`.
2. Configure o postgres na aplicação, você pode executar o comando `$ su - postgres` ou `$ sudo -u postgres psql`.
3. Após executar o comando do postgres, crie o banco: `# create role caronaapp with createdb login passowrd 'caronaapp';`

Ou também através dos seguintes comandos:

`# create user caronaapp with passwrod 'caronaapp';`

`# create database caronaapp owner caronaapp;`

`# alter user athene superuser createrole createdb replication;`

4. Volte ao terminal e configure o banco de dados pelo comando: `$ rake db:setup`
5. Para mais informações sobre o uso do **Postgres**, consulte este [guia de comandos](http://www.postgresqltutorial.com/postgresql-cheat-sheet/)