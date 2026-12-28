# Aula 4 - Múltiplos Temas em Flutter Web

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622431&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

## Em uma frase

Defina tema claro e escuro uma vez e leia sempre `Theme.of(context)`, nunca uma cor fixa.

```dart
ThemeData criarTema(Brightness brilho) => ThemeData(
      colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal, brightness: brilho),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(minimumSize: const Size(48, 48)),
      ),
    );

class ControleDeTema extends ValueNotifier<ThemeMode> {
  ControleDeTema(this._prefs) : super(ThemeMode.values.byName(_prefs.getString(_chave) ?? 'system'));

  static const _chave = 'tema';
  final SharedPreferences _prefs;

  Future<void> mudar(ThemeMode modo) async {
    value = modo;
    await _prefs.setString(_chave, modo.name);
  }
}

class MeuApp extends StatelessWidget {
  const MeuApp({super.key, required this.tema});

  final ControleDeTema tema;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
        valueListenable: tema,
        builder: (_, modo, __) => MaterialApp(
          theme: criarTema(Brightness.light),
          darkTheme: criarTema(Brightness.dark),
          themeMode: modo,
          home: const Inicio(),
        ),
      );
}
```

Na tela:

```dart
final cores = Theme.of(context).colorScheme;
ColoredBox(color: cores.primaryContainer, child: Text('Olá', style: TextStyle(color: cores.onPrimaryContainer)));
```

- Cada cor tem o par `on...`, com contraste pensado para texto sobre ela.
- Ofereça três opções: claro, escuro e **seguir o sistema**.

> **Correção:** o texto estiliza com `primaryColor` e `buttonTheme`. Os botões atuais **ignoram** `buttonTheme`; use `ColorScheme` e temas como `filledButtonTheme`.

> **Complemento:** o texto troca todo o `ThemeData` por um método estático. `theme`, `darkTheme` e `themeMode` já fazem isso e respeitam o sistema.

Para valores próprios, como um espaçamento da marca, use `ThemeExtension`.

## Leitura indicada (não resumida)

- [Temas no Flutter](https://docs.flutter.dev/cookbook/design/themes) · [shared_preferences](https://pub.dev/packages/shared_preferences)

## Para revisar

1. Para que serve `onPrimary`?
2. Por que oferecer "seguir o sistema"?
3. Por que `buttonTheme` não muda o botão?
