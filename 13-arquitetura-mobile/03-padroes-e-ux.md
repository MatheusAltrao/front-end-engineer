# Padrões e UX mobile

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

> **Erros comuns:**
> - Uma `DataApi` comum não é Singleton: nada impede criar várias. Registre **uma** instância na injeção de dependência (`get_it`, Riverpod) em vez de criar dentro da classe.
> - Em um DAO, `@delete` e o nome da tabela dependem da entidade; confira com a documentação do Floor.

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

A marca pode ser igual nas duas plataformas; os **gestos e hábitos** devem seguir cada uma. O Nubank é um exemplo de app grande em Flutter.

## Navegação

| Padrão | Quando |
|---|---|
| Abas | De 3 a 5 áreas principais |
| *Springboard* (grade) | Poucas categorias, como a tela inicial da loja |
| Lista | Muitos itens iguais |
| Menu lateral | Itens secundários |
| Metáfora | Controles próprios, como o termostato em casa inteligente |

**Dentro da tela:** carrossel, lista que expande e apresentação inicial (até 3 telas, só na primeira vez).

- Animação deve **explicar** algo, em cerca de 0,3 segundo. Respeite quem pediu menos movimento no sistema.
- Menu escondido é menos usado. O essencial fica à vista.
- Dribbble é bom para inspiração, mas muitas ideias de lá não foram testadas com pessoas.

Leitura: *Mobile Design Pattern Gallery*, de Theresa Neil (2012).

## Interface definida pelo servidor

O servidor manda um JSON que descreve a tela, e o app monta com componentes que já conhece. Nubank e Airbnb usam.

- **Ganha:** muda a tela sem publicar nova versão.
- **Custa:** contrato rígido, versões antigas do app e testes mais difíceis.

O app precisa ignorar com segurança um componente que não conhece. As regras das lojas continuam valendo.

## Para revisar

1. Qual a diferença entre Repository e DAO?
2. O que torna algo de fato um Singleton?
3. Que comportamento deve mudar entre iOS e Android?

## Para aprofundar

- [Injeção de dependência](https://docs.flutter.dev/app-architecture/case-study/dependency-injection)
- [Acessibilidade no Flutter](https://docs.flutter.dev/ui/accessibility)

---

← [Clean Architecture em apps](02-clean-architecture.md) · [Índice](../README.md) · [Desempenho](04-desempenho.md) →
