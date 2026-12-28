# Acessibilidade primeiro

## Em uma frase

Se o componente nasce acessível no Design System, todo produto que o usa herda isso; se nasce quebrado, o erro se multiplica.

## Para quem

Deficiência visual, auditiva, motora e cognitiva, mas também quem está com sol na tela, braço engessado, idade avançada ou dislexia. Fonte maior e modo escuro começaram como acessibilidade e viraram recurso de todos.

## WCAG: os quatro princípios

| Princípio | Na prática |
|---|---|
| **Perceptível** | Texto alternativo, legendas, contraste |
| **Operável** | Tudo por teclado, foco visível, sem armadilha de foco |
| **Compreensível** | Labels claras, erro que ensina a corrigir |
| **Robusto** | HTML semântico, funciona com leitores de tela |

Há três níveis: A, AA e AAA. **AA** é a meta usual de mercado e de leis.

> **Vale saber:** Muitos guias citam 50 critérios para o AA, número da WCAG 2.1. Na 2.2 são 55.

## Contraste

Mínimo AA: **4,5:1** em texto normal e **3:1** em texto grande e elementos de interface. Dá para checar no código dos tokens:

```js
const canal = (v) => (v /= 255) <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4;
const luminancia = (hex) => {
  const [r, g, b] = hex.match(/\w\w/g).map((h) => canal(parseInt(h, 16)));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};
const contraste = (a, b) => {
  const [claro, escuro] = [luminancia(a), luminancia(b)].sort((x, y) => y - x);
  return (claro + 0.05) / (escuro + 0.05);
};
console.log(contraste('#000000', '#ffffff')); // 21
console.log(contraste('#4A90E2', '#ffffff') >= 4.5); // false
```

O segundo teste usa a cor primária de exemplo da [Produtos complexos e multiplataforma](02-multiplataforma.md): branco sobre ela **não passa** em texto normal.

## Checklist por componente

- **Botão:** rótulo que diz a ação; estados default, hover, pressed, focus e disabled.
- **Formulário:** `<label>` sempre visível; regras (tamanho da senha) **antes** do envio; erro com a solução.
- **Modal:** foco entra ao abrir, ESC fecha, foco volta ao elemento de origem.
- **Imagem:** descrição do que importa; decorativa leva `alt=""`.
- **Tabela:** `<th>` com `scope`.

```html
<label for="email">E-mail</label>
<input id="email" type="email" required aria-invalid="true" aria-describedby="email-erro" />
<p id="email-erro">E-mail inválido. Use o formato nome@dominio.com.</p>
```

> **Erro comum:** Tratar botão de 44x44 px, fonte mínima de 16 px e entrelinha de 1,5 como exigências AA. São boas metas: 44x44 é nível AAA, e o AA da WCAG 2.2 pede 24x24 px (com exceções). A WCAG não define tamanho mínimo de fonte.

> **Cuidado com estatísticas:** "3% da internet é acessível" fala de **sites**, não de pessoas.

## Como testar

1. **Automático:** axe DevTools, Lighthouse, WAVE. Pegam só parte dos problemas.
2. **Manual:** navegar só com teclado, usar NVDA ou VoiceOver, zoom de 200%.
3. **Com pessoas com deficiência:** o que os outros dois não mostram.

## Para revisar

1. Quais são os quatro princípios da WCAG?
2. O que deve acontecer com o foco ao fechar um modal?
3. Por que passar no Lighthouse não basta?

## Para aprofundar

- [Acessibilidade na web](https://developer.mozilla.org/pt-BR/docs/Web/Accessibility)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Guia WCAG em português](https://guia-wcag.com/)
- [WCAG 2 Overview](https://www.w3.org/WAI/standards-guidelines/wcag/) (W3C)
- [Acessibilidade digital](https://www.gov.br/governodigital/pt-br/acessibilidade-e-usuario/acessibilidade-digital) (Gov.br)
- [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) (Apple)
- [European Accessibility Act](https://www.siteimprove.com/blog/european-accessibility-act-what-june-2025-deadline-means/) (Siteimprove)

---

← [SSR e integração com APIs](../05-angular/06-ssr-e-apis.md) · [Índice](../README.md) · [Produtos complexos e multiplataforma](02-multiplataforma.md) →
