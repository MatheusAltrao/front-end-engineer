# Clean Architecture na web

## Em uma frase

A regra de negócio fica no centro e não sabe que existem React, banco ou HTTP.

## Camadas

| Camada | Contém | Exemplo |
|---|---|---|
| Entidades | Regras da empresa | "Saldo não fica negativo" |
| Casos de uso | O que a aplicação faz | Transferir valor |
| Adaptadores | Tradução entre dentro e fora | Repositório, apresentador |
| Externa | Detalhes trocáveis | React, Axios, banco |

**Regra da dependência:** o código de fora conhece o de dentro, nunca o contrário.

## Acoplamento

```ts
interface Notificador {
  enviar(para: string, texto: string): Promise<void>
}

class CriarUsuario {
  constructor(private readonly notificador: Notificador) {}
  async executar(email: string) {
    if (!email.includes('@')) throw new Error('E-mail inválido')
    await this.notificador.enviar(email, 'Bem-vindo')
  }
}

class NotificadorNoConsole implements Notificador {
  async enviar(para: string, texto: string) { console.log(para, texto) }
}

await new CriarUsuario(new NotificadorNoConsole()).executar('ana@exemplo.com')
```

A classe depende do **contrato**. No teste, passe uma versão falsa.

> **Vale saber:** Dá para injetar a dependência em JavaScript puro, mas sem contrato escrito. Com TypeScript, a `interface` deixa a fronteira explícita.

## Vale para front-end?

Vale quando há **regra de verdade** no cliente: cálculo, edição complexa, funcionamento offline.

> **Atenção:** Se a tela só lista e envia dados, quatro camadas para um `GET` são exagero. Comece com funções puras para as regras e um módulo de acesso à API. Isso já entrega boa parte do ganho.

## Sinais de problema

- Mudar um campo mexe em dez arquivos.
- Só dá para testar a regra abrindo a tela.
- Trocar uma biblioteca parece impossível.

## Para revisar

1. Para onde apontam as dependências?
2. Por que o caso de uso recebe uma interface?
3. Quando as camadas são exagero?

## Para aprofundar

- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture/)
- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

← [Como comparar e decidir](06-comparativo.md) · [Índice](../README.md) · [Refatorar sem parar tudo](08-refatoracao.md) →
