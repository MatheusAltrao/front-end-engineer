# Princípios e criptografia

## Em uma frase

Proteger é garantir que só quem deve veja, que ninguém altere sem permissão e que funcione quando for preciso.

## Tríade CIA

| Pilar | Pergunta | Exemplo |
|---|---|---|
| Confidencialidade | Quem pode ver? | Criptografia, permissão |
| Integridade | Foi alterado? | Assinatura, hash, auditoria |
| Disponibilidade | Funciona agora? | Backup, redundância |

## Princípios

- **Menor privilégio:** só o acesso necessário.
- **Defesa em profundidade:** várias camadas; se uma cair, outra segura.
- **Seguro por padrão:** quem não configurar nada já está protegido.
- **Falhar com segurança:** na dúvida, negar e não mostrar detalhes.

```ts
export function podeVer(verificar: () => boolean) {
  try {
    return verificar()
  } catch {
    return false // erro nunca libera acesso
  }
}
```

## Hash e integridade

```ts
import { createHash, createHmac, timingSafeEqual } from 'node:crypto'

const chave = process.env.HMAC_KEY ?? 'so-para-exemplo'
export const digital = (texto: string) => createHash('sha256').update(texto).digest('hex')
export const assinar = (texto: string) => createHmac('sha256', chave).update(texto).digest()

export function conferir(texto: string, assinatura: Buffer) {
  const esperada = assinar(texto)
  return esperada.length === assinatura.length && timingSafeEqual(esperada, assinatura)
}

console.log(digital('oi') === digital('oi')) // true
console.log(conferir('valor=10', assinar('valor=10'))) // true
console.log(conferir('valor=99', assinar('valor=10'))) // false
```

> **Erro comum:** Usar SHA-256 puro para garantir que a mensagem não foi alterada. Quem altera a mensagem também recalcula o hash. Contra um atacante, use **HMAC** (chave comum) ou **assinatura digital**. Hash puro serve para detectar erro ou comparar com um valor obtido por canal confiável.

> **Lembre:** hash não é criptografia: não tem volta. E SHA-256 não serve para **senha**; veja [Autenticação](03-autenticacao.md).

## Ameaças comuns

Injeção, XSS, CSRF, *phishing* e *ransomware*. Um caso brasileiro: o ataque à Renner, em 2021, que tirou o site do ar.

## Acompanhar

- [CTIR Gov em números](https://www.gov.br/ctir/pt-br/assuntos/ctir-gov-em-numeros): incidentes no governo brasileiro.

## Para revisar

1. Por que hash puro não garante integridade contra ataque?
2. O que significa falhar com segurança?
3. Dê um exemplo de defesa em profundidade no seu projeto.

## Para aprofundar

- [Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Web Crypto API](https://developer.mozilla.org/pt-BR/docs/Web/API/Web_Crypto_API)

---

← [Segurança em apps](../13-arquitetura-mobile/05-seguranca.md) · [Índice](../README.md) · [Codificação segura](02-codificacao-segura.md) →
