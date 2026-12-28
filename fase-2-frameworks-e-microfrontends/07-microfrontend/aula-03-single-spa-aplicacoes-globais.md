# Aula 3 - Single SPA: Aplicações Globais

> Fase 2 · Microfrontend · Prof. Vinicios Neves · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=613074&c=16562)

## Em uma frase

Dependências comuns ficam em um só lugar, e a comunicação entre partes usa eventos simples do navegador.

## Dependências compartilhadas

O `create-single-spa` marca `react` e `react-dom` como **externos**: eles não entram no pacote de cada parte. Por isso precisam estar no import map do root config. Assim, o usuário baixa React uma vez.

> **Complemento:** com isso, todos usam a **mesma versão**. Atualizar o React vira uma mudança combinada entre os times. Desde a versão 19, o React não publica mais arquivos UMD; confira o formato aceito pela sua configuração.

## Comunicação por evento

```tsx
import { useEffect, useState } from 'react'

interface Detalhe { mensagem: string }

export function Emissor() {
  const avisar = () =>
    window.dispatchEvent(new CustomEvent<Detalhe>('@bytebank/aviso', { detail: { mensagem: 'Olá' } }))
  return <button type="button" onClick={avisar}>Avisar</button>
}

export function Ouvinte() {
  const [texto, setTexto] = useState('')
  useEffect(() => {
    const ouvir = (e: Event) => setTexto((e as CustomEvent<Detalhe>).detail.mensagem)
    window.addEventListener('@bytebank/aviso', ouvir)
    return () => window.removeEventListener('@bytebank/aviso', ouvir)
  }, [])
  return <p>{texto}</p>
}
```

- **Remova o ouvinte** ao desmontar. Sem isso, cada visita soma um novo.
- Quem não estiver montado **perde o evento**. Para um estado que precisa persistir, use a URL ou um serviço comum.
- Prefixe o nome e documente o formato: ele é um contrato entre times.
- Envie só o necessário, como um ID. Nunca um token: qualquer script da página pode ouvir.

## Preciso mesmo comunicar?

Antes de criar um evento, pergunte se as duas partes não deveriam ser uma só.

## Leitura indicada (não resumida)

- [Building applications](https://single-spa.js.org/docs/building-applications) · [Separating applications](https://single-spa.js.org/docs/separating-applications)

## Para revisar

1. Por que o React vai no import map?
2. O que acontece com um evento disparado antes de o ouvinte existir?
3. Que dado não deve ir em um evento?
