# Aula 2 - GitHub Actions em Ambientes On-Premises

> Fase 5 · GitHub Actions · Prof. Gustavo Scarpim · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=682342&c=17780)

## Em uma frase

Runner próprio executa os jobs na sua máquina, e a manutenção e a segurança passam a ser suas.

O 4º vídeo da página é repetição do 3º.

| | Runner do GitHub | Runner próprio |
|---|---|---|
| Manutenção | GitHub | Você |
| Máquina | Nova a cada job | A mesma, se não configurar |
| Rede interna | Não acessa | Acessa |
| Hardware | Opções fixas | Livre |
| Custo | Minutos do plano | Servidor, energia e tempo |

Use quando precisa acessar a rede interna, usar hardware específico ou cumprir regra sobre onde os dados ficam. Só para economizar, faça a conta incluindo a manutenção.

## Instalar

Em *Settings → Actions → Runners → New self-hosted runner*, siga os comandos da página. Depois, como serviço no Linux:

```bash
sudo ./svc.sh install usuario-do-runner
sudo ./svc.sh start
```

```yaml
name: Publicar interno
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  publicar:
    runs-on: [self-hosted, linux, producao]
    environment: production
    steps:
      - uses: actions/checkout@v6
      - run: docker compose up -d --build --wait
```

`producao` é uma etiqueta que você define no runner.

O runner **sai** para buscar trabalho no GitHub por HTTPS. Não é preciso abrir porta de entrada no firewall.

## Segurança

> **Atenção:** nunca use runner próprio em repositório **público**. Alguém pode abrir um PR com código malicioso e executá-lo dentro da sua rede.

- Usuário sem privilégios de administrador.
- Runner **efêmero** (`--ephemeral`): uma máquina limpa por job.
- Separe os de produção dos demais.
- Lembre: quem está no grupo `docker` tem, na prática, poder de root.
- Atualize sistema e runner; tenha um reserva.

## Limites citados

Até 256 jobs por matriz, 24 horas na fila e 35 dias por execução. Eles mudam: confira na [documentação](https://docs.github.com/en/actions).

## Nos vídeos: uso no dia a dia

- Etiquetas (`labels`) direcionam cada job ao runner certo.
- Execute em máquina virtual ou container isolado, com o mínimo de permissões.
- Suspeita de invasão: remova o runner no GitHub, apague a máquina e registre outro com token novo. Troque também os segredos que ele usou.
- Os logs dos jobs ficam na aba *Actions*; os do próprio runner, na máquina.

## Para revisar

1. Que risco há em repositório público?
2. Por que não é preciso abrir porta de entrada?
3. O que o runner efêmero evita?
