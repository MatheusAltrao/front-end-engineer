# Aula 3 - Padrões de Design e UX em Mobile

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647999&c=17474) · [Código](https://github.com/FIAP/flutter_clean_architecture_application)

*Parte final das transcrições não consultada.*

## Em uma frase

Use padrões de código que já estão no projeto e respeite os hábitos de cada plataforma.

## Padrões no projeto

| Padrão | Onde aparece |
|---|---|
| **Repository** | Esconde de onde vem o dado |
| **DAO** | Operações de uma tabela |
| **Factory** | `Produto.fromJson` |
| **Singleton** | Uma instância de Dio e do banco |
| **Observer** | `ChangeNotifier`, `Stream` |
| **Builder** | `ListView.builder`: cria sob demanda |

**Repository x DAO:** o DAO fala a língua do banco (linhas e tabelas); o Repository, a do domínio, e pode juntar vários DAOs e APIs.

> **Correções:**
> - O texto chama de Singleton uma `DataApi` comum: nada impede criar várias. Registre **uma** instância na injeção de dependência (`get_it`, Riverpod) em vez de criar dentro da classe.
> - No exemplo de DAO, `@delete` e o nome da tabela dependem da entidade; confira com a documentação do Floor.

## UX por plataforma

| | Android | iOS |
|---|---|---|
| Guia | [Material 3](https://m3.material.io/) | [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) |
| Voltar | Gesto ou botão do sistema | Deslizar da borda e botão no topo |
| Área de toque | 48 dp | 44 pt |
| Navegação principal | Barra inferior | Barra de abas |

No Flutter, construtores `.adaptive` (como `Switch.adaptive`) mudam conforme o sistema.

## Princípios

- Ação principal ao alcance do polegar.
- Resposta imediata: carregando, sucesso, erro e **vazio**.
- Peça permissão na hora do uso.
- Contraste, tamanho de fonte do sistema e leitor de tela.
- Permita **desfazer** em vez de pedir confirmação para tudo.

A marca pode ser igual nas duas plataformas; os **gestos e hábitos** devem seguir cada uma. O Nubank é citado como exemplo de app grande em Flutter.

## Para revisar

1. Qual a diferença entre Repository e DAO?
2. O que torna algo de fato um Singleton?
3. Que comportamento deve mudar entre iOS e Android?
