# Vários idiomas

## Em uma frase

Os textos ficam em arquivos `.arb`, e o Flutter gera uma classe tipada para cada idioma.

## Configurar

```yaml
# pubspec.yaml
dependencies:
  flutter_localizations:
    sdk: flutter
  intl: any
flutter:
  generate: true
```

```yaml
# l10n.yaml
arb-dir: lib/l10n
template-arb-file: app_pt.arb
output-localization-file: app_localizations.dart
```

```json
{
  "@@locale": "pt",
  "titulo": "Galeria",
  "totalFotos": "{total, plural, =0{Nenhuma foto} one{1 foto} other{{total} fotos}}",
  "@totalFotos": { "placeholders": { "total": { "type": "int" } } }
}
```

```dart
import 'package:flutter/material.dart';
import 'l10n/app_localizations.dart';

class MeuApp extends StatelessWidget {
  const MeuApp({super.key, required this.idioma});

  final ValueNotifier<Locale?> idioma;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
        valueListenable: idioma,
        builder: (context, locale, _) => MaterialApp(
          locale: locale, // nulo segue o navegador
          localizationsDelegates: AppLocalizations.localizationsDelegates,
          supportedLocales: AppLocalizations.supportedLocales,
          home: Builder(
            builder: (context) => Scaffold(
              appBar: AppBar(title: Text(AppLocalizations.of(context)!.titulo)),
            ),
          ),
        ),
      );
}
```

> **Mudou:** O pacote `package:flutter_gen/gen_l10n/...` foi descontinuado: hoje o código é gerado **dentro do projeto**.

> **Vale saber:** Trocar o idioma com um método estático em `MyApp` funciona, mas prende as telas ao app. Um `ValueNotifier` ou a solução de estado do projeto é mais simples de testar.

## Cuidados

- Não monte frases juntando pedaços: a ordem muda entre idiomas. Use parâmetros.
- Plural e gênero vão no `.arb`.
- Datas e valores com `intl`.
- Alguns idiomas aumentam muito o texto. Evite largura fixa.
- Salve a escolha do usuário.

## Envio de imagem

Para enviar arquivos ao Firebase Storage na web, trabalhe com `Uint8List`. Use o pacote `image_picker`, que já escolhe a versão web; não importe `image_picker_for_web` direto.

> **Atenção:** A configuração do Firebase aparece no código do navegador e não é segredo. A proteção vem das [regras do Storage](04-camera-armazenamento-sensores.md#regras-do-storage).

## Detalhes que evitam bugs

**Envio de imagem no navegador**

- Separe **escolher** de **enviar**, com um botão para cada.
- Erro *no default storage bucket*: faltava `storageBucket` nas opções do Firebase.
- O nome do arquivo estava fixo e uma foto apagaria a outra.

> **Atenção:** Usar o nome original do arquivo faz dois `foto.jpg` se sobrescreverem. Gere um nome único e guarde o original à parte.

**Traduções**

- As chaves devem ser **iguais** em todos os `.arb`. Uma diferença deixa texto em inglês na tela em português.
- Texto traduzido não pode estar em widget `const`.
- Idioma sem suporte cai no primeiro de `supportedLocales`. Não edite os arquivos gerados: eles são refeitos.
- O seletor é um `PopupMenuButton` na barra. Mostre cada idioma no próprio nome ("Português", "English") e guarde a escolha.

## Para revisar

1. Por que não concatenar frases?
2. O que acontece se `locale` for nulo?
3. Onde tratar o plural?

## Para aprofundar

- [Internacionalização](https://docs.flutter.dev/ui/internationalization)
- [Internacionalização no Flutter](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization)

---

← [Layouts responsivos](08-web-responsivo.md) · [Índice](../README.md) · [Temas claro e escuro](10-web-temas.md) →
