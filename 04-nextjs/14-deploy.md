# Deploy

## Em uma frase

Next.js roda em plataforma gerenciada, em servidor Node ou como arquivos estáticos; cada opção tira ou dá recursos.

| Forma | Recursos | Você cuida de |
|---|---|---|
| Vercel e similares | Todos | Quase nada |
| `next build` + `next start` | Todos | Servidor, HTTPS, processos |
| Docker com `standalone` | Todos | Orquestração |
| Estático (`output: 'export'`) | Sem Server Actions, cookies, ISR ou rotas dinâmicas em tempo de execução | Só hospedar arquivos |

> **Mudou:** O comando `next export` foi removido. Configure `output: 'export'` e rode `next build`. `getStaticPaths` é do Pages Router; no App Router use `generateStaticParams`.

> **Mudou:** `@sls-next/serverless-component`, comum em tutoriais de AWS, está abandonado. Hoje se usa OpenNext ou o adaptador da própria plataforma.

## Docker

Instalar todas as dependências de produção deixa a imagem grande. Com `output: 'standalone'` ela fica bem menor. O exemplo completo está em [React e Next.js na cloud](../16-cloud/03-react-e-nextjs.md#cloud-run).

## Servidor próprio

Para publicar em uma máquina virtual comum:

1. Criar a máquina e acessar por SSH.
2. Instalar Node, clonar o projeto, criar o `.env`, rodar migrações e o build.
3. Apontar o domínio (registro DNS tipo A).
4. Colocar **Nginx** na frente como proxy, com certificado HTTPS.

```nginx
server {
  server_name meusite.com;
  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
  }
}
```

> **Vale saber:** Use um gerenciador (systemd ou PM2) para o processo voltar após queda, não rode como root e feche a porta 3000 para fora. O processo manual serve para aprender; em produção, automatize.

## Variáveis de ambiente

- `.env*` fora do Git. Mantenha um `.env.example` sem valores.
- `NEXT_PUBLIC_*` vai para o navegador e é **gravada no build**. Nunca coloque segredo nela.
- As demais são lidas no servidor.

## Checklist

1. `next build` passa localmente.
2. Migrações rodam **antes** da nova versão.
3. Variáveis de produção cadastradas.
4. Monitoramento e forma de voltar atrás.

## Para revisar

1. O que se perde na exportação estática?
2. Por que trocar `NEXT_PUBLIC_API` no servidor não muda o site?
3. Qual o papel do Nginx?

## Para aprofundar

- [Deploy](https://nextjs.org/docs/app/getting-started/deploying)
- [Hospedagem própria](https://nextjs.org/docs/app/guides/self-hosting)
- [Exportação estática](https://nextjs.org/docs/app/guides/static-exports)

---

← [Metadados e SEO](13-metadados-e-seo.md) · [Índice](../README.md) · [O compilador e o checklist de produção](15-compilador.md) →
