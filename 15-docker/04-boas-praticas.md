# Boas práticas

## Em uma frase

Imagem boa é pequena, reaproveita cache e não carrega segredos.

## Camadas e cache

Cada `RUN`, `COPY` e `ADD` cria uma camada. Quando uma muda, todas as seguintes são refeitas. Por isso, o que muda pouco vem primeiro.

## Escolha da base

| Base do Node | Tamanho aproximado | Observação |
|---|---|---|
| padrão | ~1 GB | Traz ferramentas demais e mais vulnerabilidades |
| `slim` | ~70 MB | Debian enxuto |
| `alpine` | ~45 MB | Menor; usa `musl`, e módulos nativos podem falhar |

A imagem da aplicação foi de cerca de 1,5 GB para 429 MB só com a troca de base.

> **Vale saber:** Separar build e execução reduz ainda mais:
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

> **Cuidado:** `ARG` + `ENV` com `--build-arg` **não é** forma segura de passar senhas. Os valores continuam visíveis em `docker history` e `docker inspect`.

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

## Projeto prático

Suba com Compose um encurtador de links: banco, API e front-end na mesma rede, com a API esperando o banco ficar saudável e os dados sobrevivendo a um `down`. A nota [Compose](03-compose.md) tem a base.

## Para revisar

1. Por que `ARG` não serve para senha?
2. O que invalida o cache de uma camada?
3. Quando `alpine` pode dar problema?

## Para aprofundar

- [Build em etapas](https://docs.docker.com/build/building/multi-stage/)
- [Segredos no build](https://docs.docker.com/build/building/secrets/)
- [Docker Security](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Entendendo as camadas da imagem](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
- [Tags do Node no Docker Hub](https://hub.docker.com/_/node/tags)

---

← [Docker Compose](03-compose.md) · [Índice](../README.md) · [Fundamentos](../16-cloud/01-fundamentos.md) →
