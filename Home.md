## Índice
[[Glossário e nomenclatura]]

[Ativação de token via App2App](https://github.com/merci-app/whatsapp-pay-docs/wiki/Ativa%C3%A7%C3%A3o-de-token-via-App2App)

[[APIs]]

[[Mobile]]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Android](https://github.com/merci-app/whatsapp-pay-docs/wiki/Android)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[iOS](https://github.com/merci-app/whatsapp-pay-docs/wiki/iOS)

[[Troubleshooting]]

---

## Resumo
Este projeto contém documentação de apoio para a ativação de token no WhatsAppPay (WPP) em aplicativos Android e iOS, utilizando o método *app2app* (a2a).

O público alvo são desenvolvedores do aplicativo do emissor, tanto mobile quanto do *backend for frontend* (BFF).

Embora o projeto possa conter exemplos de código, nenhum applicativo executável ou código compilável é gerado.

Este projeto não detalha a comunicação entre o app do emissor e o BFF.
Quando necessário, essa comunicação é ilustrada em pseudo-code.

---

## Pré-requisitos
Para integrar o WPP em seu projeto, é necessário:
- Um BFF para comunicação com o [Caradhras](https://lighthouse.dock.tech/docs/cards-and-digital-banking-api-reference/cd5e0c8aa2bc1-overview) e com a [API de Tokenização](https://lighthouse.dock.tech/docs/pier-pro-api-reference/ijtq2e0c2h8rd-about-tokenization-api)
- Requisitar setup para a Dock

---

## Setup - informações relevantes
Algumas informações que fazem parte do setup executado pela Dock são utilizadas ao longo da implementação, conforme segue:

**Android:**
- Application ID, às vezes referenciado como *package name*

**iOS:**
- App Store ID
- Bundle ID
- Custom URL: URL que o WPP irá utilizar para abir o aplicativo do emissor, composta por `scheme://host/a2a|app_store_ID`

Nesta documentação, utilizaremos as seguintes informações de exemplo:
- Application ID (Android): com.bank.app
- App Store ID (iOS): 1234567890
- Bundle ID (iOS): com.bank.app
- Scheme (iOS): bank-app
- Host (iOS): token-activation
- Custom URL (iOS): `bank-app://token-activation/a2a|1234567890`
