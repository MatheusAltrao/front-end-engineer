# Codificação segura

## Em uma frase

Valide na entrada, separe dado de comando e trate a saída conforme o lugar em que ela aparece.

## XSS

Um texto do usuário vira código na página.

| Tipo | Origem |
|---|---|
| Refletido | URL ou formulário que volta na resposta |
| Armazenado | Banco, como um comentário |
| DOM | Script da própria página |

React, Vue e Angular escapam texto por padrão. O perigo está nas exceções: `dangerouslySetInnerHTML`, `v-html`, `bypassSecurityTrustHtml` e links `javascript:`.

```tsx
import DOMPurify from 'dompurify'

export function Comentario({ html }: { html: string }) {
  return <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
}

export function linkSeguro(url: string) {
  try {
    const u = new URL(url)
    return ['http:', 'https:'].includes(u.protocol) ? u.href : null
  } catch {
    return null
  }
}
```

> **Erro comum:** Usar `escape()` no template. A função `escape` do JavaScript é antiga, serve para URL e **não protege** contra XSS. No EJS, use `<%= valor %>`, que já escapa; `<%- valor %>` não escapa.

Some uma **CSP** como segunda barreira.

## Injeção

```js
// errado: `SELECT * FROM usuarios WHERE email = '${email}'`
const { rows } = await db.query('SELECT id, nome FROM usuarios WHERE email = $1', [email])
```

Consulta com parâmetro separa comando de dado. Validação ajuda, mas não substitui.

## Validar x tratar

- **Validar** na entrada: formato, tamanho, lista do que é **permitido**.
- **Escapar** na saída, conforme o destino: HTML, URL, SQL.
- Validação no navegador é conforto. A do servidor é a que vale.

## Dependências

Casos conhecidos: **Equifax** (2017), por componente sem correção, com 147 milhões de pessoas afetadas; e **event-stream**, pacote npm em que um novo mantenedor pôs código malicioso.

- Menos dependências; `package-lock.json` no Git; `npm ci`.
- `npm audit` ou Dependabot. Desconfie de nomes parecidos com pacotes famosos.
- Espere alguns dias para adotar versão recém-publicada.

## Também

- Segredo fora do código. Se vazou, **troque**: apagar o commit não resolve.
- Mensagem genérica ao usuário, detalhe no log, sem dados pessoais.
- Código simples é mais fácil de revisar.

## Próximo passo

Proteja também a transmissão dos dados (HTTPS) e a autenticação, tema de [Autenticação](03-autenticacao.md).

## Para revisar

1. Que recurso do seu framework ignora a proteção contra XSS?
2. Por que consulta com parâmetro é melhor que limpar texto?
3. O que fazer ao publicar uma chave por engano?

## Para aprofundar

- [Prevenção de XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Prevenção de injeção SQL](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Validação de entrada](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)

---

← [Princípios e criptografia](01-principios.md) · [Índice](../README.md) · [Autenticação e senhas](03-autenticacao.md) →
