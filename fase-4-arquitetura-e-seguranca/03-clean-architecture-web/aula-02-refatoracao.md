# Aula 2 - Estratégias de Refatoração para Clean Architecture

> Fase 4 · Arquiteturas Avançadas e Clean Architecture para Web · Prof. Matheus Pérez · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647985&c=17474)

## Em uma frase

Refatore aos poucos, com testes, começando pela regra que mais muda ou mais dói.

## Plano

1. Mapeie os problemas e escolha **um** fluxo de alto valor.
2. Escreva testes que registram o comportamento atual.
3. Extraia a regra para funções ou entidades puras.
4. Crie um contrato para o que é externo.
5. Monte o caso de uso e ligue tudo na borda.
6. Publique e repita.

Regra do escoteiro: deixe o código um pouco melhor do que encontrou. Não pare o produto para reescrever tudo.

## Antes e depois

Antes, a rota busca no banco, calcula e responde. Depois:

```ts
// dominio.ts
export class Produto {
  constructor(readonly id: string, readonly nome: string, readonly precoCentavos: number) {
    if (!Number.isInteger(precoCentavos) || precoCentavos < 0) throw new Error('Preço inválido')
  }

  comDesconto(porcento: number) {
    if (porcento < 0 || porcento > 100) throw new Error('Desconto inválido')
    return new Produto(this.id, this.nome, Math.round(this.precoCentavos * (1 - porcento / 100)))
  }
}

export interface ProdutoRepository {
  buscar(id: string): Promise<Produto | null>
}
```

```ts
// caso-de-uso.ts
import type { ProdutoRepository } from './dominio'

export const verOferta = (repo: ProdutoRepository) => async (id: string) => {
  const produto = await repo.buscar(id)
  return produto?.comDesconto(10) ?? null
}
```

```ts
// api.ts
import { Produto, type ProdutoRepository } from './dominio'

export const produtoApi: ProdutoRepository = {
  async buscar(id) {
    const res = await fetch(`/api/produtos/${encodeURIComponent(id)}`)
    if (res.status === 404) return null
    if (!res.ok) throw new Error(`Falha ${res.status}`)
    const d: { id: string; nome: string; preco: number } = await res.json()
    return new Produto(d.id, d.nome, Math.round(d.preco * 100))
  },
}
```

O adaptador converte o formato da API. Se ela renomear um campo, só ele muda.

> **Correções no exemplo do texto:**
> - `obterProduto` devolve `Produto | null` **síncrono**, mas banco e API são assíncronos. O contrato deve devolver `Promise`.
> - A rota responde `null` com status 200 quando não acha. O certo é 404.
> - Dinheiro em decimal gera erro de arredondamento. Guarde centavos inteiros.

> **Correção:** o texto diz que cada camada depende só da imediatamente abaixo. A regra é mais simples: a dependência aponta para **dentro**, e pode pular camadas.

## Para revisar

1. Por que escrever testes antes de mexer?
2. Que arquivo muda se a API renomear um campo?
3. Qual fluxo do seu projeto você refatoraria primeiro?
