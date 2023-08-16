## App indisponível para verificação de cartão (Android)

### Problema
A opção de validar o cartão via app2app fica desabilitada em dispositivos com Android >= 11, mesmo que o aplicativo do emissor esteja instalado:

![App unavailable](https://github.com/merci-app/whatsapp-pay-docs/blob/main/android-app-unavailable.jpeg)

### Contexto
Tudo indica que o WhatsApp utiliza [esta função](https://developer.android.com/reference/android/content/pm/PackageManager#getInstalledApplications(int)) para detectar se o aplicativo do emissor está instalado ou não.

A partir do Android 11, porém, a política de consulta de apps instalados no dispositivo ficou mais restrita, conforme explicado [aqui](https://developer.android.com/training/package-visibility). Dessa forma, sem configurações adicionais, o app do emissor não está visível como estando instalado para o WhatsApp.

### Solução recomendada - indisponível
Para solucionar o problema acima, a abordagem mais comum é o app consumidor (WhatsApp), explicitar quais aplicativos ele deseja ter acesso a consultar se estão instalados ou não, conforme explicado [aqui](https://developer.android.com/training/package-visibility/declaring#package-name).

No entanto, tendo em vista a grande quantidade de aplicativos que implementam a funcionalidade de ativação de cartão WhatsAppPay@app2app, é pouco provável que a abordagem acima seja utilizada pelo WhatsApp.

É mais provável que o WhatsApp demande que os aplicativos de emissores implementem uma *action* ou *authority* específica, conforme explicado [aqui](https://developer.android.com/training/package-visibility/declaring#intent-filter-signature) e [aqui](https://developer.android.com/training/package-visibility/declaring#provider-authority).

Até Agosto de 2023, porém, a documentação disponível (Visa Token Service Banking App Based Authentication Integration Guide) não aborda esse tema. 

Dessa forma, não é possível implementar esta solução. Existe, porém, a possibilidade de implementar um *workaround*, conforme explicado a seguir.

### *Workaround*
Ao configurar o app do emissor como um *handler* de alguma intenção utilizada pelo WhatsApp, como, por exemplo, envio de texto, o mesmo fica visível para o WhatsApp. Mais detalhes [aqui](https://developer.android.com/training/package-visibility/declaring#intent-filter-signature).

O exemplo abaixo mostra como implementar a solução:

```
/**
 * This activity is exported and therefore must be public.
 * It handles text sharing intents to make this app visible to WhatsApp Pay.
 */
class TextSharingActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // TODO: show a UI explaining the purpose of this activity or simply finish it
    }

}

// At manifest
<activity
    android:exported="true"
    android:name=".TextSharingActivity">
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
</activity>

```

Esse *workaround* tem o efeito colateral de fazer com que o app do emissor seja exibido como um app que trata o envio de textos.

Observação: caso o app do emissor já tenha uma activity com as configurações acima para o recebimento de textos, o *workaround* acima não é necessário.