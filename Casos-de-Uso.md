# Casos de uso informais
### 
 * Título:
>  Cadastrar um apartamento
*  Atores:
> Corretor de imóveis / Proprietário 
*  Cenário principal:
> O corretor/proprietário acessa o sistema, por meio do site ou aplicativo usando um dispositivo móvel ou computador. Ele seleciona a opção de cadastrar um imóvel. Ele insere os detalhes do imóvel  como endereço, número de quartos, preço do aluguel etc. Ele submete as informações para concluir o cadastro.
*  Resultado esperado:
> o imóvel é cadastrado com sucesso e vai para avaliação depois para listagem.  
### 
*  Título:
> Alugar um apartamento
*  Atores:
> Estudante Universitário.
*  Cenário principal:
> O universitário acessa o sistema, por meio do site ou aplicativo usando um dispositivo móvel ou computador. Ele pesquisa apartamentos disponíveis para aluguel.Ele seleciona um apartamento de seu interesse. Ele manifesta interesse  para o corretor de imóveis ou proprietário para iniciar o processo de locação. 
*  Resultado esperado:
> O estudante fecha o contrato de locação do apartamento desejado.
### 
*  Título:
>Encontrar um Colega de Quarto
*  Atores: 
> Universitário 
*  Cenário principal:
> O estudante acessa o sistema. Ele seleciona a opção de encontrar um colega de quarto. Ele define seus critérios de busca, como gênero, idade, etc. Ele visualiza os perfis de outros estudantes que correspondem aos seus critérios. Ele inicia uma conversa com um potencial colega de quarto.
*  Resultado esperado:
> O estudante encontra um colega de quarto adequado para compartilhar o apartamento.

*  Título:
>  Configurar Localização.
*  Atores:
> Estudante Universitário.
*  Cenário principal:
> O estudante acessa o sistema. Ele acessa as configurações de localização. Ele insere sua localização preferida, como cidade ou bairro. Ele salva as configurações. O estudante acessa o sistema. Ele acessa as configurações de localização. Ele insere sua localização preferida, como cidade ou bairro. Ele salva as configurações. O estudante acessa o sistema. Ele acessa as configurações de localização. Ele insere sua localização preferida, como cidade ou bairro. Ele salva as configurações.

*  Resultado esperado:
> A localização preferida do estudante é configurada no sistema.

# Casos de uso resumidos
## Cadastrar um apartamento - CDU001
1. O usuário proprietário de imóveis deve clicar no botão "Cadastrar apartamento".
2. O sistema solicita informações necessárias para o cadastro.
3. O sistema verifica se as informações fornecidas são válidas.
4. O apartamento é cadastrado no sistema.

## Alugar um apartamento - CDU002
1. O usuário universitário entra na sessão de procura de apartamentos.
2. O usuário escolhe um apartamento e clica no anúncio.
3. O usuário clica no botão "Tenho interesse".
4. O sistema direciona para o chat, onde o universitário e o proprietário do imóvel podem entrar em acordo.
5. O usuário consegue alugar o apartamento.

## Encontrar um colega de quarto - CDU003
1. O usuário faz uma publicação para informar que está buscando um colega de quarto.
2. Outro usuário universitário que tiver interesse entra na publicação.
3. O usuário clica no botão "Tenho interesse" e o sistema direciona para o chat onde eles podem se acertar.
4. O usuário consegue um colega de quarto.

## Configurar localização - CDU004
1. Ao fazer o cadastro no sistema, o usuário indica qual a sua universidade.
2. O sistema solicita um documento de comprovação de matrícula.
3. O sistema verifica se o documento é válido.
4. O sistema finaliza o cadastro e indica apartamentos próximos à faculdade do aluno.

# Casos de uso completos
## Cadastrar um apartamento - CDU001
* **Ator principal:** Usuário.
* **Interessados e interesses:** Usuário proprietário de apartamentos que deseja cadastrar o imóvel no aplicativo.
* **Pré-condições:** Estar cadastrado como proprietário de imóveis no aplicativo.
* **Garantia de sucesso:** O sistema conseguir cadastrar o apartamento corretamente.
* **Fluxo básico:**
  1. O usuário repassa as informações necessárias para o sistema poder cadastrar o apartamento.
  2. O sistema verifica se as informações são válidas.
  3. O apartamento é cadastrado e já pode ser visualizado pelos estudantes que buscam imóveis.
* **Fluxo alternativo:**
  1. O usuário repassa as informações necessárias para o sistema poder cadastrar o apartamento.
  2. O sistema verifica se as informações são válidas.
  3. As informações não são válidas, então o sistema envia uma mensagem para o usuário informando do erro e solicitando a correção das informações para 
  realizar um novo cadastro.

## Alugar um apartamento - CDU002
* **Ator principal:** Usuário.
* **Interessados e interesses:** Usuário que deseja alugar um apartamento.
* **Pré-condições:** Estar cadastrado como universitário no aplicativo.
* **Garantia de sucesso:** O usuário universitário consegue alugar um apartamento.
* **Fluxo básico:**
  1. O usuário escolhe um apartamento disponível e clica no botão "Tenho interesse".
  2. O sistema direciona o usuário para o chat com o proprietário do imóvel.
  3. Os usuários entram em acordo e o universitário consegue alugar o apartamento.
  4. O apartamento fica indisponível no sistema, pois foi alugado. 
* **Fluxo alternativo:**
  1. O usuário escolhe um apartamento disponível e clica no botão "Tenho interesse".
  2. O sistema direciona o usuário para o chat com o proprietário do imóvel.
  3. Os usuários não entram em um acordo e o universitário não consegue alugar o apartamento.
  4. O universitário procura um novo apartamento para alugar.

## Encontrar um colega de quarto - CDU003
* **Ator principal:** Usuário.
* **Interessados e interesses:** Usuário que deseja encontrar um colega de quarto.
* **Pré-condições:** Estar cadastrado como universitário no aplicativo.
* **Garantia de sucesso:** O usuário universitário consegue um colega de quarto.
* **Fluxo básico:**
  1. O usuário universitário publica que está buscando um colega de quarto.
  2. Outro usuário universitário vê a postagem e clica no botão "Tenho interesse".
  3. O sistema direciona para o chat, onde os dois universitários entram em acordo.
  4. A publicação se torna indisponível, pois o universitário encontrou um colega de quarto. 
* **Fluxo alternativo:**
  1. O usuário universitário publica que está buscando um colega de quarto.
  2. Outro usuário universitário vê a postagem e clica no botão "Tenho interesse".
  3. O sistema direciona para o chat, onde os dois universitários entram em acordo.
  4. Os usuários não entram em acordo, a publicação continua disponível.

## Configurar localização - CDU004
* **Ator principal:** Usuário.
* **Interessados e interesses:** Usuário que deseja encontrar um apartamento.
* **Pré-condições:** Estar cadastrado como universitário no aplicativo.
* **Garantia de sucesso:** O usuário universitário consegue configurar sua localização.
* **Fluxo básico:**
  1. O usuário universitário, ao fazer o cadastro no sistema, informa a sua universidade.
  2. O usuário envia um documento de comprovação de matrícula.
  3. O sistema valida os dados fornecidos.
  4. O sistema indica apartamentos próximos à universidade do aluno.
* **Fluxo alternativo:**
  1. O usuário universitário, ao fazer o cadastro no sistema, informa a sua universidade.
  2. O usuário envia um documento de comprovação de matrícula.
  3. O sistema indica que o documento é inválido.
  4. O sistema não finaliza a configuração de localização.