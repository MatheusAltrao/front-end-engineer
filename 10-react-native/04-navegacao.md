# Navegação e deep linking

## Em uma frase

No Expo Router, cada arquivo em `app/` é uma tela, e o `_layout` decide como elas se organizam.

## Tipos

| Tipo | Uso |
|---|---|
| **Stack** | Avançar e voltar: lista e detalhe |
| **Tabs** | De 3 a 5 áreas principais |
| **Drawer** | Muitas seções secundárias |

```tsx
import { Tabs } from 'expo-router'

export default function Layout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: 'teal' }}>
      <Tabs.Screen name="index" options={{ title: 'Início' }} />
      <Tabs.Screen name="contato/index" options={{ title: 'Contato' }} />
    </Tabs>
  )
}
```

`(tabs)` é um **grupo**: organiza sem aparecer no endereço. Sem `title`, aparece o caminho do arquivo.

## Métodos do `router`

| Método | Efeito |
|---|---|
| `push` | Empilha uma nova tela |
| `navigate` | Vai para a rota |
| `replace` | Troca a atual: use após o login |
| `back` | Volta; confira `canGoBack()` antes |
| `dismiss` / `dismissAll` | Fecha telas da pilha ou modais |
| `setParams` | Muda parâmetros da tela atual |

> **Erros comuns:**
> - `replace` troca **só a tela atual**; não limpa o histórico inteiro.
> - `canDismiss()` informa se **há o que fechar**. Não impede o usuário de fechar um modal.

## Links que abrem o app

| Tipo | Exemplo | Observação |
|---|---|---|
| Deep link | `meuapp://pedido/42` | Simples; outro app pode registrar o mesmo esquema |
| Universal Link (iOS) / App Link (Android) | `https://meusite.com/pedido/42` | Exige prova de posse do domínio; abre o site se não houver app |

Os segundos pedem um arquivo no site: `apple-app-site-association` e `assetlinks.json`.

> **Segurança:** trate o link como entrada não confiável. Valide os parâmetros e nunca execute pagamento ou exclusão só por abri-lo.

**Handoff**, da Apple, continua a atividade em outro aparelho e depende de Universal Links.

## Para revisar

1. Que método usar depois do login?
2. Qual a vantagem do Universal Link?
3. Por que validar os parâmetros de um link?

## Para aprofundar

- [Linking](https://reactnative.dev/docs/linking)
- [Introdução ao Expo Router](https://docs.expo.dev/router/introduction/)
- Expo Router: [Stack](https://docs.expo.dev/router/advanced/stack/), [Tabs](https://docs.expo.dev/router/advanced/tabs/), [Drawer](https://docs.expo.dev/router/advanced/drawer/)

---

← [Context e estado global](03-estado-global.md) · [Índice](../README.md) · [Segurança, biometria e Firebase](05-seguranca-e-firebase.md) →
