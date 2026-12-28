# Câmera, armazenamento e sensores

## Em uma frase

Plugins dão acesso ao aparelho; sempre trate permissão negada, cancelamento e falha de envio.

## Configurar o Firebase

```bash
dart pub global activate flutterfire_cli
flutterfire configure
flutter pub add firebase_core firebase_storage image_picker sensors_plus
```

> **Atualização:** Não é preciso baixar arquivos e editar o Gradle à mão. O `flutterfire configure` faz isso e gera `firebase_options.dart`.

## Foto e envio

```dart
Future<String?> fotografarEEnviar(String uid) async {
  final foto = await ImagePicker().pickImage(
    source: ImageSource.camera,
    maxWidth: 1600,
    imageQuality: 80,
  );
  if (foto == null) return null; // cancelou

  final ref = FirebaseStorage.instance.ref('usuarios/$uid/${DateTime.now().microsecondsSinceEpoch}.jpg');
  await ref.putData(await foto.readAsBytes(), SettableMetadata(contentType: 'image/jpeg'));
  return ref.getDownloadURL();
}
```

- `readAsBytes` também funciona na web; `File`, não.
- No iOS, explique o uso em `NSCameraUsageDescription`. Sem isso, o app fecha ao abrir a câmera.

## Regras do Storage

> **Segurança:** nunca use `allow read, write: if true`, nem "para testar". Assim **qualquer pessoa** lê, apaga e envia arquivos por sua conta. Comece por regra fechada:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /usuarios/{uid}/{arquivo} {
      allow read, delete: if request.auth != null && request.auth.uid == uid;
      allow create: if request.auth != null && request.auth.uid == uid
        && request.resource.size < 5 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}
```

A URL de `getDownloadURL` tem um token: quem tiver o link abre o arquivo, sem passar pela regra.

## Sensores

```dart
late final StreamSubscription<AccelerometerEvent> _inscricao;

@override
void initState() {
  super.initState();
  _inscricao = accelerometerEventStream().listen((e) => setState(() => _evento = e));
}

@override
void dispose() {
  _inscricao.cancel();
  super.dispose();
}
```

Sem `cancel`, o sensor segue gastando bateria e tenta atualizar uma tela fechada.

> **Atualização:** O antigo `accelerometerEvents` deu lugar a `accelerometerEventStream()`.

Teste sensores em aparelho real; o emulador só simula.

## Listar as fotos ao abrir

```dart
Future<List<String>> listarFotos(String uid) async {
  final pasta = await FirebaseStorage.instance
      .ref('usuarios/$uid')
      .list(const ListOptions(maxResults: 30));
  return Future.wait(pasta.items.map((item) => item.getDownloadURL()));
}
```

- `initState` roda antes do primeiro `build`: é onde a busca começa.
- `Image.network` no lugar de `Image.file`.
- Depois do envio, acrescente a nova URL à lista, sem buscar tudo de novo.
- Mostre o progresso no envio e na listagem.

> **Atenção:**
> - Trate falha: se o envio der erro, "carregando" não pode ficar na tela para sempre. Use `try/finally`.
> - Após um `await`, confira `if (!mounted) return;` antes do `setState`.
> - `list()` sem limite traz até 1.000 itens, sem ordem por data. Para ordenar e paginar, guarde os dados no Firestore.
> - `getDownloadURL` gera um link que abre **sem login**. Quem tiver o endereço vê a foto.

## Para revisar

1. O que acontece se o usuário cancelar a câmera?
2. Por que `if true` é perigoso mesmo em teste?
3. Onde cancelar a inscrição do sensor?

## Para aprofundar

- [Foto com a câmera](https://docs.flutter.dev/cookbook/plugins/picture-using-camera)
- [Regras de segurança do Firebase](https://firebase.google.com/docs/rules)

---

← [Estado e streams](03-estado-e-streams.md) · [Índice](../README.md) · [Autenticação e formulários](05-autenticacao.md) →
