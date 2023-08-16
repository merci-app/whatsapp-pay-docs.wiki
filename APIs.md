Seguem abaixo as APIs de tokenização necessárias para a integração entre WPP e o app do emissor e que devem ser acessíveis via [BFF](https://github.com/merci-app/whatsapp-pay-docs/wiki/Gloss%C3%A1rio-e-nomenclatura#bff).

#### [Get cards](https://lighthouse.dock.tech/docs/cards-and-digital-banking-api-reference/6dda177136f02-get-cards)
Obtém os detalhes de um cartão.

---

#### [Card information](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/get-a-card)
Obtém o `panReferenceID` relacionado a um `cardID`.

---

#### [Token list](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/list-pan-tokens)
Obtém os tokens relacionados a um `panReferenceID`.<br>
O parâmetro `pan-reference-id` pode ser obtido pela API [Card information](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#card-information).

---

#### [Token details](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/get-a-pan-token)
Obtém os detalhes de um token.
- Param `pan-reference-id`: pode ser obtido pela API [Card information](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#card-information).<br>
- Param `token-reference-id`: pode ser obtido pela API [Token list](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#card-information).<br>

Ao combinar esta API com a API [Token List](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#token-list), é possível consultar o status de um cartão em cada Wallet (WPP, Apple Pay, etc).

---

#### [Token activation](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/update-a-pan-token-activate)
Ativa um token.

Algumas informações necessárias para executar a API são obtidas pelo [*mobile*](https://github.com/merci-app/whatsapp-pay-docs/wiki/Mobile#decodifica%C3%A7%C3%A3o-do-payload-de-ativa%C3%A7%C3%A3o-de-token):
- pan-reference-id
- token-reference-id
- deviceIndex
- deviceID

As informacões do payload `audit` são de responsabilidade do emissor.<br> 
Devem ser informados os dados da sessão de usuário e o nome da organização (emissor).

**Observação:**<br>
Ao ativar o token para WPP, é necessário também ativar o device.<br>
Para isso, é preciso adicionar `operationType=deviceBinding` como *query param*.<br>
Assim, a URL fica `pans/{pan-reference-id}/tokens/{token-reference-id}/activate?operationType=deviceBinding`.

**Importante:**<br>
Ao implementar esta API, o BFF deve se certificar de que o portador vinculado à sessão/bearer é o *owner* do token que está sendo ativado. Caso negativo, a operação deve ser abortada.<br>

Para isso, pode-se seguir os passos a seguir:
1. Obter o `idCard` a partir do `pan-reference-id`, utilizando a API [Card information](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#card-information) ou [Token List](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#card-information)
2. [Carregar os detalhes do cartão](https://github.com/merci-app/whatsapp-pay-docs/wiki/APIs#get-cards) e verificar se o `idPessoa` é igual ao vinculado à sessão ativa
3. Executar outras validações antifraude adequadas

---

#### APIs de *token lifecycle*
[Token suspend](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/update-a-pan-token-suspend)<br>
[Token unsuspend](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/update-a-pan-token-unsuspend)<br>
[Delete token](https://lighthouse.dock.tech/docs/pier-pro-api-reference/apis/tokenization-v3/operations/delete-a-pan-token)<br>

