# Aula 5 - Segurança em Aplicações Mobile

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=648001&c=17474) · [Código](https://github.com/FIAP/flutter_clean_architecture_application)

*Parte final das transcrições não consultada.*

## Em uma frase

O aparelho não é confiável: proteja o que está nele e valide tudo no servidor.

## Ameaças

| Ameaça | Defesa |
|---|---|
| Interceptar a comunicação | HTTPS; *pinning* em casos de alto risco |
| Ler o app (engenharia reversa) | Nenhum segredo no pacote; ofuscação dificulta |
| App adulterado | Play Integrity e App Attest, verificados **no servidor** |
| Aparelho com root ou jailbreak | Detectar e limitar funções sensíveis |
| Força bruta e robôs | Limite de tentativas e MFA |
| Arquivo em área compartilhada | Armazenamento interno do app |

Referência: [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/) e MASVS.

## Certificate pinning

O app aceita só o certificado (ou a chave) do seu servidor.

```dart
Dio criarDio(Set<String> digitais) {
  final dio = Dio();
  dio.httpClientAdapter = IOHttpClientAdapter(
    validateCertificate: (cert, host, port) =>
        cert != null && digitais.contains(sha256.convert(cert.der).toString()),
  );
  return dio;
}
```

Passe sempre **duas** digitais: a atual e a reserva.

> **Correção:** o exemplo do texto usa `RaisedButton`, removido do Flutter. Ao seguir exemplos antigos de *pinning*, cuidado com `badCertificateCallback => true`: isso **desliga** a verificação.

> **Atenção:** se o certificado mudar e o app não, ele para de funcionar para todos até atualizarem. Por isso o Android desaconselha o uso geral. Adote só com plano de troca.

## Armazenar

| Dado | Onde |
|---|---|
| Token | Keychain / Keystore (`flutter_secure_storage`) |
| Preferência | `shared_preferences` |
| Banco sensível | SQLite criptografado, com a chave no Keystore |

Não escreva dados pessoais no log.

## No processo

- `flutter build --obfuscate --split-debug-info=...`
- Snyk ou similar para dependências (o vídeo usa a extensão no VS Code).
- `dart pub outdated` e atualização frequente.

> **Correção:** o texto indica filtrar por país para barrar ataques. Isso é fácil de contornar com VPN e bloqueia usuários reais; use só como apoio.

## Desafio do módulo (não vale nota)

No e-commerce, criar o **carrinho**: adicionar, mudar quantidade, remover, total e persistência no aparelho, com o domínio bem separado.

> **Dica:** calcule o total na entidade `Carrinho`, em centavos, e deixe o **servidor** recalcular o preço na compra.

## Para revisar

1. Que risco o *pinning* cria?
2. Por que a verificação de integridade fica no servidor?
3. O que ofuscação não resolve?
