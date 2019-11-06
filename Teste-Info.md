## TDD(Desenvolvimento Orientado a Teste)
[TDD ou Test Driven Development(Desenvolvimento Orientado a Testes)](https://pt.wikipedia.org/wiki/Test-driven_development), é uma técnica que está relacionada a verificação e a validação de testes, baseando-se em um ciclo curto de repetições.

### Rspec
Rspec foi a ferramenta TDD adotada pela equipe, ela utiliza alguns princípios de BDD para facilitar o desenvolvimento dos testes, por isso é uma ferramenta bastante intuitiva de ser utilizada.

#### Escrevendo Teste(Exemplo)

```ruby
describe "A User (in general)" do
  include UserSpecHelper
  subject { Person.new }
  let(:admin) { Person.new(role: :admin) }
  
  context "setter methods" do
    it "should do this" do
       pending "some other thing"
       expect(subject.name).to eq 'x'
    end
  end
end
```

#### Realizando Testes

Os testes podem ser executados através do comando:

```
rake spec
```

Também é possível listar os testes realizados, pelo comando:

```
rake -T spec
```

E caso seja necessário, também é possível rodar cada modelo de teste individualmente, pelo comando:

```
rake spec/models/meumodelo_spec.rb
``` 

Ou caso seja necessário é possível rodar um teste específico do modelo, pelo comando:
```
rake spec/models/mymodel_spec.rb:27 # roda o teste 27
```

#### Instalação e Guias de Utilização
Para a instalação recomendamos que consulte o repositório do [github](https://github.com/rspec/rspec), para mais informações sobre o uso da ferramenta é possível consultar o documento [cheetsheets](https://devhints.io/rspec) contendo alguns dos comandos necessários para sua utilização. Em relação a formatação, adotamos este [guia de formatação.](https://github.com/rubocop-hq/rspec-style-guide)

## BDD(Desenvolvimento Guiado a Comportamento)
[BDD ou Behavior Driven Development(Desenvolvimento Guiado por Comportamento)](https://pt.wikipedia.org/wiki/Behavior_Driven_Development), é um técnica que se assemelha com TDD, pois também está relacionada a verificação e validação de testes, no entanto no processo de desenvolvimento utiliza-se a linguagem natural que permite concentrar as razões pelas quais o código deve ser criado, não focando em detalhes técnicos.

### Cucumber
Cucumber é uma ferramenta inteiramente BDD comumente utilizada na produção de aplicações em rails, com ela é possível a partir das estorias prover testes de acordo com a funcionalidade proposta pelas mesmas.

#### Escrevendo Teste(Exemplo)
```cucumber
# language: pt
# coding: utf-8
@autenticar
Funcionalidade: Autenticar Usuario
    Um usuário com uma conta no CaronaApp gostaria de autenticá-la.
    
    Providenciar se ele possui uma conta valida, e checar se esta conta existe no banco de dados.
    Cenario: Cenario 1
        Dado precondicoes
        Quando acoes
        Então resultados

   Cenario2: Cenario 2
   ....
```

### Executando Testes

É possível executar os testes realizados, através do comando:
```
cucumber
```

Individualmente é possível executar testes de cada arquivo ``.feature`` através das tags definidas no arquivo, assim o comando seria:

```
cucumber -t @nome_da_tag
```
No caso do exemplo mostrado, a tag definida foi ``@autenticar``, assim teremos que o comando será:

```
cucumber -t @autenticar
```

#### Instalação e Guias de Utilização
+ [Guia de Instalação](https://cucumber.io/docs/installation/ruby/)
+ [Documento CheetSheets](https://kolosek.com/cucumber-cheat-sheet/)
+ [Guia de Formatação](https://github.com/erran-r7/cucumber-style-guide)
+ [Execução de Testes](https://www.concrete.com.br/2018/08/20/cucumber-truques-e-dicas/)

## Cobertura de Testes
Para checar se os testes foram cobertos na maior parte dos casos de uso relevantes do sistema e para que o mesmo esteja aceitável, utilizamos a ferramenta [**SimpleCov**](https://github.com/colszowka/simplecov) que basicamente faz a cobertura de todos os testes do sistema, a meta da equipe normalmente é manter a taxa 80% de cobertura, para que seja lançada uma nova versão do software.