#Casos de Uso com Padrão Singleton

# Diagrama 
![image](https://github.com/user-attachments/assets/5ebf7290-4e7d-4156-bd42-d7c276929d37)

# Casos de uso usados : 
1. Cadastrar um Apartamento (CDU001)
2. Alugar um Apartamento (CDU002)
3. Encontrar um Colega de Quarto (CDU003)
4. Configurar a Localização de Busca (CDU004)


## Cadastrar um Apartamento (CDU001)
### Cenário Básico
* O proprietário cadastra um novo apartamento no sistema. O sistema usa o padrão Singleton para garantir que o ApartamentoManager tenha uma única instância gerenciando todos os apartamentos.
###Cenário Alternativo
* Se o apartamento já existir ou houver erro nos dados, o sistema retorna um erro.

### Diagrama

*** 

```java
public class ApartamentoManager {
    private static ApartamentoManager instancia;
    private List<Apartamento> apartamentos;

    private ApartamentoManager() {
        apartamentos = new ArrayList<>();
    }

    public static synchronized ApartamentoManager getInstancia() {
        if (instancia == null) {
            instancia = new ApartamentoManager();
        }
        return instancia;
    }

    public void cadastrarApartamento(Apartamento apartamento) {
        apartamentos.add(apartamento);
        System.out.println("Apartamento cadastrado: " + apartamento.getLocalizacao());
    }

    public void listarApartamentos() {
        for (Apartamento a : apartamentos) {
            System.out.println("Apartamento em: " + a.getLocalizacao());
        }
    }
}

class Apartamento {
    private String id;
    private String localizacao;
    private double preco;
    private int numeroDeQuartos;

    public Apartamento(String id, String localizacao, double preco, int numeroDeQuartos) {
        this.id = id;
        this.localizacao = localizacao;
        this.preco = preco;
        this.numeroDeQuartos = numeroDeQuartos;
    }

    public String getLocalizacao() {
        return localizacao;
    }
}

```

##  Alugar um Apartamento (CDU002)

### Cenário Básico
* O universitário aluga um apartamento com sucesso. O sistema usa o Singleton para garantir que o AluguelManager gerencie o aluguel de forma centralizada.
### Cenário Alternativo
* Se o apartamento já estiver alugado, o sistema retorna uma mensagem de erro.

### Diagrama
*** 

```java
public class AluguelManager {
    private static AluguelManager instancia;

    private AluguelManager() {}

    public static synchronized AluguelManager getInstancia() {
        if (instancia == null) {
            instancia = new AluguelManager();
        }
        return instancia;
    }

    public void alugarApartamento(Apartamento apartamento, Universitario universitario) {
        System.out.println("Aluguel realizado para " + universitario.getNome() + " no apartamento em " + apartamento.getLocalizacao());
    }
}

class Universitario {
    private String nome;

    public Universitario(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }
}

```
## Encontrar um Colega de Quarto (CDU003)
### Cenário Básico
* O universitário publica uma postagem procurando um colega de quarto. O sistema usa o Singleton para centralizar a gestão de todas as postagens.
# Cenário Alternativo
* Se nenhum colega de quarto for encontrado ou a negociação falhar, o sistema mantém a postagem ativa.

### Diagrama
*** 

```java
public class PostagemManager {
    private static PostagemManager instancia;
    private List<Postagem> postagens;

    private PostagemManager() {
        postagens = new ArrayList<>();
    }

    public static synchronized PostagemManager getInstancia() {
        if (instancia == null) {
            instancia = new PostagemManager();
        }
        return instancia;
    }

    public void adicionarPostagem(Postagem postagem) {
        postagens.add(postagem);
        System.out.println("Postagem adicionada: " + postagem.getDescricao());
    }

    public void listarPostagens() {
        for (Postagem p : postagens) {
            System.out.println("Postagem: " + p.getDescricao() + ", Disponível: " + p.isDisponivel());
        }
    }
}

class Postagem {
    private String descricao;
    private boolean disponivel;

    public Postagem(String descricao) {
        this.descricao = descricao;
        this.disponivel = true;
    }

    public String getDescricao() {
        return descricao;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void marcarComoIndisponivel() {
        this.disponivel = false;
    }
}

```
## Configurar a Localização de Busca (CDU004)

Para responder ao Mini Teste 9, que pede a criação de classes representando cenários básicos e alternativos dos casos de uso principais, utilizando padrão Singleton e um diagrama de classes, você pode seguir o exemplo que descrevi anteriormente e usar o draw.io para desenhar os diagramas UML.

Aqui está o conteúdo preenchido com os códigos e os diagramas renderizados para responder o mini teste:

Resposta do Mini Teste 9: Casos de Uso com Padrão Singleton
1. Cadastrar um Apartamento (CDU001)
Cenário Básico
O proprietário cadastra um novo apartamento no sistema. O sistema usa o padrão Singleton para garantir que o ApartamentoManager tenha uma única instância gerenciando todos os apartamentos.
Cenário Alternativo
Se o apartamento já existir ou houver erro nos dados, o sistema retorna um erro.
Código Java:

java
Copiar código
public class ApartamentoManager {
    private static ApartamentoManager instancia;
    private List<Apartamento> apartamentos;

    private ApartamentoManager() {
        apartamentos = new ArrayList<>();
    }

    public static synchronized ApartamentoManager getInstancia() {
        if (instancia == null) {
            instancia = new ApartamentoManager();
        }
        return instancia;
    }

    public void cadastrarApartamento(Apartamento apartamento) {
        apartamentos.add(apartamento);
        System.out.println("Apartamento cadastrado: " + apartamento.getLocalizacao());
    }

    public void listarApartamentos() {
        for (Apartamento a : apartamentos) {
            System.out.println("Apartamento em: " + a.getLocalizacao());
        }
    }
}

class Apartamento {
    private String id;
    private String localizacao;
    private double preco;
    private int numeroDeQuartos;

    public Apartamento(String id, String localizacao, double preco, int numeroDeQuartos) {
        this.id = id;
        this.localizacao = localizacao;
        this.preco = preco;
        this.numeroDeQuartos = numeroDeQuartos;
    }

    public String getLocalizacao() {
        return localizacao;
    }
}
2. Alugar um Apartamento (CDU002)
Cenário Básico
O universitário aluga um apartamento com sucesso. O sistema usa o Singleton para garantir que o AluguelManager gerencie o aluguel de forma centralizada.
Cenário Alternativo
Se o apartamento já estiver alugado, o sistema retorna uma mensagem de erro.
Código Java:

java
Copiar código
public class AluguelManager {
    private static AluguelManager instancia;

    private AluguelManager() {}

    public static synchronized AluguelManager getInstancia() {
        if (instancia == null) {
            instancia = new AluguelManager();
        }
        return instancia;
    }

    public void alugarApartamento(Apartamento apartamento, Universitario universitario) {
        System.out.println("Aluguel realizado para " + universitario.getNome() + " no apartamento em " + apartamento.getLocalizacao());
    }
}

class Universitario {
    private String nome;

    public Universitario(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }
}
3. Encontrar um Colega de Quarto (CDU003)
Cenário Básico
O universitário publica uma postagem procurando um colega de quarto. O sistema usa o Singleton para centralizar a gestão de todas as postagens.
Cenário Alternativo
Se nenhum colega de quarto for encontrado ou a negociação falhar, o sistema mantém a postagem ativa.
Código Java:

java
Copiar código
public class PostagemManager {
    private static PostagemManager instancia;
    private List<Postagem> postagens;

    private PostagemManager() {
        postagens = new ArrayList<>();
    }

    public static synchronized PostagemManager getInstancia() {
        if (instancia == null) {
            instancia = new PostagemManager();
        }
        return instancia;
    }

    public void adicionarPostagem(Postagem postagem) {
        postagens.add(postagem);
        System.out.println("Postagem adicionada: " + postagem.getDescricao());
    }

    public void listarPostagens() {
        for (Postagem p : postagens) {
            System.out.println("Postagem: " + p.getDescricao() + ", Disponível: " + p.isDisponivel());
        }
    }
}

class Postagem {
    private String descricao;
    private boolean disponivel;

    public Postagem(String descricao) {
        this.descricao = descricao;
        this.disponivel = true;
    }

    public String getDescricao() {
        return descricao;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void marcarComoIndisponivel() {
        this.disponivel = false;
    }
}
4. Configurar Localização para Busca (CDU004)

### Cenário Básico
* O usuário configura a localização preferida para busca de imóveis. O sistema usa o Singleton para garantir que uma única instância de PreferenciasBuscaManager gerencie todas as preferências.
### Cenário Alternativo
* Se a localização for inválida, o sistema retorna uma mensagem de erro.

### Diagrama
*** 

```java

public class PreferenciasBuscaManager {
    private static PreferenciasBuscaManager instancia;
    private List<String> localizacoes;

    private PreferenciasBuscaManager() {
        localizacoes = new ArrayList<>();
    }

    public static synchronized PreferenciasBuscaManager getInstancia() {
        if (instancia == null) {
            instancia = new PreferenciasBuscaManager();
        }
        return instancia;
    }

    public void adicionarLocalizacao(String localizacao) {
        localizacoes.add(localizacao);
        System.out.println("Localização adicionada: " + localizacao);
    }

    public void listarLocalizacoes() {
        for (String loc : localizacoes) {
            System.out.println("Localização: " + loc);
        }
    }
}

```