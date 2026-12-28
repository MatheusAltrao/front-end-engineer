# Aula 6 - Deploy nas Lojas e Manutenção

> Fase 3 · Aplicações Mobile com Flutter · Prof. Filipe · 5 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=622420&c=16751) · [Código](https://github.com/fiap-pos-flutter/desenvolvimento-aplicacoes-mobile-flutter)

*Parte final das transcrições não consultada.*

## Em uma frase

Assine, teste com um grupo pequeno, publique aos poucos e acompanhe as falhas.

## Versão

`version: 1.2.0+15` no `pubspec.yaml`: `1.2.0` aparece ao usuário; `15` é o número interno e **precisa aumentar** a cada envio.

## Android

```bash
flutter build appbundle --release --obfuscate --split-debug-info=build/simbolos
```

| Item | Observação |
|---|---|
| Formato | **AAB** é exigido para apps novos; APK só para teste direto |
| Conta | Taxa única de US$ 25 |
| Teste | Conta pessoal nova precisa de teste fechado antes da produção; veja a regra atual |
| Material | Ícone, capturas, imagem de capa, descrição, política de privacidade, classificação |

> **Correção de segurança:** o texto coloca as senhas da chave direto no `build.gradle`. Guarde em `android/key.properties`, fora do Git junto do `.jks`, e leia de lá. Ative o Play App Signing e faça cópia da chave de envio.

> **Correção:** o texto deixa `minifyEnabled false`. O Flutter já reduz o código por padrão; só desligue se tiver um problema confirmado.

## iOS

- Conta de US$ 99 por ano e um Mac (ou serviço de CI com macOS).
- `flutter build ipa`, envio pelo Xcode ou Transporter.
- Teste pelo **TestFlight**, depois revisão da Apple.
- Se o app cria conta, precisa permitir **excluir a conta** dentro dele.

## Depois de publicar

- Lançamento **gradual**: 5%, 20%, 100%.
- **Crashlytics** para falhas. Guarde os símbolos do build, ou o relatório fica ilegível.
- Não dá para desfazer uma versão instalada: a correção é um novo envio. Por isso, use chaves de configuração remota para desligar recurso com problema.
- Atualize a versão alvo do Android todo ano: a Play exige.

## Desafio do módulo (não vale nota)

Na galeria, cada usuário vê apenas as **próprias** fotos: pasta por usuário no Storage, regras de acesso e lista atualizada após o envio. As regras da [aula 4](aula-04-camera-armazenamento-e-sensores.md) já ajudam.

## Para revisar

1. O que muda entre `1.2.0+15` e `1.2.0+16`?
2. Por que publicar aos poucos?
3. O que nunca vai para o Git?
