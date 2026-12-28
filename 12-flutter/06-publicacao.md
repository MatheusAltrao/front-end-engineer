# Publicar e manter

## Em uma frase

Assine, teste com um grupo pequeno, publique aos poucos e acompanhe as falhas.

## Versão

`version: 1.2.0+15` no `pubspec.yaml`: `1.2.0` aparece ao usuário; `15` é o número interno e **precisa aumentar** a cada envio.

## Android

```bash
flutter build appbundle --release --obfuscate --split-debug-info=build/simbolos
```

| Item | Observação |
|---|---|
| Formato | **AAB** é exigido para apps novos; APK só para teste direto |
| Conta | Taxa única de US$ 25 |
| Teste | Conta pessoal nova precisa de teste fechado antes da produção; veja a regra atual |
| Material | Ícone, capturas, imagem de capa, descrição, política de privacidade, classificação |

> **Segurança:** não escreva as senhas da chave no `build.gradle`. Guarde em `android/key.properties`, fora do Git junto do `.jks`, e leia de lá. Ative o Play App Signing e faça cópia da chave de envio.

> **Vale saber:** O Flutter já reduz o código por padrão; só use `minifyEnabled false` se tiver um problema confirmado.

## iOS

- Conta de US$ 99 por ano e um Mac (ou serviço de CI com macOS).
- `flutter build ipa`, envio pelo Xcode ou Transporter.
- Teste pelo **TestFlight**, depois revisão da Apple.
- Se o app cria conta, precisa permitir **excluir a conta** dentro dele.

## Depois de publicar

- Lançamento **gradual**: 5%, 20%, 100%.
- **Crashlytics** para falhas. Guarde os símbolos do build, ou o relatório fica ilegível.
- Não dá para desfazer uma versão instalada: a correção é um novo envio. Por isso, use chaves de configuração remota para desligar recurso com problema.
- Atualize a versão alvo do Android todo ano: a Play exige.

## Envio à Play Store

1. `flutter build appbundle --release`; o arquivo fica em `build/app/outputs/bundle/release/`.
2. O Google recusou `com.example...`: esse identificador é reservado. Troque **no começo** do projeto.
3. Ao trocar, mude no Gradle (`applicationId` e `namespace`) e no `MainActivity.kt`. No Firebase, cadastre um **novo** app Android e baixe outro `google-services.json`. Editar o arquivo à mão não funciona.
4. Preencha nome da versão, novidades, países, política de privacidade e público.
5. Declare se usa o **ID de publicidade**. Confira os SDKs: um deles pode usá-lo por você.
6. A conta exige documento e comprovante recentes. Antigos são recusados.
7. *Send changes for review*. A primeira análise costuma demorar mais.

> **Atualização:** O Google exige a **API 36** para apps novos e atualizações. Conta pessoal nova também precisa do teste fechado; veja [Deploy nas lojas](../18-publicacao-mobile/01-lojas.md).

## Projeto prático

Evolua a galeria: álbuns compartilhados entre duas contas, em que o dono convida e o convidado só vê. Escreva as regras de acesso primeiro e teste com dois usuários. As regras de [Câmera e armazenamento](04-camera-armazenamento-sensores.md) já ajudam.

## Para revisar

1. O que muda entre `1.2.0+15` e `1.2.0+16`?
2. Por que publicar aos poucos?
3. O que nunca vai para o Git?

## Para aprofundar

- [Publicar no Android](https://docs.flutter.dev/deployment/android)
- [Publicar no iOS](https://docs.flutter.dev/deployment/ios)
- [Ofuscar código](https://docs.flutter.dev/deployment/obfuscate)

---

← [Autenticação e formulários](05-autenticacao.md) · [Índice](../README.md) · [Flutter na web](07-web-fundamentos.md) →
