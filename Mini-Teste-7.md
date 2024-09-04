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
```
* Fabrica para Apartamento
```java
// Fábrica específica para Apartamento
public class ApartamentoFactory implements ImovelFactory {
    @Override
    public Imovel criarImovel(String id, String localizacao, double preco, int numeroDeQuartos) {
        return new Apartamento(id, localizacao, preco, numeroDeQuartos);
    }
}
```

## Alugar um Apartamento(CDU002)
### Diagrama

![Diagrama CDU002 drawio](https://github.com/user-attachments/assets/e4c4aa35-5469-40b8-bcb0-6ec28f3d987c)


### classes e interfaces
* Classe base: "Usuario"

```java 
public abstract class Usuario {
    protected String id;
    protected String nome;
    protected String email;
    protected String senha;

    public Usuario(String id, String nome, String email, String senha) {
        this.id = id;
        this.nome = nome;
        this.email = email;
        this.senha = senha;
    }

    public abstract void realizarLogin();
}

```

* Interface: "UsuarioFactory"

```java
public interface UsuarioFactory {
    Usuario criarUsuario(String id, String nome, String email, String senha);
}
```
* Classe Concreta: "Universitario"

```java
public class Universitario extends Usuario {
    public Universitario(String id, String nome, String email, String senha) {
        super(id, nome, email, senha);
    }

    @Override
    public void realizarLogin() {
        System.out.println("Login realizado pelo universitário: " + nome);
    }

    public void alugarApartamento(Apartamento apartamento, Proprietario proprietario) {
        System.out.println("Tentando alugar apartamento com o proprietário: " + proprietario.nome);
        // Lógica de aluguel
    }
}
```
* Classe Concreta: "Proprietario"
```java 
public class Proprietario extends Usuario {
    public Proprietario(String id, String nome, String email, String senha) {
        super(id, nome, email, senha);
    }

    @Override
    public void realizarLogin() {
        System.out.println("Login realizado pelo proprietário: " + nome);
    }
}
```
* Classe Concreta: "UniversitarioFactory"

```java
public class universitarioFactory implements UsuarioFactory {
    @Override
    public Usuario criarUsuario(String id, String nome, String email, String senha) {
        return new Proprietario(id, nome, email, senha);
    }
}
```
* Classe Concreta: "ProprietarioFactory"
```java
public class ProprietarioFactory implements UsuarioFactory {
    @Override
    public Usuario criarUsuario(String id, String nome, String email, String senha) {
        return new Proprietario(id, nome, email, senha);
    }
}
```
* Uso no main
```java
public class Main {
    public static void main(String[] args) {
        UsuarioFactory universitarioFactory = new UniversitarioFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");

        UsuarioFactory proprietarioFactory = new ProprietarioFactory();
        Proprietario proprietario = (Proprietario) proprietarioFactory.criarUsuario("1", "João", "joao@example.com", "senha123");

        ImovelFactory apartamentoFactory = new ApartamentoFactory();
        Apartamento apartamento = (Apartamento) apartamentoFactory.criarImovel("101", "Rua A, Centro", 1200.00, 2);

        universitario.alugarApartamento(apartamento, proprietario);
    }
}
```
## Alugar um Apartamento(CDU003)
### Diagrama

![Diagrama CDU003 drawio](https://github.com/user-attachments/assets/4643554e-638b-4b88-8498-00f2d9276afe)


### Classes e interfaces

* Classe concreta: "Postagem"
```java
public class Postagem {
    private String descricao;
    private Universitario usuario;
    private boolean disponibilidade;

    public Postagem(String descricao, Universitario usuario) {
        this.descricao = descricao;
        this.usuario = usuario;
        this.disponibilidade = true;
    }

    public void publicarPostagem() {
        System.out.println("Postagem publicada: " + descricao);
    }

    public void responderPostagem(Universitario interessado) {
        System.out.println("Iniciando chat entre " + usuario.nome + " e " + interessado.nome);
        boolean acordo = true;  
        if (acordo) {
            this.disponibilidade = false;
            System.out.println("Colega de quarto encontrado.");
        } else {
            System.out.println("Negociação falhou. Postagem ainda disponível.");
        }
    }
}
```
* Interface: 
```java

