# Single SPA: parcels e utilitários

## Em uma frase

Nem tudo precisa ser uma aplicação: há módulos só de interface e módulos só de código.

## Três tipos

| Tipo | Tem rota? | Tem interface? | Exemplo |
|---|---|---|---|
| **Application** | Sim | Sim | Extrato |
| **Parcel** | Não; montado sob comando | Sim | Janela "novo contato" usada em várias áreas |
| **Utility module** | Não | Não | Cliente de API, autenticação |

> **Observação:** o exemplo abaixo é um **utilitário**, não um parcel.

## Utilitário

```bash
npx create-single-spa --moduleType util-module
```

```js
// @acme/utils
export async function buscarTransacoes() {
  const res = await fetch('/api/transacoes')
  if (!res.ok) throw new Error(`Falha: ${res.status}`)
  return res.json()
}
```

1. Publique e registre no import map.
2. No consumidor, marque `@acme/utils` como externo no webpack.
3. Importe normalmente.

> **Vale saber:** Use utilitário só para o que precisa ser **único em tempo de execução**, como a sessão. Função pura fica melhor em um pacote npm versionado. Mudar um utilitário afeta todos na hora, então mantenha compatibilidade.

Prefira parcel só quando a tela for compartilhada entre frameworks **diferentes**. No mesmo framework, um componente comum basta.

## Design tokens

Cores, fontes e espaços definidos uma vez e consumidos por todos, geralmente como variáveis CSS. Veja [Design Tokens na Prática](../06-design-system/07-design-tokens.md).

## Ambiente de desenvolvimento

Você não precisa subir tudo. Rode só a sua parte e aponte as outras para um ambiente publicado, trocando o endereço no import map (extensão do Single SPA ou `import-map-overrides`).

## Projeto prático

Monte uma loja em três partes (vitrine, carrinho e conta) com um root config. O carrinho deve reagir a eventos da vitrine sem que uma importe a outra.

> **Depois de pronto:** derrube uma das partes e veja o que acontece com as outras. E pergunte se um time só não faria melhor com um monólito bem dividido.

## Para revisar

1. Quando usar parcel em vez de componente?
2. Que tipo de código merece um utilitário?
3. Como testar sua parte sem rodar todas?

## Para aprofundar

- [Módulos JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Modules)
- [Controle de acesso](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html)

---

← [Single SPA: rotas e eventos](08-single-spa-rotas.md) · [Índice](../README.md) · [Medir e otimizar](../10-react-native/01-performance.md) →
