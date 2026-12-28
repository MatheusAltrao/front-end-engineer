# Aula 5 - Single SPA: Parcels e Utilitários

> Fase 2 · Microfrontend · Prof. Vinicios Neves · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613076&c=16562)

## Em uma frase

Nem tudo precisa ser uma aplicação: há módulos só de interface e módulos só de código.

## Três tipos

| Tipo | Tem rota? | Tem interface? | Exemplo |
|---|---|---|---|
| **Application** | Sim | Sim | Extrato |
| **Parcel** | Não; montado sob comando | Sim | Janela "novo contato" usada em várias áreas |
| **Utility module** | Não | Não | Cliente de API, autenticação |

> **Observação:** apesar do título, os vídeos constroem um **utilitário**, não um parcel.

## Utilitário

```bash
npx create-single-spa --moduleType util-module
```

```js
// @bytebank/utils
export async function buscarTransacoes() {
  const res = await fetch('/api/transacoes')
  if (!res.ok) throw new Error(`Falha: ${res.status}`)
  return res.json()
}
```

1. Publique e registre no import map.
2. No consumidor, marque `@bytebank/utils` como externo no webpack.
3. Importe normalmente.

> **Complemento:** use utilitário só para o que precisa ser **único em tempo de execução**, como a sessão. Função pura fica melhor em um pacote npm versionado. Mudar um utilitário afeta todos na hora, então mantenha compatibilidade.

Prefira parcel só quando a tela for compartilhada entre frameworks **diferentes**. No mesmo framework, um componente comum basta.

## Design tokens

Cores, fontes e espaços definidos uma vez e consumidos por todos, geralmente como variáveis CSS. Veja [Design Tokens na Prática](../../fase-1-desenvolvimento-web/04-design-system/aula-07-design-tokens.md).

## Ambiente de desenvolvimento

Você não precisa subir tudo. Rode só a sua parte e aponte as outras para um ambiente publicado, trocando o endereço no import map (extensão do Single SPA ou `import-map-overrides`).

## Desafio do módulo (não vale nota)

Lista de tarefas com microfrontends para listar, criar, editar e remover, integrados por um root config e eventos.

> **Complemento:** é um bom exercício, mas a divisão é artificial. Em um projeto real, a lista de tarefas inteira seria uma parte só.

## Para revisar

1. Quando usar parcel em vez de componente?
2. Que tipo de código merece um utilitário?
3. Como testar sua parte sem rodar todas?
