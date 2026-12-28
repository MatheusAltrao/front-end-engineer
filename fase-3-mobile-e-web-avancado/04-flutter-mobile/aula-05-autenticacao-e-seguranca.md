# Aula 5 - Autenticação e Segurança em Apps Flutter

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 9 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622419&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

## Em uma frase

Deixe a tela reagir ao estado do login e nunca mostre o erro técnico ao usuário.

## Login com Firebase

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  runApp(const MeuApp());
}

class Entrada extends StatefulWidget {
  const Entrada({super.key});

  @override
  State<Entrada> createState() => _EntradaState();
}

class _EntradaState extends State<Entrada> {
  final _sessao = FirebaseAuth.instance.authStateChanges();

  @override
  Widget build(BuildContext context) => StreamBuilder<User?>(
        stream: _sessao,
        builder: (context, snap) {
          if (snap.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }
          return snap.data == null ? const PaginaLogin() : const PaginaGaleria();
        },
      );
}
```

`authStateChanges` mantém quem já entrou e reage ao sair. O texto sempre abre na tela de login.

```dart
Future<String?> entrar(String email, String senha) async {
  try {
    await FirebaseAuth.instance.signInWithEmailAndPassword(email: email.trim(), password: senha);
    return null;
  } on FirebaseAuthException catch (e) {
    return switch (e.code) {
      'invalid-credential' || 'wrong-password' || 'user-not-found' => 'E-mail ou senha inválidos.',
      'too-many-requests' => 'Muitas tentativas. Aguarde um pouco.',
      'network-request-failed' => 'Sem conexão.',
      _ => 'Não foi possível entrar.',
    };
  }
}
```

> **Correção:** o texto mostra `e.toString()` na tela. Isso confunde e pode revelar se o e-mail existe.

## Formulário

- `Form` com `TextFormField` e `validator`.
- `autofillHints` para o gerenciador de senhas funcionar.
- Botão desabilitado enquanto envia.
- `dispose()` em cada `TextEditingController`.

## Tema

Nos vídeos, o professor nomeia cores pela **função** (primária, fundo, erro), combinada com o time de design, e não pela cor. É a mesma ideia de [design tokens](../../fase-1-desenvolvimento-web/04-design-system/aula-07-design-tokens.md).

## Segurança além do login

- Regras no Firestore e no Storage: o login sozinho não protege dados.
- Dado sensível local em `flutter_secure_storage`, não em `shared_preferences`.
- Nenhuma chave privada no app.
- App Check reduz o uso do seu Firebase por aplicações falsas.

## Nos vídeos: redesenho das telas

**Formulário**

- `SingleChildScrollView` para o teclado não cobrir os campos.
- `InputDecoration` com `filled`, `prefixIcon` e `OutlineInputBorder` arredondada.
- Os dois campos eram iguais nas duas telas: viraram um componente próprio (`FiapInput`).
- Validar antes de chamar o Firebase: e-mail, senha e confirmação iguais.

> **Complemento:** o vídeo valida com variáveis e `setState` vazio. `Form` com `TextFormField` e `validator` mostra o erro **em cada campo**. E as cores repetidas em cada tela ficam melhor no `ThemeData`.

**Imagem com estados**

```dart
Image.network(
  url,
  fit: BoxFit.cover,
  semanticLabel: 'Foto da galeria',
  loadingBuilder: (context, imagem, progresso) =>
      progresso == null ? imagem : const Center(child: CircularProgressIndicator()),
  errorBuilder: (context, erro, pilha) =>
      const Center(child: Icon(Icons.broken_image)),
)
```

- `Stack` + `Positioned` colocam um rótulo sobre a foto.
- `padding` é o espaço **dentro** da caixa; `margin`, fora.

**Confirmar antes de apagar**

```dart
Future<bool> confirmar(BuildContext context) async =>
    await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Apagar a foto?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context, false),
            child: const Text('Cancelar'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(context, true),
            child: const Text('Apagar'),
          ),
        ],
      ),
    ) ??
    false;
```

> **Atenção:** no vídeo, apagar tira a foto só da tela: ela continua no Firebase e volta ao reabrir. Fica como exercício chamar `ref.delete()` **antes** de remover da lista. Toque longo também é um gesto escondido: ofereça um botão visível.

## Para revisar

1. Que vantagem `authStateChanges` tem sobre navegar após o login?
2. Por que usar a mesma mensagem para e-mail e senha errados?
3. O que ainda protege os dados se alguém ignorar o app?
