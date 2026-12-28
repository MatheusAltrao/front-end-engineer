# Publicar no Azure

## Em uma frase

Cada microfrontend vira um conjunto de arquivos estáticos com pipeline próprio, atrás de uma CDN.

## Arquitetura

1. `ng build` gera os arquivos de cada aplicação.
2. Cada uma vai para seu destino: contêiner no Blob Storage ou Static Web Apps.
3. Uma CDN entrega com HTTPS e cache.
4. O host conhece o endereço de cada remote por um **manifesto**, trocado por ambiente.

> **Mudou:** Os perfis do Azure CDN com Akamai e Verizon já foram encerrados, e o clássico da Microsoft não aceita perfis novos e sai do ar em **30/09/2027**. Use o [Azure Front Door](https://learn.microsoft.com/azure/frontdoor/migration-faq).

## Cache: o ponto que mais quebra

| Arquivo | Cache |
|---|---|
| `main-A1B2C3.js` (com hash) | Longo: `max-age=31536000, immutable` |
| `index.html` | `no-cache` |
| `remoteEntry.js` ou `remoteEntry.json` | `no-cache` |
| Manifesto dos remotes | `no-cache` |

Se o arquivo de entrada do remote ficar em cache, o host procura arquivos que não existem mais.

> **Vale saber:** O remote fica em outra origem, então precisa liberar **CORS** para o domínio do host. Em SPA, configure a página de erro para devolver `index.html`.

## Azure DevOps

- **Boards:** épicos, histórias e tarefas.
- **Repos:** código. **Pipelines:** build e deploy.
- **Service connection:** liga o pipeline à assinatura do Azure.
- É preciso uma **assinatura ativa**. O pool de agentes da Microsoft tem limite gratuito; também dá para usar uma máquina sua.

```yaml
trigger:
  branches: { include: [main] }
  paths: { include: [projects/perfil] }

pool:
  vmImage: ubuntu-latest

steps:
  - task: NodeTool@0
    inputs: { versionSpec: 22.x }
  - script: npm ci
  - script: npx ng test perfil --watch=false
  - script: npx ng build perfil
  - task: AzureCLI@2
    inputs:
      azureSubscription: minha-conexao
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: >
        az storage blob upload-batch -s dist/perfil/browser -d '$web/perfil'
        --account-name minhaconta --auth-mode login --overwrite
```

O filtro `paths` faz só o microfrontend alterado ser publicado.

> **Não confunda:** "Azure DevOps" e "Azure" são produtos diferentes. O primeiro gerencia código e pipelines; o segundo hospeda a aplicação.

## Para revisar

1. Que arquivo do remote nunca deve ter cache longo?
2. Por que o remote precisa de CORS?
3. Como publicar só o microfrontend alterado?

## Para aprofundar

- [CORS](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Guides/CORS)
- [OIDC com Azure](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure)

---

← [Isolamento de CSS](04-isolamento-de-css.md) · [Índice](../README.md) · [Single SPA: root config](06-single-spa-root-config.md) →
