# Padrões e leis

## Em uma frase

Padrões dizem **o que** garantir; cumprir a norma não significa estar seguro.

| Padrão | Assunto | Interessa quando |
|---|---|---|
| OWASP Top 10 / ASVS | Aplicações web | Sempre |
| CWE | Catálogo de tipos de falha (CWE-79 é XSS, CWE-89 é SQL injection) | Ler relatórios |
| CVE / CVSS | Falha específica e gravidade | Atualizar dependências |
| TLS / HSTS | Comunicação | Sempre |
| PCI DSS | Dados de cartão | Pagamentos |
| ISO 27001 | Gestão da segurança na empresa | Certificação |
| NIST CSF | Organizar o programa | Referência geral |
| LGPD / GDPR | Dados pessoais | Quase sempre |

**CWE x CVE:** a CWE é a categoria ("injeção SQL"); a CVE é um caso ("falha X na versão Y").

## Comunicação

- TLS 1.2 no mínimo; prefira 1.3. SSL e TLS 1.0 e 1.1 estão obsoletos.
- **HSTS** faz o navegador usar só HTTPS:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

> **Atenção:** `includeSubDomains` vale para **todos** os subdomínios. Comece com `max-age` curto e aumente depois de testar. A CSP acima é um ponto de partida: teste com `Content-Security-Policy-Report-Only`.

## Pagamentos

Não deixe o número do cartão passar pelo seu servidor: use os campos do provedor e guarde só o **token**. Isso reduz muito o alcance do PCI DSS, mas não o elimina. O código de segurança (CVV) nunca pode ser guardado após a autorização.

> **Vale saber:** A versão 4 do PCI DSS também exige controlar os **scripts** da página de pagamento. Isso atinge direto o front-end.

## LGPD no front-end

- Colete só o necessário e diga para quê.
- Consentimento antes de cookies que não são essenciais.
- Permita consultar, corrigir e excluir.
- Nada de dado pessoal em URL, log ou ferramenta de análise.

## Segurança desde o projeto

Antes de codificar, pergunte: o que protejo, de quem, por onde entram e o que faço a respeito? Isso é **modelagem de ameaças**, e meia hora com a equipe já ajuda.

## Para revisar

1. Qual a diferença entre CWE e CVE?
2. Por que usar os campos do provedor de pagamento?
3. Qual o risco do `includeSubDomains`?

## Para aprofundar

- [LGPD (texto da lei)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
- [Scripts de terceiros](https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Javascript_Management_Cheat_Sheet.html)
- [ASVS](https://owasp.org/www-project-application-security-verification-standard/)

---

← [Servidores](05-servidores.md) · [Índice](../README.md) · [Encontrar e corrigir falhas](07-verificacao.md) →
