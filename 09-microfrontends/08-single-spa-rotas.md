# Single SPA: rotas e eventos

## Em uma frase

O shell decide **qual** aplicação aparece em cada caminho; cada aplicação cuida das rotas internas dela.

```html
<single-spa-router>
  <nav><application name="@acme/navbar"></application></nav>
  <main>
    <route path="account"><application name="@acme/account"></application></route>
    <route path="transaction/:id"><application name="@acme/transaction"></application></route>
    <route default><application name="@acme/not-found"></application></route>
  </main>
</single-spa-router>
```

- Uma aplicação **fora** de `route`, como o menu, aparece sempre.
- `default` aparece quando nada combina: é a página 404.
- `/account` combina também com `/account/extrato`. O que vem depois é responsabilidade da própria aplicação.
- `:id` cria um segmento dinâmico.

Para mudar de rota sem recarregar, use `navigateToUrl` do Single SPA ou o roteador do framework.

Só recebe eventos quem está **montado**. Se o aviso parou de funcionar, veja se quem escuta ainda está na tela.

## Autenticação

- **Autenticação:** quem é você. **Autorização:** o que pode fazer.
- O shell pode redirecionar quem não entrou, para melhorar a experiência.

> **Segurança:** esconder rota no navegador **não protege nada**. A API precisa verificar sessão e permissão em toda chamada.

## SEO

Conteúdo montado só no navegador é mais difícil de indexar. Para páginas públicas, prefira renderizar no servidor. Área com login não precisa de SEO.

## Sincronizar estado

| Opção | Uso |
|---|---|
| URL | Filtro, item selecionado |
| Evento | Avisar que algo mudou |
| Buscar na API | O servidor é a fonte da verdade |
| Store compartilhada | Último caso: cria dependência forte |

Exemplo do carrinho: ao adicionar um item, dispare `carrinho:alterado`, e quem mostra o total busca de novo.

## Para revisar

1. Quem cuida de `/account/extrato`?
2. Por que proteger a rota no shell não basta?
3. Por que evitar store global entre microfrontends?

## Para aprofundar

- [History API](https://developer.mozilla.org/pt-BR/docs/Web/API/History_API)
- [CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)
- [Layout do Single SPA](https://single-spa.js.org/docs/layout-overview/) · [Devtools](https://single-spa.js.org/docs/devtools/)

---

← [Single SPA: aplicações](07-single-spa-aplicacoes.md) · [Índice](../README.md) · [Single SPA: parcels e utilitários](09-single-spa-utilitarios.md) →
