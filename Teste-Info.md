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

#### Instalação e Guias de Utilização
Para a instalação recomendamos que consulte o repositório do [github](https://github.com/rspec/rspec), para mais informações sobre o uso da ferramenta é possível consultar o documento [cheetsheets](https://devhints.io/rspec) contendo alguns dos comandos necessários para sua utilização. Em relação a formatação, adotamos este [guia de formatação.](https://github.com/rubocop-hq/rspec-style-guide)

## BDD(Desenvolvimento Guiado a Comportamento)
[BDD ou Behavior Driven Development(Desenvolvimento Guiado por Comportamento)](https://pt.wikipedia.org/wiki/Behavior_Driven_Development), é um técnica que se assemelha com TDD, pois também está relacionada a verificação e validação de testes, no entanto no processo de desenvolvimento utiliza-se a linguagem natural que permite concentrar as razões pelas quais o código deve ser criado, não focando em detalhes técnicos.

### Cucumber
Cucumber é uma ferramenta inteiramente BDD comumente utilizada na produção de aplicações em rails, com ela é possível a partir das estorias prover testes de acordo com a funcionalidade proposta pelas mesmas.

#### Escrevendo Teste(Exemplo)
```
Funcionalidade: Autenticar Usuario

    A user with an account at a bank would like to withdraw money from an ATM.

    Provided he has a valid account and debit or credit card, he should be allowed to make the transaction. The ATM will tend the requested amount of money, return his card, and subtract amount of the withdrawal from the user's account.

    Scenario: Scenario 1
        Given preconditions
        When actions
        Then results
```

#### Instalação e Guias de Utilização

## Cobertura de Testes
Para checar se os testes foram cobertos na maior parte dos casos de uso relevantes do sistema e para que o mesmo esteja aceitável, utilizamos a ferramenta **SimpleCov** que basicamente faz a cobertura de todos os testes do sistema, a meta da equipe normalmente é manter a taxa 80% de cobertura, para que seja lançada uma nova versão do software.