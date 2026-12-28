# Aula 1 - Introdução ao Docker

> Fase 2 · Docker · Prof. Douglas · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613017&c=16562)

## Em uma frase

Container empacota a aplicação com tudo de que ela precisa e resolve o "na minha máquina funciona".

## Container x máquina virtual

| | VM | Container |
|---|---|---|
| Isola | Um sistema operacional inteiro | Processos |
| Kernel | Próprio | Compartilhado com o host |
| Tamanho | GB | MB, em geral |
| Início | Minutos | Segundos |

> **Correção:** o texto diz que as diferenças "são poucas". O kernel compartilhado é uma diferença grande: deixa o container leve, mas com isolamento mais fraco que o da VM.

## O que o Linux fornece

- **Namespaces:** o que o processo **enxerga** (rede, usuários, arquivos).
- **Cgroups:** quanto ele **pode usar** (CPU e memória).

> **Atenção:** o material diz que um container com 100% de CPU não afeta os vizinhos. Isso só vale se você **definir limites** (`--cpus`, `-m`); por padrão, não há.

## Vocabulário

| Termo | Analogia |
|---|---|
| Imagem | A classe, somente leitura |
| Container | A instância em execução |
| Dockerfile | A receita da imagem |
| Tag | A versão (`node:22-alpine`) |
| Registry (Docker Hub) | O "GitHub" das imagens |

## Instalação no Windows

```powershell
wsl --install              # instala o WSL com Ubuntu
wsl --list --online        # outras distribuições
```

Depois, Docker Desktop com a integração WSL ativada. Teste:

```bash
docker run hello-world
```

A imagem não existe localmente, então é baixada, o container imprime a mensagem e termina. Container vive enquanto seu processo vive.

> O link "Install Docker Linux" do material aponta para a página do macOS. O correto é [docs.docker.com/engine/install](https://docs.docker.com/engine/install/).

## Leitura indicada (não resumida)

- [Instalar o WSL](https://learn.microsoft.com/pt-br/windows/wsl/install) (Microsoft)
- [O que são namespaces e cgroups](https://etcd.dev/2021/09/20/containers-o-que-sao-namespaces-e-cgroups/)
- [O que é o kernel Linux](https://www.redhat.com/pt-br/topics/linux/what-is-the-linux-kernel) (Red Hat)

## Para revisar

1. Namespaces e cgroups: qual limita e qual isola?
2. Por que o `hello-world` para sozinho?
3. Qual a relação entre imagem e container?
