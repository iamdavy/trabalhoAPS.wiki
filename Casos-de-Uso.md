# Casos de uso informais
## Agendamento de visitas - CDU009
O usuário cadastrado como universitário pesquisa imóveis, ele seleciona um específico de seu interesse e pode agendar uma visita para conhecer o local. O aplicativo exibe as datas e horários disponíveis para visitas, o usuário universitário escolhe uma data e horário conveniente. O aplicativo envia uma notificação para o usuário proprietário do imóvel, para que ele confirme que o usuário universitário pode fazer a visita. A visita só é confirmada quando o usuário proprietário do imóvel realiza a confirmação.

## Troca de mensagens - CDU010
O usuário (universitário ou proprietário de imóveis) acessa o aplicativo e seleciona a opção de mensagens. Ele escolhe o destinatário, que pode ser um proprietário de imóveis ou um usuário. No campo de texto o usuário escreve a mensagem que deseja e clica no botão de enviar. O destinatário recebe uma notificação da mensagem e pode responder ou não.

## Avaliar um imóvel - CDU011
O usuário universitário acessa a publicação do imóvel ou o perfil que deseja avaliar, ele seleciona a opção de deixar uma avaliação e consegue escrever sua crítica em um campo de texto, ele também pode adicionar uma nota de 0 a 5 estrelas. Ele envia a avaliação e ela pode ser visualizada pelo público geral.

## Denunciar usuário - CDU012
O usuário (universitário ou proprietário de imóveis) identifica uma situação que ache inadequada, acessa o perfil do usuário que deseja denunciar e clica no botão "Denunciar perfil". Ao clicar no botão, aparece uma tela com um campo de texto para que o usuário descreva a situação que ocorreu (por exemplo, mensagens ofensivas, anúncios fraudulentos, comportamento suspeito), o sistema registra a denuncia, que será enviada para os administradores do aplicativo para que as medidas necessárias sejam tomadas. O aplicativo informa ao usuário que denunciou que o denunciado recebeu a devida suspensão de acordo com a gravidade do problema.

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
1. O usuário (universitário ou proprietário de imóveis) clica no botão de fazer login.
2. O sistema solicita o e-mail e senha cadastrados no aplicativo.
3. O sistema verifica se as informações coincidem.
4. Caso as informações coincidam, o usuário faz login com sucesso.

## Excluir conta - CDU008
1. Nas configurações do perfil, o usuário (universitário ou proprietário de imóveis) clica em "deletar conta".
2. O sistema solicita o e-mail e senha do usuário, para confirmar se é realmente o proprietário da conta.
3. O sistema verifica se as informações são válidas.
4. Caso elas sejam válidas, o sistema envia uma mensagem para que o usuário confirme se quer realmente deletar a sua conta.
5. Se o usuário clicar na opção afirmativa, a conta é excluída do sistema.

# Casos de uso completos
## Cadastrar um apartamento - CDU001
* **Ator principal:** Usuário proprietário de imóveis.
* **Interessados e interesses:** Usuário proprietário de apartamentos que deseja cadastrar o imóvel no aplicativo.
* **Pré-condições:** Estar cadastrado como proprietário de imóveis no aplicativo.
* **Garantia de sucesso:** O sistema conseguir cadastrar o apartamento corretamente.
* **Fluxo básico:**
  1. O usuário proprietário de imóveis repassa as informações necessárias para o sistema poder cadastrar o apartamento.
  2. O sistema verifica se as informações são válidas.
  3. O apartamento é cadastrado e já pode ser visualizado pelos estudantes que buscam imóveis.
* **Fluxo alternativo:**
  1. O usuário proprietário de imóveis repassa as informações necessárias para o sistema poder cadastrar o apartamento.
  2. O sistema verifica se as informações são válidas.
  3. As informações não são válidas, então o sistema envia uma mensagem para o usuário informando do erro e solicitando a correção das informações para 
  realizar um novo cadastro.

## Alugar um apartamento - CDU002
* **Ator principal:** Usuário universitário.
* **Interessados e interesses:** Usuário que deseja alugar um apartamento.
* **Pré-condições:** Estar cadastrado como universitário no aplicativo.
* **Garantia de sucesso:** O usuário universitário consegue alugar um apartamento.
* **Fluxo básico:**
  1. O usuário universitário escolhe um apartamento disponível e clica no botão "Tenho interesse".
  2. O sistema direciona o usuário para o chat com o proprietário do imóvel.
  3. Os usuários entram em acordo e o universitário consegue alugar o apartamento.
  4. O apartamento fica indisponível no sistema, pois foi alugado. 
* **Fluxo alternativo:**
  1. O usuário universitário escolhe um apartamento disponível e clica no botão "Tenho interesse".
  2. O sistema direciona o usuário para o chat com o proprietário do imóvel.
  3. Os usuários não entram em um acordo e o universitário não consegue alugar o apartamento.
  4. O universitário procura um novo apartamento para alugar.

## Encontrar um colega de quarto - CDU003
* **Ator principal:** Usuário universitário.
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

## Configurar localização de busca - CDU004
* **Ator principal:** Usuário.
* **Interessados e interesses:** Usuário que deseja configurar a busca por imóveis.
* **Pré-condições:** Estar logado no sistema. 
* **Garantia de sucesso:** O usuário  consegue configurar sua localização.
* **Fluxo básico:**
  1. O Usuário acessa a funcionalidade de configuração de localização no sistema.
  2. O Sistema exibe opções para configurar a localização de acordo com a preferência do usuário.
  3. O Usuário insere as informações de localização conforme sua preferência.
  4. O Usuário solicita a confirmação da configuração da localização.
  5. O Sistema valida e salva as informações de localização fornecidas pelo usuário.
  6. O Usuário é redirecionado para a página principal ou de busca de moradias.
* **Fluxo alternativo:**
  1. O Sistema exibe uma mensagem de erro.
  2. O Sistema permite que o usuário corrija as informações de localização.
  3. Se as novas informações forem válidas, o Sistema confirma a configuração da localização e salva as informações.
  4. O Usuário é redirecionado para a página principal ou de busca de moradias