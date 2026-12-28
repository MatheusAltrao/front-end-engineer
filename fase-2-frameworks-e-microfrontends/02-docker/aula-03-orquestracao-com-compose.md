# Aula 3 - Orquestração com Docker Compose

> Fase 2 · Docker · Prof. Douglas · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613019&c=16562) · [Código (Kong + Konga)](https://github.com/dougls/Kong-Konga-DockerCompose) · [Exemplos oficiais](https://github.com/docker/awesome-compose)

## Em uma frase

O Compose descreve em um arquivo todos os containers da aplicação e sobe tudo com um comando.

## Exemplo: WordPress + MySQL

```yaml
services:
  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  site:
    image: wordpress:6
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy

volumes:
  mysql_data:
```

As senhas ficam em um `.env` fora do Git.

- **O nome do serviço é o endereço.** O site acha o banco em `db:3306`. `localhost` ali seria o próprio container.
- **O banco não publica porta.** Só o site precisa ser acessado de fora.
- **O volume** mantém os dados quando o container é recriado.
- `version:` no topo do arquivo é obsoleto.

## Ordem de início

`depends_on` sozinho espera o container **iniciar**, não o banco ficar pronto. Para esperar de verdade, combine `healthcheck` com `condition: service_healthy`.

> **Correção:** o texto diz que o `depends_on` aguarda o serviço estar no ar. Sem a `condition`, só a ordem de início é garantida.

## Política de reinício

| Valor | Reinicia quando |
|---|---|
| `no` | Nunca (padrão) |
| `on-failure` | Saiu com erro |
| `always` | Sempre, inclusive ao reiniciar o Docker |
| `unless-stopped` | Como `always`, exceto se você parou manualmente |

## Comandos

| Quero | Comando |
|---|---|
| Subir em segundo plano | `docker compose up -d` |
| Refazer as imagens | `docker compose up -d --build` |
| Ver logs | `docker compose logs -f site` |
| Várias réplicas | `docker compose up -d --scale api=3` |
| Parar sem remover | `docker compose stop` |
| Remover | `docker compose down` |

Rode os comandos na pasta do arquivo, ou informe o caminho com `-f`.

> **Correção:** o `down` remove containers e redes. Volumes só saem com `-v` e imagens só com `--rmi`. **Cuidado:** `down -v` apaga os dados do banco.

> **Complemento:** o Compose já cria uma rede para o projeto. Declare `networks` só para separar grupos de serviços.

## Leitura indicada (não resumida)

- [Dominando o Docker Compose](https://blog.4linux.com.br/docker-compose-explicado)
- [Políticas de reinício](https://www.baeldung.com/ops/docker-compose-restart-policies)

## Para revisar

1. Por que usar `db:3306` e não `localhost:3306`?
2. O que falta em um `depends_on` simples?
3. O que se perde com `down` e com `down -v`?
