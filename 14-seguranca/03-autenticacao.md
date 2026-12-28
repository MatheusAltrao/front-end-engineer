# Autenticação e senhas

## Em uma frase

Guarde senha com algoritmo **lento** e com sal, use MFA e proteja a sessão.

## Senhas

| Algoritmo | Uso |
|---|---|
| **Argon2id** | Primeira escolha |
| scrypt | Boa opção; já vem no Node |
| bcrypt | Aceitável; considera só os primeiros 72 bytes |
| MD5, SHA-1, SHA-256 | **Nunca**: rápidos demais |

- **Sal:** valor aleatório por usuário. Essas bibliotecas já geram.
- **Pimenta:** segredo extra guardado fora do banco.

```js
import bcrypt from 'bcrypt'

const hash = await bcrypt.hash('uma frase longa e única', 12)
console.log(await bcrypt.compare('uma frase longa e única', hash)) // true
console.log(await bcrypt.compare('outra', hash)) // false
```

> **Erro comum:** Chamar `compare` **fora** do callback que cria o `hash`. A variável não existe naquele ponto e o programa falha. Com `await`, a ordem fica certa.

## Política de senha atual

O NIST recomenda **tamanho** (15 ou mais sem MFA; mínimo de 8 com MFA), aceitar todos os caracteres, recusar senhas vazadas e **não** exigir troca periódica nem símbolos obrigatórios. É diferente do que muitos sistemas ainda fazem.

## MFA

Do mais forte ao mais fraco: *passkey* ou chave física, aplicativo autenticador, SMS. Guarde códigos de recuperação.

## Login

- Mesma resposta para e-mail ou senha errados, inclusive na recuperação.
- Limite por conta e por IP, com espera crescente.
- CAPTCHA só após comportamento suspeito.
- Link de recuperação de uso único, curto e guardado como hash.

## Sessão

- ID aleatório novo após o login.
- Cookie `HttpOnly`, `Secure`, `SameSite=Lax` ou `Strict`.
- Encerrar no servidor ao sair e ao trocar a senha.
- JWT curto, com algoritmo fixado na verificação.

**Autorização** é outra etapa: em cada pedido, confira se **aquele** registro pertence ao usuário.

## Para revisar

1. Por que rapidez é defeito em hash de senha?
2. O que o sal impede?
3. Por que trocar o ID da sessão após o login?

## Para aprofundar

- [Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Passkeys](https://cheatsheetseries.owasp.org/cheatsheets/Passkey_Security_Cheat_Sheet.html)

---

← [Codificação segura](02-codificacao-segura.md) · [Índice](../README.md) · [OWASP Top 10](04-owasp-top-10.md) →
