# Aula 2 - Gerenciamento de Contêineres

> Fase 2 · Docker · Prof. Douglas · 7 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613018&c=16562) · [Código](https://github.com/dougls/node-app)

## Em uma frase

Containers são descartáveis: o que precisa sobreviver vai para a imagem (código) ou para um volume (dados).

## Comandos

| Quero | Comando |
|---|---|
| Listar, inclusive parados | `docker container ls -a` |
| Entrar em um novo | `docker run -it ubuntu` |
| Entrar em um que está rodando | `docker exec -it NOME sh` |
| Acompanhar logs | `docker logs -f NOME` |
| Ver consumo | `docker stats` |
| Parar | `docker stop NOME` |
| Remover | `docker rm NOME` |
| Limitar recursos | `docker run --cpus=1 -m 512m IMAGEM` |
| Mudar limites sem recriar | `docker update --cpus=2 NOME` |

`stop` pede para encerrar e força após alguns segundos; `kill` corta na hora, como segurar o botão do computador.

## Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

- **A ordem importa:** as dependências vêm antes do código para reaproveitar o cache. Na aula, o segundo build fica muito mais rápido por isso.
- Crie um `.dockerignore` com `node_modules`, `.git` e `.env`.
- A imagem da aula passou de 1 GB; base `alpine` e build em etapas reduzem bastante.
- `npm start` de um React de exemplo sobe o servidor de **desenvolvimento**. Em produção, gere o build e sirva os arquivos.

```bash
docker build -t fiap-react:1.0 -f Dockerfile-fiap .
docker run -p 80:3000 fiap-react:1.0     # host:container
```

`EXPOSE` só documenta a porta. Quem publica é o `-p`; sem ele, o navegador não acessa.

### CMD x ENTRYPOINT

`ENTRYPOINT` é o executável; `CMD` são os argumentos padrão, substituíveis no `docker run`.

> **Correção:** o vídeo sugere usar os dois para iniciar dois programas (Datadog e a aplicação). Não funciona assim: o `CMD` é passado como argumento ao `ENTRYPOINT`. Para dois processos, use dois containers.

## Volumes

```bash
docker volume create dados
docker run -d -e MYSQL_ROOT_PASSWORD=troque -v dados:/var/lib/mysql mysql:8
```

O volume sobrevive ao container. O vídeo mostra também o *bind mount*, que liga uma pasta sua ao container:

```bash
docker run -it --mount type=bind,src="$(pwd)/disco1",dst=/disco1 fiap-react:1.0 sh
```

| Tipo | Onde fica | Bom para |
|---|---|---|
| Volume | Gerenciado pelo Docker (`docker volume ls`) | Dados de banco |
| Bind mount | Uma pasta do seu computador | Editar código durante o desenvolvimento |

> **Correção:** o vídeo trata o bind mount como forma antiga e fora de uso. Ele continua comum em desenvolvimento.

O texto ensina o *container de dados*, padrão antigo; volumes nomeados fazem o mesmo de forma mais simples.

## Redes

| Rede | O que faz |
|---|---|
| `bridge` | Padrão; sai para a internet e recebe só o que você publicar |
| `host` | Usa a rede do host **sem isolamento** |
| `none` | Sem rede |

```bash
docker network create app
docker run -d --name api --network app minha-api
```

Em uma rede criada por você, os containers se acham pelo nome (`http://api:3000`).

> **Correção importante:** o vídeo diz que a rede `host` não sai para a internet e recomenda usá-la para isolar um banco. É o **contrário**: ela remove o isolamento, e a porta do banco fica aberta na rede do host. Para isolar, use uma rede própria e não publique a porta, ou crie com `--internal`.

Para mudar a rede de um container existente: `docker network connect app NOME` e `docker network disconnect bridge NOME`.

## Diagnóstico

1. `docker logs -f NOME`: erros e respostas em tempo real (no vídeo, um 404 revela uma rota inexistente).
2. `docker top NOME`: processos dentro do container.
3. `docker stats`: CPU e memória sob carga.

## Tags e registries

`latest` é só a tag usada quando você não informa outra; **não garante** a versão mais nova. Fixe a versão. Prefira imagens oficiais ou de editor verificado. Além do Docker Hub, há AWS ECR e Azure ACR.

## Leitura indicada (não resumida)

- [Armazenamento no Docker](https://stack.desenvolvedor.expert/appendix/docker/armazenamento.html)
- [Rede no Docker](https://stack.desenvolvedor.expert/appendix/docker/rede.html)

## Para revisar

1. Por que copiar `package.json` antes do resto?
2. Qual a diferença entre `EXPOSE` e `-p`?
3. Como isolar um banco de dados?
