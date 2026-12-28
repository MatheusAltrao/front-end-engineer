# Google Play e App Store

## Em uma frase

O EAS gera e envia o app; o que mais demora são as exigências das lojas.

## Do projeto à loja

```bash
npx create-expo-app@latest meu-app
npx expo start
npm i -g eas-cli
eas login
eas build:configure
eas build --platform android --profile production   # .aab
eas submit --platform android
```

| Arquivo | Uso |
|---|---|
| `.aab` | Publicar no Google Play |
| `.apk` | Instalar direto para testar |
| `.ipa` | App Store e TestFlight |

O identificador (`com.empresa.app`) **não pode mudar** depois da publicação. Guarde bem as credenciais de assinatura; o EAS pode gerenciá-las.

## Google Play

- Taxa única de US$ 25.
- Trilhas: teste interno → fechado → aberto → produção.
- Política de privacidade, segurança dos dados, classificação e imagens.
- Apps novos e atualizações devem ter como alvo o **Android 16 (API 36)** desde 31/08/2026.

> **Planeje:** a [regra atual](https://support.google.com/googleplay/android-developer/answer/14151465) para contas **pessoais** criadas após 13/11/2023 é teste **fechado** com pelo menos **12 pessoas por 14 dias seguidos**. Teste interno não conta.

## App Store

- US$ 99 por ano.
- Teste pelo TestFlight e revisão humana.
- Com EAS não é preciso ter Mac para compilar.
- Motivos comuns de recusa: falta de conta de teste, app incompleto e ausência de opção para **excluir a conta**.

## Atualização sem passar pela loja (OTA)

```bash
eas update --channel production --message "Corrige botão do carrinho"
```

> **Mudou:** O comando `expo publish` foi encerrado. O atual é `eas update`, com `expo-updates` instalado.

- Só troca JavaScript e imagens. Biblioteca nativa ou permissão nova exige build.
- `runtimeVersion` impede enviar código incompatível com o app instalado.
- As lojas não aceitam mudar a finalidade do app por esse caminho.
- Teste antes em outro canal. A atualização costuma valer na **próxima** abertura.

## Para revisar

1. Quando o OTA não serve?
2. O que é preciso para publicar com conta pessoal nova?
3. Qual a diferença entre `.aab` e `.apk`?

## Para aprofundar

- [Enviar para as lojas com EAS](https://docs.expo.dev/deploy/submit-to-app-stores/)
- [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

---

← [Do registro à nuvem](../17-ci-cd/10-deploy-na-nuvem.md) · [Índice](../README.md) · [Versões e configurações](02-versoes-e-configuracoes.md) →
