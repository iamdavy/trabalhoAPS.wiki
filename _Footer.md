# Diagrama de pacotes
![pacotes drawio](https://github.com/user-attachments/assets/16489822-c127-4465-a16f-22d70423365f)
# Pacotes:

* apartamentos: Contém a classe Apartamento e ApartamentoManager, que gerencia os apartamentos.
* aluguel: Contém a classe AluguelManager, que gerencia o aluguel dos apartamentos e interage com Universitario e Proprietario.
* postagens: Contém as classes Postagem e PostagemManager, que lidam com as postagens para encontrar colegas de quarto.
* busca: Contém a classe PreferenciasBuscaManager, que gerencia as preferências de busca de imóveis.
* usuarios: Contém as classes Usuario, Universitario, e Proprietario.
# Dependências:

* O pacote aluguel depende do pacote apartamentos porque o aluguel requer informações dos apartamentos.
* O pacote postagens interage com o pacote usuarios porque as postagens estão associadas aos usuários.
* O pacote busca consulta o pacote apartamentos para obter as localizações e preferências de busca.
* Usuarios interage com vários pacotes, pois Universitarios e Proprietarios realizam ações relacionadas a aluguel, apartamentos e postagens.