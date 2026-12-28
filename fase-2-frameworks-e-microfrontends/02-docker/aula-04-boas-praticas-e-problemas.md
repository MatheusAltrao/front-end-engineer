# Aula 4 - Boas Práticas e Resolução de Problemas

> Fase 2 · Docker · Prof. Douglas · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613020&c=16562)

## Em uma frase

Imagem boa é pequena, reaproveita cache e não carrega segredos.

## Camadas e cache

Cada `RUN`, `COPY` e `ADD` cria uma camada. Quando uma muda, todas as seguintes são refeitas. Por isso, o que muda pouco vem primeiro. No vídeo, o build cai de uns 55 s para 15 s.

## Escolha da base

| Base do Node | Tamanho na aula | Observação |
|---|---|---|
| padrão | ~1 GB | Traz ferramentas demais e mais vulnerabilidades |
| `slim` | ~70 MB | Debian enxuto |
| `alpine` | ~45 MB | Menor; usa `musl`, e módulos nativos podem falhar |

A imagem da aplicação foi de cerca de 1,5 GB para 429 MB só com a troca de base.

> **Complemento:** separar build e execução reduz ainda mais:
>
> ```dockerfile
> FROM node:22-alpine AS build
> WORKDIR /app
> COPY package*.json ./
> RUN npm ci
> COPY . .
> RUN npm run build
>
> FROM nginx:alpine
> COPY --from=build /app/dist /usr/share/nginx/html
> ```
>
> A imagem final leva só os arquivos prontos.

"Sem vulnerabilidades" vale para o dia da análise. Refaça a verificação e atualize a base.

## Segredos

> **Correção importante:** a aula apresenta `ARG` + `ENV` com `--build-arg` como forma segura de passar senhas. **Não é.** Os valores continuam visíveis em `docker history` e `docker inspect`.

- **Na execução:** variáveis de ambiente do servidor ou um gerenciador de segredos.
- **No build:** segredo montado, que não fica na imagem:

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
```

## Problemas comuns

| Sintoma | Verifique |
|---|---|
| Página não abre | Faltou `-p host:container`? |
| `port is already allocated` | Outra aplicação usa a porta do host; troque o lado esquerdo |
| `npm install` falha | O `package.json` foi copiado antes? |
| Dados sumiram | Faltou um volume |
| Containers não se enxergam | Estão na mesma rede? |
| Funciona local e falha no container | Versão do Node diferente |

Comece sempre por `docker logs NOME`.

## Desafio do módulo (não vale nota)

Criar um Compose com banco, API e front-end na mesma rede, com a aplicação esperando o banco ficar saudável. A [aula 3](aula-03-orquestracao-com-compose.md) tem a base.

## Leitura indicada (não resumida)

- [Entendendo as camadas da imagem](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
- [Tags do Node no Docker Hub](https://hub.docker.com/_/node/tags)

## Para revisar

1. Por que `ARG` não serve para senha?
2. O que invalida o cache de uma camada?
3. Quando `alpine` pode dar problema?
