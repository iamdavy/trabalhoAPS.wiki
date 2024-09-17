# Casos de Uso com Padrão Iterator
## visão geral diagrama

![image](https://github.com/user-attachments/assets/bc6acffd-b28c-4da5-87f5-a19409c4b0e8)

# Casos de uso usados : 
1. Cadastrar um Apartamento (CDU001)
2. Alugar um Apartamento (CDU002)
3. Encontrar um Colega de Quarto (CDU003)
4. Configurar a Localização de Busca (CDU004)


## Cadastrar um Apartamento (CDU001)
### Cenário Básico:
* O proprietário cadastra um apartamento e o sistema usa um iterador para listar os apartamentos cadastrados.
### Cenário Alternativo:
* Se não houver apartamentos cadastrados, o iterador retornará uma mensagem informando que não há itens a serem iterados.

## Diagrama
![CDU001IT drawio](https://github.com/user-attachments/assets/1c291ae3-2768-4237-8879-b956064ab639)

***
```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

class Apartamento {
    private String id;
    private String localizacao;
    private double preco;

    public Apartamento(String id, String localizacao, double preco) {
        this.id = id;
        this.localizacao = localizacao;
        this.preco = preco;
    }

    public String getLocalizacao() {
        return localizacao;
    }
}

class ApartamentoManager implements Iterable<Apartamento> {
    private List<Apartamento> apartamentos = new ArrayList<>();

    public void cadastrarApartamento(Apartamento apartamento) {
        apartamentos.add(apartamento);
        System.out.println("Apartamento cadastrado: " + apartamento.getLocalizacao());
    }

    @Override
    public Iterator<Apartamento> iterator() {
        return apartamentos.iterator();
    }
}

public class Main {
    public static void main(String[] args) {
        ApartamentoManager manager = new ApartamentoManager();
        Apartamento apt1 = new Apartamento("101", "Centro", 1200.00);
        Apartamento apt2 = new Apartamento("102", "Bairro X", 1500.00);

        manager.cadastrarApartamento(apt1);
        manager.cadastrarApartamento(apt2);

        Iterator<Apartamento> iterator = manager.iterator();
        while (iterator.hasNext()) {
            Apartamento apartamento = iterator.next();
            System.out.println("Iterando apartamento em: " + apartamento.getLocalizacao());
        }
    }
}

```
##  Alugar um Apartamento (CDU002)

### Cenário Básico:
* O universitário pode percorrer a lista de apartamentos disponíveis para aluguel.
### Cenário Alternativo:
* Se todos os apartamentos já estiverem alugados, o iterador retornará uma mensagem informando que não há apartamentos disponíveis.

## Diagrama
![CDU0002IT drawio](https://github.com/user-attachments/assets/96bc199f-1b53-4e9a-a987-124e7c6a855e)

***
```java
class Apartamento {
    private String id;
    private String localizacao;
    private boolean disponivel;

    public Apartamento(String id, String localizacao) {
        this.id = id;
        this.localizacao = localizacao;
        this.disponivel = true;
    }

    public String getLocalizacao() {
        return localizacao;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void alugar() {
        disponivel = false;
    }
}

class AluguelManager implements Iterable<Apartamento> {
    private List<Apartamento> apartamentos = new ArrayList<>();

    public void adicionarApartamento(Apartamento apartamento) {
        apartamentos.add(apartamento);
    }

    public Iterator<Apartamento> iterator() {
        return apartamentos.iterator();
    }
}

public class Main {
    public static void main(String[] args) {
        AluguelManager aluguelManager = new AluguelManager();
        Apartamento apt1 = new Apartamento("101", "Centro");
        Apartamento apt2 = new Apartamento("102", "Bairro X");

        aluguelManager.adicionarApartamento(apt1);
        aluguelManager.adicionarApartamento(apt2);

        Iterator<Apartamento> iterator = aluguelManager.iterator();
        while (iterator.hasNext()) {
            Apartamento apartamento = iterator.next();
            if (apartamento.isDisponivel()) {
                System.out.println("Apartamento disponível: " + apartamento.getLocalizacao());
                apartamento.alugar();
            }
        }
    }
}

```
##  Encontrar um Colega de Quarto (CDU003)

### Cenário Básico:
* Um iterador percorre as postagens de busca de colegas de quarto disponíveis.
### Cenário Alternativo:
* Se não houver postagens disponíveis, o iterador retorna uma mensagem informando que não há postagens para iterar.

## Diagrama
![CDU0003IT drawio](https://github.com/user-attachments/assets/94bfa70d-947e-427b-8651-40fb46d5ac81)

***
```java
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

    public void marcarIndisponivel() {
        disponivel = false;
    }
}

class PostagemManager implements Iterable<Postagem> {
    private List<Postagem> postagens = new ArrayList<>();

    public void adicionarPostagem(Postagem postagem) {
        postagens.add(postagem);
    }

    public Iterator<Postagem> iterator() {
        return postagens.iterator();
    }
}

public class Main {
    public static void main(String[] args) {
        PostagemManager postagemManager = new PostagemManager();
        Postagem post1 = new Postagem("Procuro colega de quarto na Rua A");
        Postagem post2 = new Postagem("Procuro colega de quarto na Rua B");

        postagemManager.adicionarPostagem(post1);
        postagemManager.adicionarPostagem(post2);

        Iterator<Postagem> iterator = postagemManager.iterator();
        while (iterator.hasNext()) {
            Postagem postagem = iterator.next();
            if (postagem.isDisponivel()) {
                System.out.println("Postagem disponível: " + postagem.getDescricao());
            }
        }
    }
}

```
## Configurar a Localização de Busca (CDU004)
### Cenário Básico:
* O iterador percorre as localizações de busca configuradas pelo usuário.
### Cenário Alternativo:
* Se não houver localizações configuradas, o iterador retorna uma mensagem de que não há localizações disponíveis.

## Diagrama
![CDU0004IT drawio](https://github.com/user-attachments/assets/0ddcaf43-c1d0-46e2-95bf-45f4b87865f3)

***
```java
class PreferenciasBuscaManager implements Iterable<String> {
    private List<String> localizacoes = new ArrayList<>();

    public void adicionarLocalizacao(String localizacao) {
        localizacoes.add(localizacao);
    }

    @Override
    public Iterator<String> iterator() {
        return localizacoes.iterator();
    }
}

public class Main {
    public static void main(String[] args) {
        PreferenciasBuscaManager preferencias = new PreferenciasBuscaManager();
        preferencias.adicionarLocalizacao("Centro");
        preferencias.adicionarLocalizacao("Bairro X");

        Iterator<String> iterator = preferencias.iterator();
        while (iterator.hasNext()) {
            System.out.println("Localização: " + iterator.next());
        }
    }
}

```