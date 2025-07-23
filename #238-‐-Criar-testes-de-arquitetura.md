## Contexto

Para melhor testabilidade

Link da estória: https://github.com/users/leandrokuranaga/projects/8/views/1?pane=issue&itemId=121139528&issue=leandrokuranaga%7CFCG%7C238

## Repositório

https://github.com/leandrokuranaga/fcg

## Implementação

Criar uma classe de teste XUNIT na camada de test

<img width="1911" height="1023" alt="image" src="https://github.com/user-attachments/assets/cade6483-e502-4359-ae72-38086b89b297" />

Não esquecer de colocar na pasta correta, não criar na raíz do projeto mas em tests

<img width="1907" height="998" alt="image" src="https://github.com/user-attachments/assets/77dc1680-2008-4cce-adba-b5bbfc2eebf7" />

Instalar a biblioteca [NetArchTest](https://github.com/BenMorris/NetArchTest)

Criar uma pasta Infrastructure com uma classe BaseTest.cs

public abstract class BaseTest
{

 protected static readonly DomainAssembly = typeof(Entity).Assembly;
 protected static readonly ApplicationAssembly = typeof(??).Assembly;
 protected static readonly InfraStructureAssembly = typeof(DbContext).Assembly;
 protected static readonly ApiAssembly = typeof(Program).Assembly;
}

Criar outra pasta com nome Layers e uma classe LayerTests.cs

Public class LayerTests : BaseTest
{
[Fact]
public void DomainLayer_ShouldNotHaveDependencyOn_ApplicationLayer()
{
 var result = Types.InAssembly(DomainAssembly)
   .Should()
   .NotHaveDependencyOn(ApplicationAssembly.GetName().Name)
   .GetResult();

 result.IsSuccessful.Should().BeTrue();
}
}

A domain layer não pode ter dependencia com a camada de application, Infra.

A application Layer não pode ter dependencia com a camada de API e Infra

e a camada de Infra não pode ter dependencia com a camada de API

Criar uma pasta Domain com um arquivo DomainTest.cs

public class DomainTests : BaseTest
{
 [Fact]
 public void Entities_ShouldHave_PrivateParameterlessConstructor()
 {
  IEnumerable<Type> entityTypes = Types.InAssembly(DomainAssembly)
    .That()
    .Inherit(typeof(Entity))
    .GetTypes();

 var failingTypes = new List<Type>();
 foreach(Type entityType in entityTypes)
 {
  ConstructorInfo[] constructors = entityType.GetConstructors(BindingFlags.NonPublic | BindingFlags.Instance);

  if(!constructors.Any(c => c.IsPrivate && c.GetParameters().Length == 0))
  {
   failingTypes.Add(entitytype);
  }

 }
 failingTypes.Should().BeEmpty();
 }
}

Criar uma pasta Application com ApplicationTests.cs



public class ApplicationTests : BaseTest
{
 [Fact]
public void Validator_ShouldHave_NameEndingWith_Validator()
{
 var result = Types.InAssembly(ApplicationAssembly)
  .That()
  .Inherit(typeof(AbstractValidator<>))
  .Should()
  .HaveNameEndingWith("Validator")
  .GetResult();

  result.IsSuccessful.Should().BeTrue();
}

[Fact]
public void Validator_Should_NotBePublic()
{
 var result = Types.InAssembly(ApplicationAssembly)
  .That()
  .Inherit(typeof(AbstractValidator<>))
  .Should()
  .NotBePublic()
  .GetResult();

  result.IsSuccessful.Should().BeTrue();
}

}




