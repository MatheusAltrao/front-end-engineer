# Segurança em apps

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

> **Cuidado:** Em exemplos antigos de *pinning*, fuja de `badCertificateCallback => true`: isso **desliga** a verificação.

> **Atenção:** Se o certificado mudar e o app não, ele para de funcionar para todos até atualizarem. Por isso o Android desaconselha o uso geral. Adote só com plano de troca.

## Armazenar

| Dado | Onde |
|---|---|
| Token | Keychain / Keystore (`flutter_secure_storage`) |
| Preferência | `shared_preferences` |
| Banco sensível | SQLite criptografado, com a chave no Keystore |

Não escreva dados pessoais no log.

## No processo

- `flutter build --obfuscate --split-debug-info=...`
- Snyk ou similar para dependências, também como extensão do editor.
- `dart pub outdated` e atualização frequente.

> **Atenção:** Filtrar por país é fácil de contornar com VPN e bloqueia usuários reais; use só como apoio.

## Testes de invasão

Profissionais autorizados tentam entrar por aplicativo, API, rede, Wi-Fi, nuvem, dispositivos conectados e **engenharia social** (e-mail ou app falso). A API costuma ser o ponto mais exposto.

Ferramentas como IDA Pro e Hopper remontam boa parte do código de um app publicado. Por isso, não conte com segredo escondido nele.

## OWASP Mobile Top 10

A lista de riscos mobile da OWASP foi refeita. A atual é a de **2024**:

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

> **Erros comuns:**
> - **SHA-256 continua seguro**; MD5 e SHA-1, não. E nenhum deles é criptografia: são *hash*. Para criptografar, use AES-GCM ou ChaCha20-Poly1305.
> - O caso CrowdStrike (2024) foi uma **atualização com defeito**, não invasão. A lição é lançar aos poucos.
> - *Certificate pinning* fica **dentro do app**; não instala certificado nem cookie no celular da pessoa.

## Projeto prático

Bloco de notas privado: login com biometria, conteúdo cifrado no aparelho e bloqueio ao ir para segundo plano. Depois, tente ler os dados com o aparelho em modo de desenvolvedor.

> **Dica:** A chave fica no Keystore ou Keychain, nunca no código nem nas preferências do app.

## Para revisar

1. Que risco o *pinning* cria?
2. Por que a verificação de integridade fica no servidor?
3. O que ofuscação não resolve?

## Para aprofundar

- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [Mobile Application Security](https://cheatsheetseries.owasp.org/cheatsheets/Mobile_Application_Security_Cheat_Sheet.html)
- [Pinning](https://cheatsheetseries.owasp.org/cheatsheets/Pinning_Cheat_Sheet.html)

---

← [Desempenho](04-desempenho.md) · [Índice](../README.md) · [Princípios e criptografia](../14-seguranca/01-principios.md) →