public interface PostagemFactory {
    Postagem criarPostagem(String descricao, Universitario usuario);
}
```
* Classe concreta: " PostagemFactoryImpl"

```java

public class PostagemFactoryImpl implements PostagemFactory {
    @Override
    public Postagem criarPostagem(String descricao, Universitario usuario) {
        return new Postagem(descricao, usuario);
    }
}

```

* Uso no Main
```java
public class Main {
    public static void main(String[] args) {
        UsuarioFactory universitarioFactory = new UniversitarioFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");

        UsuarioFactory proprietarioFactory = new ProprietarioFactory();
        Proprietario proprietario = (Proprietario) proprietarioFactory.criarUsuario("1", "João", "joao@example.com", "senha123");

        ImovelFactory apartamentoFactory = new ApartamentoFactory();
        Apartamento apartamento = (Apartamento) apartamentoFactory.criarImovel("101", "Rua A, Centro", 1200.00, 2);

        universitario.alugarApartamento(apartamento, proprietario);
    }
}
```
## Alugar um Apartamento(CDU004)
### Diagrama

![Diagrama CDU004 drawio](https://github.com/user-attachments/assets/112ae7da-a93a-4574-a7f8-2831ef6a90e5)

### classes e interfaces
* Classe PrefenciaDeBusca:
```java

public class PreferenciaDeBusca {
    private Usuario usuario;
    private List<String> localizacoes;

    public PreferenciaDeBusca(Usuario usuario) {
        this.usuario = usuario;
        this.localizacoes = new ArrayList<>();
    }

    public void adicionarLocalizacao(String localizacao) {
        if (!localizacao.isEmpty()) {
            localizacoes.add(localizacao);
            System.out.println("Localização adicionada: " + localizacao);
        } else {
            System.out.println("Localização inválida.");
        }
    }

    public void salvarPreferencias() {
        System.out.println("Preferências de busca salvas.");
    }
}
```
* Interface: 
```java

public interface PreferenciaDeBuscaFactory {
    PreferenciaDeBusca criarPreferenciaDeBusca(Usuario usuario);
}
```
* Classe Concreta : "PreferenciaDeBuscaFactoryImpl "

```java

public class PreferenciaDeBuscaFactoryImpl implements PreferenciaDeBuscaFactory {
    @Override
    public PreferenciaDeBusca criarPreferenciaDeBusca(Usuario usuario) {
        return new PreferenciaDeBusca(usuario);
    }
}

```
* Uso no main
```java
public class Main {
    public static void main(String[] args) {
        UsuarioAbstractFactory universitarioFactory = new UniversitarioAbstractFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");

        PreferenciaAbstractFactory preferenciaFactory = new PreferenciaDeBuscaFactory();
        PreferenciaDeBusca preferencias = preferenciaFactory.criarPreferencia(universitario);
        preferencias.adicionarLocalizacao("Centro");
        preferencias.salvarPreferencias();
    }
}
```

# Usando Desing pattern Fabrica Abstrata:

## Cadastrar um Apartamento (CDU001)

### Diagrama
![Diagrama CDU001ABS drawio](https://github.com/user-attachments/assets/b0b68166-08fc-448f-8d68-ac91a4d9faa2)

### classes e interfaces
* Interface Abstract Factory: ImovelAbstractFactory
```java
public interface ImovelAbstractFactory {
    Imovel criarImovel(String id, String localizacao, double preco, int numeroDeQuartos);
}
```
* Classe Concreta: ApartamentoAbstractFactory
```java

public class ApartamentoAbstractFactory implements ImovelAbstractFactory {
    @Override
    public Imovel criarImovel(String id, String localizacao, double preco, int numeroDeQuartos) {
        return new Apartamento(id, localizacao, preco, numeroDeQuartos);
    }
}

```
* Uso no Main
```java
public class Main {
    public static void main(String[] args) {
        ImovelAbstractFactory apartamentoFactory = new ApartamentoAbstractFactory();
        Imovel apartamento = apartamentoFactory.criarImovel("101", "Rua A, Centro", 1200.00, 2);
        apartamento.exibirDetalhes();
    }
}
```

## Alugar um Apartamento (CDU002)

### Diagrama
![Diagrama CDU002ABS drawio](https://github.com/user-attachments/assets/457adad0-a825-434c-8803-c4d1b3f49688)


### classes e interfaces
* Interface
```java


