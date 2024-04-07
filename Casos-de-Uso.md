# Casos de uso informais
## Agendamento de visitas - CDU009
O usuário cadastrado como universitário pesquisa imóveis, ele seleciona um específico de seu interesse e pode agendar uma visita para conhecer o local. O aplicativo exibe as datas e horários disponíveis para visitas, o usuário escolhe uma data e horário conveniente. O aplicativo envia uma notificação para o proprietário do imóvel, para que ele confirme que o universitário pode fazer a visita. A visita só é confirmada quando o proprietário do imóvel realiza a confirmação.

## Troca de mensagens - CDU010
O usuário acessa o aplicativo e seleciona a opção de mensagens. Ele escolhe o destinatário, que pode ser um proprietário de imóveis ou um usuário. No campo de texto o usuário escreve a mensagem que deseja e clica no botão de enviar. O destinatário recebe uma notificação da mensagem e pode responder ou não.

## Avaliar um imóvel - CDU011
O usuário acessa a publicação do imóvel ou o perfil que deseja avaliar, ele seleciona a opção de deixar uma avaliação e consegue escrever sua crítica em um campo de texto, ele também pode adicionar uma nota de 0 a 5 estrelas. Ele envia a avaliação e ela pode ser visualizada pelo público geral.

## Denunciar usuário - CDU012
O usuário identifica uma situação que ache inadequada, acessa o perfil do usuário que deseja denunciar e clica no botão "Denunciar perfil". Ao clicar no botão, aparece uma tela com um campo de texto para que o usuário descreva a situação que ocorreu (por exemplo, mensagens ofensivas, anúncios fraudulentos, comportamento suspeito), o sistema registra a denuncia, que será enviada para os administradores do aplicativo para que as medidas necessárias sejam tomadas. O aplicativo informa ao usuário que denunciou que o denunciado recebeu a devida suspensão de acordo com a gravidade do problema.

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
## Fazer cadastro como universitário no aplicativo - CDU005
1. O usuário escolhe a opção de se cadastrar como universitário.
2. O usuário envia suas informações e informa a sua universidade.
3. O sistema solicita um documento de comprovação de matrícula ao usuário.
4. O documento vai para análise, para verificar se ele é válido.
5. Caso seja válido, o usuário é cadastrado com sucesso.

## Fazer cadastro como proprietário de imóveis no aplicativo - CDU006
1. O usuário escolhe a opção de se cadastrar como proprietário de imóveis.
2. O usuário envia suas informações.
3. O sistema verifica se as informações são válidas.
4. Caso sejam válidas, o cadastro é realizado com sucesso.

## Fazer login no aplicativo - CDU007
1. O usuário clica no botão de fazer login.
2. O sistema solicita o e-mail e senha cadastrados no aplicativo.
3. O sistema verifica se as informações coincidem.
4. Caso as informações coincidam, o usuário faz login com sucesso.

## Excluir conta - CDU008
1. Nas configurações do perfil, o usuário clica em "deletar conta".
2. O sistema solicita o e-mail e senha do usuário, para confirmar se é realmente o proprietário da conta.
3. O sistema verifica se as informações são válidas.
4. Caso elas sejam válidas, o sistema envia uma mensagem para que o usuário confirme se quer realmente deletar a sua conta.
5. Se o usuário clicar na opção afirmativa, a conta é excluída do sistema.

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