# Aula 5 - Segurança em Aplicações Mobile

> Fase 4 · Aplicações Mobile com Arquiteturas Modernas · Prof. Dan Vitoriano · 3 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=648001&c=17474) · [Código](https://github.com/FIAP/flutter_clean_architecture_application)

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

## Nos vídeos: testes de invasão

Profissionais autorizados tentam entrar por aplicativo, API, rede, Wi-Fi, nuvem, dispositivos conectados e **engenharia social** (e-mail ou app falso). A API costuma ser o ponto mais exposto.

Ferramentas como IDA Pro e Hopper remontam boa parte do código de um app publicado. Por isso, não conte com segredo escondido nele.

## OWASP Mobile Top 10

O vídeo comenta a lista de **2016**. A atual é a de **2024**:

| 2024 | Risco | No app |
|---|---|---|
| M1 | Uso indevido de credenciais | Nenhuma chave no código |
| M2 | Cadeia de fornecimento | Dependências atualizadas |
| M3 | Autenticação e autorização inseguras | Decidir no **servidor** |
| M4 | Validação insuficiente | Tratar entrada e saída |
| M5 | Comunicação insegura | TLS sempre |
| M6 | Privacidade | Coletar e registrar pouco |
| M7 | Proteção do binário | Ofuscação e integridade |
| M8 | Configuração insegura | Sem modo de teste em produção |
| M9 | Armazenamento inseguro | Keychain / Keystore |
| M10 | Criptografia insuficiente | Algoritmos atuais |

- **Biometria** sozinha só libera a tela. Ela deve destravar uma chave guardada no sistema, e o servidor valida a sessão.
- Não desligue o segundo fator "só para testar": é assim que vai para produção.

> **Correções:**
> - O vídeo sugere trocar SHA-256 por ser antigo. **SHA-256 continua seguro**; MD5 e SHA-1, não. E nenhum deles é criptografia: são *hash*. Para criptografar, use AES-GCM ou ChaCha20-Poly1305.
> - O caso CrowdStrike (2024) foi uma **atualização com defeito**, não invasão. A lição é lançar aos poucos.
> - *Certificate pinning* fica **dentro do app**; não instala certificado nem cookie no celular da pessoa.

## Desafio do módulo (não vale nota)

No e-commerce, criar o **carrinho**: adicionar, mudar quantidade, remover, total e persistência no aparelho, com o domínio bem separado.

> **Dica:** calcule o total na entidade `Carrinho`, em centavos, e deixe o **servidor** recalcular o preço na compra.

## Para revisar

1. Que risco o *pinning* cria?
2. Por que a verificação de integridade fica no servidor?
3. O que ofuscação não resolve?
