# Aula 1 - Estratégias de Arquitetura para Aplicações Multiplataforma

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 6 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647997&c=17474) · [Código](https://github.com/FIAP/flutter_postech_front_arch1) · [Figma](https://www.figma.com/design/BSObXvoUsKtnZ1c6NOYpem/Google-Bookmark---Postech)

> Os exemplos em Dart desta disciplina não foram executados.

*Parte final das transcrições não consultada.*

## Em uma frase

Separe tela, controle e dados desde o começo, para trocar uma parte sem reescrever as outras.

O projeto é o **Google Bookmark**, um app que busca livros na API do Google Books e salva favoritos, em Flutter com MVC.

## MVC no app

| Parte | Responsabilidade | Não deve |
|---|---|---|
| Model | Dados e conversão do JSON | Conhecer widgets |
| View | Mostrar e receber toques | Chamar a API |
| Controller | Ligar os dois e guardar o estado da tela | Montar widgets |

```dart
class Livro {
  const Livro({required this.id, required this.titulo, this.capa});

  factory Livro.fromJson(Map<String, dynamic> json) {
    final info = json['volumeInfo'] as Map<String, dynamic>? ?? const {};
    return Livro(
      id: json['id'] as String,
      titulo: info['title'] as String? ?? 'Sem título',
      capa: (info['imageLinks'] as Map<String, dynamic>?)?['thumbnail'] as String?,
    );
  }

  final String id;
  final String titulo;
  final String? capa;
}

class BuscaController extends ChangeNotifier {
  BuscaController(this._buscar);

  final Future<List<Livro>> Function(String termo) _buscar;
  List<Livro> livros = const [];
  bool carregando = false;
  String? erro;

  Future<void> buscar(String termo) async {
    carregando = true;
    erro = null;
    notifyListeners();
    try {
      livros = await _buscar(termo);
    } catch (_) {
      erro = 'Não foi possível buscar.';
    } finally {
      carregando = false;
      notifyListeners();
    }
  }
}
```

Livro sem capa ou sem título é comum nessa API: trate campos ausentes.

## Escolher a tecnologia

| Opção | Bom para |
|---|---|
| Nativo (Kotlin, Swift) | Uso intenso do aparelho, equipe especializada |
| Flutter | Mesma aparência em tudo, um código |
| React Native | Equipe que já domina React |

A separação em camadas vale para qualquer uma.

## Limite do MVC

O controller cresce e junta regra, tela e dados. É o problema tratado na [aula 2](aula-02-clean-architecture-mobile.md).

## Para revisar

1. O que o Model não deve conhecer?
2. Por que o controller recebe a função de busca?
3. Quando escolher nativo?
