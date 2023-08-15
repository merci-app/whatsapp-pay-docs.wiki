# whatsapp-pay-docs

## Resumo
Este projeto contém documentação de apoio para a ativação de token no WhatsAppPay (WPP) em aplicativos Android e iOS, utilizando o método *app2app* (a2a).
O público alvo são desenvolvedores do aplicativo do emissor (mobile e BFF).

Embora o projeto possa conter exemplos de código, nenhum applicativo executável é gerado.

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

---

## Estrutura

---

## Glossário e nomenclara

#### App2App (a2a)
É um método de ativação de token, no qual o aplicativo da wallet digital (ex.: WPP, Google Pay, etc) direciona o usuário para o aplicativo do banco, que é responsável por executar a ativação.
Outros métodos de autorização incluem OTP (SMS, Email) e Call center.

#### Aplicativo do emissor
É o aplicativo de propriedade do emissor que se comunica com o WPP. Em geral, é um aplicativo de banco ou de conta digital.

#### BFF
Backend for frontend

#### Emissor
É o responsável pela emissão dos instrumentos de pagamento/cartões e por oferecer crédito ao portador. É a entidade que se relaciona diretamente com o portador vinculado ao contrato de prestação de serviço.

#### PAN (Primary Account Number)
Cartões são identificados por um número conhecido por PAN, que é o número de pagamento de cartão ou simplesmente número de cartão.

#### PAN reference ID
Identificador exclusivo do PAN do token da carteira digital na rede do cartão. Um PAN pode ter vários PAN reference IDs vinculados.

#### PNO
Payment network operator (Visa, Mastercard)

#### Token reference ID
Identificador único do token da carteira digital dentro da rede do cartão.

#### WPP
WhatsApp Pay
