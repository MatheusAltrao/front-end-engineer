# Branches e ambientes

## Em uma frase

Use o fluxo de ramos mais simples que atenda ao time e proteja a produção com regras.

| Estratégia | Como | Bom para |
|---|---|---|
| GitHub Flow | Ramo curto → PR → `main` | Maioria dos sites |
| Trunk-based | Integração diária e *feature flags* | Times com bons testes |
| Git Flow | `develop`, `release`, `hotfix` | Versões mantidas em paralelo |

> **Vale saber:** O autor do Git Flow, Vincent Driessen, passou a indicar um fluxo mais simples para aplicações web com entrega contínua.

## Ambientes

Cada *environment* do GitHub tem segredos e regras próprios. O mesmo nome, `VERCEL_TOKEN`, pode ter valores diferentes em `staging` e `production`.

```yaml
name: Publicar
on:
  push:
    branches: [develop, main]
permissions:
  contents: read
jobs:
  publicar:
    runs-on: ubuntu-latest
    environment: ${{ github.ref_name == 'main' && 'production' || 'staging' }}
    env:
      ALVO: ${{ github.ref_name == 'main' && 'production' || 'preview' }}
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
    steps:
      - uses: actions/checkout@v6
      - run: npm i -g vercel
      - run: vercel deploy --yes --target="$ALVO" --token="$VERCEL_TOKEN"
```

## Aprovação manual

Em *Settings → Environments → production → Required reviewers*. O job **para sozinho** até alguém aprovar.

> **Cuidado:** `hmarr/auto-approve-action` não é "aprovação manual". Essa ação faz o contrário: **aprova pull requests automaticamente**. Quem segura o deploy é a regra do *environment*.
>
> O parâmetro `--previews` também não existe: sem `--prod`, a Vercel já publica uma prévia.

> **Atenção:** Em repositório privado, os recursos de *environment* dependem do plano. A exigência de revisores, em especial, é restrita. Confira na [documentação](https://docs.github.com/pt/actions/deployment/targeting-different-environments/using-environments-for-deployment).

## Proteger a `main`

Em *Settings → Rules → Rulesets*:

- [ ] Exigir pull request com aprovação
- [ ] Exigir que os testes passem
- [ ] Descartar a aprovação após novo commit
- [ ] Bloquear *force push* e exclusão

## Para revisar

1. Quando o Git Flow compensa?
2. O que realmente segura um deploy até a aprovação?
3. Por que separar os segredos por ambiente?

## Para aprofundar

- [Ambientes de deploy](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [Desenvolvimento baseado em trunk](https://trunkbaseddevelopment.com/)

---

← [Montar um pipeline](03-pipeline-completo.md) · [Índice](../README.md) · [Segurança no pipeline](05-seguranca.md) →
