# Testes

## Em uma frase

Muitos testes rápidos de unidade, alguns de integração e poucos de ponta a ponta nos fluxos críticos.

| Nível | Testa | Custo |
|---|---|---|
| Unidade | Função, serviço ou componente isolado | Baixo |
| Integração | Partes juntas | Médio |
| Ponta a ponta (E2E) | O usuário no navegador | Alto |

**Teste de fumaça:** poucos caminhos essenciais rodados a cada deploy. Se um falhar, a versão não sobe.

## Teste de componente

```ts
// tarefas.ts
import { Component, signal } from '@angular/core'

@Component({
  selector: 'app-tarefas',
  template: `
    <label>Nova tarefa <input #campo /></label>
    <button (click)="adicionar(campo.value); campo.value = ''">Adicionar</button>
    <ul>
      @for (t of itens(); track t.id) {
        <li>{{ t.texto }} <button (click)="remover(t.id)">Remover</button></li>
      } @empty {
        <li>Nenhuma tarefa</li>
      }
    </ul>
  `,
})
export class Tarefas {
  readonly itens = signal<{ id: string; texto: string }[]>([])

  adicionar(texto: string) {
    const limpo = texto.trim()
    if (limpo) this.itens.update((l) => [...l, { id: crypto.randomUUID(), texto: limpo }])
  }

  remover(id: string) {
    this.itens.update((l) => l.filter((t) => t.id !== id))
  }
}
```

```js
import { TestBed } from '@angular/core/testing'
import { Tarefas } from './tarefas'

describe('Tarefas', () => {
  it('mostra a tarefa adicionada', async () => {
    const fixture = TestBed.createComponent(Tarefas)
    const el = fixture.nativeElement
    await fixture.whenStable()

    el.querySelector('input').value = 'Estudar'
    el.querySelector('button').click()
    await fixture.whenStable()

    expect(el.querySelector('li').textContent).toContain('Estudar')
  })
})
```

Teste o que **aparece na tela**, não só a propriedade da classe. Assim o template também é coberto.

- `beforeEach` prepara o cenário de cada teste.
- `fit` roda só aquele teste e `xit` o ignora. Não envie `fit` para o repositório.
- Com NgRx, `provideMockStore` entrega um estado falso.
- Um teste que espera `1000` falha se a tela mostra o valor formatado em reais. Compare com o que o usuário vê.

> **Erro comum:** Usar `[(ngModel)]="item"` sobre a variável do laço. O Angular não permite atribuir a ela; ligue ao elemento da lista ou use um formulário.

> **Atualização:** O Karma foi descontinuado. Projetos novos do Angular usam **Vitest** com `ng test`.

## E2E com Cypress

```js
describe('Tarefas', () => {
  it('adiciona e remove', () => {
    cy.visit('/tarefas')
    cy.get('input').type('Estudar')
    cy.contains('button', 'Adicionar').click()
    cy.contains('li', 'Estudar').contains('button', 'Remover').click()
    cy.contains('Nenhuma tarefa').should('be.visible')
  })
})
```

O Cypress espera os elementos sozinho; evite `cy.wait(2000)`. Playwright é uma alternativa atual, com vários navegadores.

## Para revisar

1. Por que não testar tudo com E2E?
2. O que há de errado em testar só a propriedade da classe?
3. O que entra em um teste de fumaça?

## Para aprofundar

- [Testes no Angular](https://angular.dev/guide/testing)
- [Cenários de componentes](https://angular.dev/guide/testing/components-scenarios)
- [Angular Testing Library](https://testing-library.com/docs/angular-testing-library/intro)
- [Por que Cypress?](https://docs.cypress.io/guides/overview/why-cypress) · [Jasmine](https://jasmine.github.io/)

---

← [Performance e PWA](03-performance-e-pwa.md) · [Índice](../README.md) · [Componentização](05-componentizacao.md) →
