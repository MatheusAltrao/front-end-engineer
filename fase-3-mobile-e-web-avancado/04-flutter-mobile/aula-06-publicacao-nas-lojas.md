# Aula 6 - Deploy nas Lojas e Manutenção

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622420&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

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

> **Correção de segurança:** o texto coloca as senhas da chave direto no `build.gradle`. Guarde em `android/key.properties`, fora do Git junto do `.jks`, e leia de lá. Ative o Play App Signing e faça cópia da chave de envio.

> **Correção:** o texto deixa `minifyEnabled false`. O Flutter já reduz o código por padrão; só desligue se tiver um problema confirmado.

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

## Nos vídeos: envio à Play Store

1. `flutter build appbundle --release`; o arquivo fica em `build/app/outputs/bundle/release/`.
2. O Google recusou `com.example...`: esse identificador é reservado. Troque **no começo** do projeto.
3. Ao trocar, mude no Gradle (`applicationId` e `namespace`) e no `MainActivity.kt`. No Firebase, cadastre um **novo** app Android e baixe outro `google-services.json`. Editar o arquivo à mão não funciona.
4. Preencha nome da versão, novidades, países, política de privacidade e público.
5. Declare se usa o **ID de publicidade**. Confira os SDKs: um deles pode usá-lo por você.
6. A conta exige documento e comprovante recentes. O professor foi recusado por enviar antigos.
7. *Send changes for review*. A primeira análise costuma demorar mais.

> **Atualização:** o app do vídeo tem como alvo a API 34. Hoje o Google exige a **API 36** para apps novos e atualizações. Conta pessoal nova também precisa do teste fechado; veja [Deploy nas lojas](../../fase-5-qualidade-e-deploy/04-deploy/aula-01-deploy-nas-lojas.md).

## Desafio do módulo (não vale nota)

Na galeria, cada usuário vê apenas as **próprias** fotos: pasta por usuário no Storage, regras de acesso e lista atualizada após o envio. As regras da [aula 4](aula-04-camera-armazenamento-e-sensores.md) já ajudam.

## Para revisar

1. O que muda entre `1.2.0+15` e `1.2.0+16`?
2. Por que publicar aos poucos?
3. O que nunca vai para o Git?
