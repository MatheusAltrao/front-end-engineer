# Aula 5 - Testes em Aplicações Flutter Web

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 4 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622432&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

## Em uma frase

Separe a regra em uma classe sem tela, teste-a sozinha e deixe poucos testes no navegador real.

| Tipo | Testa | Comando |
|---|---|---|
| Unidade | Função ou classe | `flutter test` |
| Widget | Uma tela, sem navegador | `flutter test` |
| Integração | O app no navegador | `flutter drive` |

## Unidade

```dart
enum ErroArquivo { formato, tamanho }

ErroArquivo? validarImagem(String nome, int bytes, {int maximo = 5 * 1024 * 1024}) {
  final n = nome.toLowerCase();
  if (!n.endsWith('.jpg') && !n.endsWith('.jpeg')) return ErroArquivo.formato;
  if (bytes > maximo) return ErroArquivo.tamanho;
  return null;
}
```

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('validarImagem', () {
    test('aceita JPEG, inclusive em maiúsculas', () => expect(validarImagem('FOTO.JPG', 10), isNull));
    test('recusa PNG', () => expect(validarImagem('foto.png', 10), ErroArquivo.formato));
    test('recusa acima do limite', () => expect(validarImagem('a.jpg', 11, maximo: 10), ErroArquivo.tamanho));
  });
}
```

Devolver o **motivo** permite mostrar uma mensagem útil. Teste também os limites exatos.

> **Correções:**
> - O teste `expect(imageName.isNotEmpty, true)` do texto cria a variável e confere a própria variável: nunca falha e não testa nada.
> - O texto menciona `.jpg`, mas a constante só tem `.jpeg`.
> - Extensão não garante o conteúdo. O **servidor** precisa validar tipo e tamanho; o cliente só ajuda o usuário.

## Widget

```dart
testWidgets('abre o seletor de idioma', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: Inicio()));
  await tester.tap(find.byIcon(Icons.language));
  await tester.pumpAndSettle();
  expect(find.text('English'), findsOneWidget);
});
```

- `pump` avança um quadro; `pumpAndSettle` espera as animações. Com um indicador girando sem fim, ele estoura o tempo.
- Busque por texto ou rótulo; `Key` quando não houver opção.

## Integração no navegador

```bash
chromedriver --port=4444 &
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome
```

O ChromeDriver precisa ter a mesma versão principal do Chrome. O texto não cita que ele deve estar rodando.

Use um projeto de teste ou o emulador do Firebase, nunca a base real.

## No fim dos vídeos

O teste abre o app, toca no ícone de idiomas, escolhe "Português" e espera o botão "Selecionar imagem". Depois o professor muda o texto esperado para **ver o teste falhar**: bom hábito, porque teste que nunca falhou não prova nada.

> **Atenção:** o teste espera 3 segundos fixos. Use `pumpAndSettle()` ou repita até o elemento aparecer. Procurar por `Key` também evita quebrar quando o texto muda, menos quando o texto é o que se quer testar.

## Leitura indicada (não resumida)

- [Testes no Flutter](https://docs.flutter.dev/testing/overview)

## Para revisar

1. Por que um teste que nunca falha é inútil?
2. Quando `pumpAndSettle` trava?
3. Por que validar o arquivo também no servidor?
