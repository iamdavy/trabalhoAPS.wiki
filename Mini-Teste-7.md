# visão geral das classes e seus métodos
![Diagramas_de_classes drawio](https://github.com/user-attachments/assets/731d258d-9b41-43dc-b464-30578b19f4c0)


# Casos de uso usados : 
1. Cadastrar um Apartamento (CDU001)
2. Alugar um Apartamento (CDU002)
3. Encontrar um Colega de Quarto (CDU003)
4. Configurar a Localização de Busca (CDU004)


# Usando Desing pattern Fabrica de métodos:
## Cadastrar um Apartamento (CDU001)
### Diagrama
![Diagrama CDU0001 drawio](https://github.com/user-attachments/assets/5c99f00e-3ecf-434c-bed7-8cfde748a3fe)

### classes e interfaces
* Classe base "Imovel"


*** 

```java

 public abstract class Imovel {
    protected String id;
    protected String localizacao;
    protected double preco;
    protected int numeroDeQuartos;

    public Imovel(String id, String localizacao, double preco, int numeroDeQuartos) {
        this.id = id;
        this.localizacao = localizacao;
        this.preco = preco;
        this.numeroDeQuartos = numeroDeQuartos;
    }

    public abstract void exibirDetalhes();
} 
```

* Interface: "ImovelFactory"


```java
public interface ImovelFactory {
    Imovel criarImovel(String id, String localizacao, double preco, int numeroDeQuartos);
}

```
* Classe concreta: "Apartamento"
```java 
public class Apartamento extends Imovel {
    public Apartamento(String id, String localizacao, double preco, int numeroDeQuartos) {
        super(id, localizacao, preco, numeroDeQuartos);
    }

    @Override
    public void exibirDetalhes() {
        System.out.println("Apartamento ID: " + id + ", Localização: " + localizacao + ", Preço: " + preco + ", Quartos: " + numeroDeQuartos);
    }
}
```
* Classe Concreta: "ApartamentoFactory"
```java
public class ApartamentoFactory implements ImovelFactory {
    @Override
    public Imovel criarImovel(String id, String localizacao, double preco, int numeroDeQuartos) {
        return new Apartamento(id, localizacao, preco, numeroDeQuartos);
    }
}
```

* usando no main
```java
public class Main {
    public static void main(String[] args) {
        ImovelFactory apartamentoFactory = new ApartamentoFactory();
        Imovel apartamento = apartamentoFactory.criarImovel("101", "Rua A, Centro", 1200.00, 2);
        apartamento.exibirDetalhes();
    }
}
