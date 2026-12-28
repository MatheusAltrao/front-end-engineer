# OWASP Top 10

## Em uma frase

O Top 10 é a lista dos riscos mais críticos em aplicações web: ponto de partida, não garantia.

> A versão vigente é a de **[2025](https://owasp.org/Top10/2025/)**, usada abaixo. Muito material ainda cita a de 2021.

| 2025 | Risco | Defesa no dia a dia |
|---|---|---|
| A01 | Quebra de controle de acesso | Negar por padrão; conferir o dono de cada registro |
| A02 | Configuração insegura | Cabeçalhos, sem padrão de fábrica, erros genéricos |
| A03 | Falhas na cadeia de fornecimento | Dependências, CI e pacotes verificados |
| A04 | Falhas criptográficas | TLS, algoritmos atuais, chave protegida |
| A05 | Injeção | Parâmetros e escape |
| A06 | Projeto inseguro | Pensar no abuso antes de codificar |
| A07 | Falhas de autenticação | MFA, limite de tentativas, sessão segura |
| A08 | Integridade de software e dados | Assinar e conferir atualizações |
| A09 | Falhas de registro e alerta | Registrar o importante e **avisar** |
| A10 | Tratamento ruim de condições excepcionais | Falhar negando; não ignorar erro |

O que mudou desde 2021: configuração insegura subiu para o 2º lugar; "componentes desatualizados" virou cadeia de fornecimento; SSRF entrou em A01; e A10 é novo.

> **Vale saber:** A posição não reflete só o potencial de dano. A lista combina **dados de ocorrência**, facilidade de exploração, impacto e pesquisa com a comunidade.

## A01 na prática

```ts
type Pedido = { id: string; donoId: string }

export function autorizarPedido(pedido: Pedido | undefined, usuarioId: string) {
  if (!pedido || pedido.donoId !== usuarioId) throw new Error('404')
  return pedido
}
```

Trocar `/pedidos/10` por `/pedidos/11` não pode mostrar o pedido de outra pessoa. Responder 404 evita confirmar que ele existe.

## Outros projetos da OWASP

| Projeto | Uso |
|---|---|
| Cheat Sheet Series | Guia rápido por assunto: o mais útil no dia a dia |
| ASVS | Requisitos verificáveis |
| Dependency-Check | Dependências com falha conhecida |
| ZAP | Testar a aplicação rodando |

> **Nota:** o ZAP deixou a OWASP em 2023, mas continua gratuito e ativo. Rode-o só em sistemas **seus** ou com autorização.

## Para revisar

1. Qual a diferença entre A05 e A06?
2. Como impedir que um usuário veja o pedido de outro?
3. O que é novo em 2025?

## Para aprofundar

- [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Cadeia de fornecimento](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
- [Tratamento de erros](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---

← [Autenticação e senhas](03-autenticacao.md) · [Índice](../README.md) · [Servidores](05-servidores.md) →
