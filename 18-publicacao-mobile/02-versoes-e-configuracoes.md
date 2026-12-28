# Versões e configurações

## Em uma frase

A versão conta o que mudou; a configuração muda por ambiente sem mudar o código.

## SemVer

`MAJOR.MINOR.PATCH`

| Parte | Quando sobe | Exemplo |
|---|---|---|
| MAJOR | Quebra compatibilidade | 1.4.2 → 2.0.0 |
| MINOR | Novidade compatível | 1.4.2 → 1.5.0 |
| PATCH | Correção | 1.4.2 → 1.4.3 |

Faz mais sentido em **bibliotecas**, onde alguém depende do contrato. Em apps, defina uma regra simples com o time.

No `package.json`, `^1.4.2` aceita até antes de 2.0.0; `~1.4.2`, até antes de 1.5.0. Antes de 1.0.0, `^0.4.2` só aceita 0.4.x.

## Versão no app

| Campo | Quem vê |
|---|---|
| `version` | Pessoas |
| `android.versionCode` / `ios.buildNumber` | Lojas; precisa **sempre** aumentar |

Deixe o EAS cuidar do número interno:

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "preview": { "distribution": "internal", "channel": "preview", "environment": "preview" },
    "production": { "autoIncrement": true, "channel": "production", "environment": "production" }
  }
}
```

## Versão automática

Com mensagens no padrão Conventional Commits (`feat:`, `fix:`, `feat!:`), uma ferramenta calcula a versão e escreve o CHANGELOG.

> **Atualização:** O `standard-version` foi descontinuado. Use **release-please** ou **semantic-release**.

> **Erro comum:** Criar no CI uma tag fixa, como `v1.0.0`, e não enviá-la. Na segunda execução, falha. Tag precisa ser calculada e enviada com `git push`.

## Ambientes

```ts
// app.config.ts
import type { ExpoConfig } from 'expo/config'

const producao = process.env.APP_ENV === 'production'

const config: ExpoConfig = {
  name: producao ? 'Minha Loja' : 'Minha Loja (teste)',
  slug: 'minha-loja',
  version: '1.5.0',
  android: { package: producao ? 'com.empresa.loja' : 'com.empresa.loja.teste' },
  ios: { bundleIdentifier: producao ? 'com.empresa.loja' : 'com.empresa.loja.teste' },
}

export default config
```

Com identificadores diferentes, os dois apps ficam instalados juntos.

- O Expo já lê `.env`; o `dotenv` não é necessário.
- Só variáveis `EXPO_PUBLIC_` chegam ao código do app, e são **públicas**.

> **Atenção:** O `.env` evita que as chaves entrem no Git, mas **tudo que vai para o app pode ser lido**. Chave secreta fica no servidor.

*Feature flags* permitem liberar uma função aos poucos e desligá-la sem novo deploy.

## Para revisar

1. Qual a diferença entre `version` e `versionCode`?
2. Quando subir a MAJOR?
3. Por que uma variável do app não é segredo?

## Para aprofundar

- [Variáveis de ambiente no Expo](https://docs.expo.dev/guides/environment-variables/)
- [Versionamento semântico](https://semver.org/lang/pt-BR/)

---

← [Google Play e App Store](01-lojas.md) · [Índice](../README.md) · [Monitorar depois do lançamento](03-monitoramento.md) →
