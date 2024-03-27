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