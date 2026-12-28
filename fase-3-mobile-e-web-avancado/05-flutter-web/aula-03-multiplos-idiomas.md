# Aula 3 - Múltiplos Idiomas em Flutter Web

> Fase 3 · Aplicações Web com Flutter · Prof. Filipe · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622430&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-web-flutter)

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

> **Correção (mudou):** o texto importa `package:flutter_gen/gen_l10n/...`. Esse pacote gerado foi descontinuado: hoje o código é gerado **dentro do projeto**.

> **Complemento:** o texto troca o idioma com um método estático em `MyApp`. Funciona, mas prende as telas ao app. Um `ValueNotifier` ou a solução de estado do projeto é mais simples de testar.

## Cuidados

- Não monte frases juntando pedaços: a ordem muda entre idiomas. Use parâmetros.
- Plural e gênero vão no `.arb`.
- Datas e valores com `intl`.
- Alguns idiomas aumentam muito o texto. Evite largura fixa.
- Salve a escolha do usuário.

## Envio de imagem

Os vídeos montam também o envio para o Firebase Storage. Na web, trabalhe com `Uint8List`. Use o pacote `image_picker`, que já escolhe a versão web; não importe `image_picker_for_web` direto.

> **Atenção:** a configuração do Firebase aparece no código do navegador e não é segredo. A proteção vem das [regras do Storage](../04-flutter-mobile/aula-04-camera-armazenamento-e-sensores.md#regras-do-storage).

## No fim dos vídeos

**Envio de imagem no navegador**

- Separe **escolher** de **enviar**, com um botão para cada.
- Erro *no default storage bucket*: faltava `storageBucket` nas opções do Firebase.
- O nome do arquivo estava fixo e uma foto apagaria a outra.

> **Correção:** o vídeo passa a usar o nome original do arquivo. Dois `foto.jpg` ainda se sobrescrevem. Gere um nome único e guarde o original à parte.

**Traduções**

- As chaves devem ser **iguais** em todos os `.arb`. No vídeo, uma diferença deixou um texto em inglês na tela em português.
- Texto traduzido não pode estar em widget `const`.
- Idioma sem suporte cai no primeiro de `supportedLocales`. Não edite os arquivos gerados: eles são refeitos.
- O seletor é um `PopupMenuButton` na barra. Mostre cada idioma no próprio nome ("Português", "English") e guarde a escolha.

## Leitura indicada (não resumida)

- [Internacionalização no Flutter](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization)

## Para revisar

1. Por que não concatenar frases?
2. O que acontece se `locale` for nulo?
3. Onde tratar o plural?
