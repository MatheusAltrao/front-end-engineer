# Aula 5 - Segurança, Biometria e Firebase

> Fase 3 · React Native · Prof. Vinicios Neves · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622391&c=16751) · [Código](https://github.com/FIAP/react-native-firebase)

## Em uma frase

Tudo o que está no app pode ser lido; a proteção de verdade fica no servidor e nas regras do banco.

## Autenticação

- **OAuth / OpenID Connect:** entrar com Google e outros, sem guardar senha.
- **JWT:** token assinado enviado nas requisições.
- **MFA:** soma algo que você tem ou é à senha. Autenticador ou *passkey* é melhor que SMS.
- **Biometria:** desbloqueia algo **no aparelho**.

> **Atenção:** a biometria local devolve só "sim" ou "não" ao app. Ela não prova nada ao servidor. Use-a para liberar um token do armazenamento seguro.

```ts
import * as LocalAuthentication from 'expo-local-authentication'
import * as SecureStore from 'expo-secure-store'

export async function lerTokenComBiometria() {
  const disponivel =
    (await LocalAuthentication.hasHardwareAsync()) && (await LocalAuthentication.isEnrolledAsync())
  if (!disponivel) return null

  const { success } = await LocalAuthentication.authenticateAsync({ promptMessage: 'Confirme sua identidade' })
  return success ? SecureStore.getItemAsync('token') : null
}
```

## Firebase

```ts
import { getApp, getApps, initializeApp } from 'firebase/app'

const config = {
  apiKey: process.env.EXPO_PUBLIC_FIREBASE_API_KEY,
  projectId: process.env.EXPO_PUBLIC_FIREBASE_PROJECT_ID,
}

export const app = getApps().length ? getApp() : initializeApp(config)
```

Conferir `getApps()` evita o erro de inicializar duas vezes ao recarregar, mostrado no vídeo.

A configuração do Firebase **não é segredo**. Quem protege os dados são as regras:

```
match /users/{userId} {
  allow read, write: if request.auth != null && request.auth.uid == userId;
}
```

- Comece negando tudo e libere caso a caso.
- Valide também os campos em `create` e `update`, para ninguém gravar `admin: true` em si mesmo.
- Teste no emulador do Firebase.

> **Correção:** o texto dá a entender que o MFA já vem pronto no Firebase. Ele exige o Identity Platform, e o suporte varia entre as bibliotecas.

## Engenharia reversa

Ofuscação, código nativo e detecção de root **dificultam**, mas não impedem. Então:

- Nenhuma chave privada no app. Chame o seu back-end, que chama o serviço.
- `EXPO_PUBLIC_*` vai dentro do app e é visível.
- Play Integrity e App Attest ajudam o servidor a reconhecer um app legítimo.

## Leitura indicada (não resumida)

- [Firebase no Expo](https://docs.expo.dev/guides/using-firebase) · [Segurança no React Native](https://reactnative.dev/docs/security)

## Para revisar

1. O que a biometria local prova ao servidor?
2. Por que a chave do Firebase pode ficar no app?
3. Onde guardar a chave de um serviço de pagamento?
