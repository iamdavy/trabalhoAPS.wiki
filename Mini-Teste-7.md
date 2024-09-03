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

` public abstract class Imovel {`
    `protected String id;`
    `protected String localizacao;`
    `protected double preco;`
    `protected int numeroDeQuartos;`

 `public Imovel(String id, String localizacao, double preco, int numeroDeQuartos) {`
        `this.id = id;`
        `this.localizacao = localizacao;`
        `this.preco = preco;`
        `this.numeroDeQuartos = numeroDeQuartos;`
    `}`

    `public abstract void exibirDetalhes();`
`}`

***