public interface UsuarioAbstractFactory {
    Usuario criarUsuario(String id, String nome, String email, String senha);
}
```
* Fábrica Abstrata
```java

public class UniversitarioAbstractFactory implements UsuarioAbstractFactory {
    @Override
    public Usuario criarUsuario(String id, String nome, String email, String senha) {
        return new Universitario(id, nome, email, senha);
    }
}


public class ProprietarioAbstractFactory implements UsuarioAbstractFactory {
    @Override
    public Usuario criarUsuario(String id, String nome, String email, String senha) {
        return new Proprietario(id, nome, email, senha);
    }
}

```
* uso no Main

```java
public class Main {
    public static void main(String[] args) {
        UsuarioAbstractFactory universitarioFactory = new UniversitarioAbstractFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");

        UsuarioAbstractFactory proprietarioFactory = new ProprietarioAbstractFactory();
        Proprietario proprietario = (Proprietario) proprietarioFactory.criarUsuario("1", "João", "joao@example.com", "senha123");

        ImovelAbstractFactory apartamentoFactory = new ApartamentoAbstractFactory();
        Apartamento apartamento = (Apartamento) apartamentoFactory.criarImovel("101", "Rua A, Centro", 1200.00, 2);

        universitario.alugarApartamento(apartamento, proprietario);
    }
}

```



## Encontrar um Colega de Quarto (CDU003)

### Diagrama
![Diagrama CDU003ABS drawio](https://github.com/user-attachments/assets/fe5ca013-875d-47dd-b323-906554ce5240)


### classes e interfaces
* Interface
```java

public interface PostagemAbstractFactory {
    Postagem criarPostagem(String descricao, Universitario usuario);
}

```
* Fábrica Abstrata
```java

public class PostagemAbstractFactoryImpl implements PostagemAbstractFactory {
    @Override
    public Postagem criarPostagem(String descricao, Universitario usuario) {
        return new Postagem(descricao, usuario);
    }
}

```
* Uso no main
```java
public class Main {
    public static void main(String[] args) {
        UsuarioAbstractFactory universitarioFactory = new UniversitarioAbstractFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");
        Universitario interessado = (Universitario) universitarioFactory.criarUsuario("3", "Carlos", "carlos@example.com", "senha789");

        PostagemAbstractFactory postagemFactory = new PostagemFactory();
        Postagem postagem = postagemFactory.criarPostagem("Procuro colega de quarto na região central.", universitario);
        postagem.publicarPostagem();
        postagem.responderPostagem(interessado);
    }
}

```

## Configurar a Localização de Busca (CDU004)

### Diagrama
![Diagrama CDU004ABS drawio](https://github.com/user-attachments/assets/3ac4281d-16ea-48ce-a243-e4e218ac40f5)


### classes e interfaces
* Interface

```java
public interface PreferenciaDeBuscaAbstractFactory {
    PreferenciaDeBusca criarPreferenciaDeBusca(Usuario usuario);
}
```
* Fábrica Abstrata

```java
public class PreferenciaDeBuscaAbstractFactoryImpl implements PreferenciaDeBuscaAbstractFactory {
    @Override
    public PreferenciaDeBusca criarPreferenciaDeBusca(Usuario usuario) {
        return new PreferenciaDeBusca(usuario);
    }
}
```
* Uso no Main
```java
public class Main {
    public static void main(String[] args) {
        UsuarioAbstractFactory universitarioFactory = new UniversitarioAbstractFactory();
        Universitario universitario = (Universitario) universitarioFactory.criarUsuario("2", "Maria", "maria@example.com", "senha456");

        PreferenciaAbstractFactory preferenciaFactory = new PreferenciaDeBuscaFactory();
        PreferenciaDeBusca preferencias = preferenciaFactory.criarPreferencia(universitario);
        preferencias.adicionarLocalizacao("Centro");
        preferencias.salvarPreferencias();
    }
}

```
