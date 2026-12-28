# Aula 6 - Comparativo de Arquiteturas Frontend

> Fase 4 · Princípios e Padrões de Arquitetura em Frontend · Prof. Vinicios Neves · 2 vídeos
> [Abrir a aula](https://on.fiap.com.br/mod/conteudoshtml/view.php?id=647976&c=17474)

## Em uma frase

Não existe a melhor arquitetura: existe a que resolve o seu problema com menos custo.

| Arquitetura | Bom para | Cuidado |
|---|---|---|
| Monólito | Um time, começo de projeto | Acoplamento se não houver módulos |
| SPA | Painel e ferramenta com login | SEO e primeiro carregamento |
| SSR | Conteúdo público e dinâmico | Servidor e cache |
| Estático (Jamstack) | Blog, documentação, institucional | Conteúdo que muda muito |
| Híbrido (Next, Nuxt) | Mistura: escolhe por página | Entender onde cada código roda |
| Microfrontend | Vários times independentes | Coordenação, peso, consistência |

**MVC** e **MVVM** são formas de separar tela e dados. No MVVM, a tela se atualiza ao mudar o modelo, como em Vue e Angular.

## Perguntas para decidir

1. Precisa aparecer no Google?
2. O conteúdo muda por usuário?
3. Quantos times publicam?
4. O que o back-end já oferece?
5. O que a equipe sabe operar?

## Migrar um legado

- Aos poucos, uma rota por vez, com um proxy na frente (*strangler fig*).
- BFF para esconder a API antiga.
- Design system comum, para o usuário não notar a mistura.

## ADR: registre a decisão

Um arquivo curto no repositório, em `docs/adr/0001-titulo.md`:

```md
# 0001 - Usar Nuxt com renderização híbrida

- Status: aceito
- Data: 2026-12-27

## Contexto
Catálogo precisa de SEO; área do aluno é privada.

## Decisão
Catálogo pré-renderizado e área do aluno no cliente, no mesmo projeto.

## Alternativas
SPA pura (sem SEO). Microfrontends (um time só, custo sem ganho).

## Consequências
Precisamos de servidor Node. Revisar se surgir um segundo time.
```

Não altere um ADR antigo: crie outro que o substitua.

## Desafio do módulo (não vale nota)

Definir a arquitetura da **Learnify**, plataforma de cursos com catálogo, vídeos, recomendação, integrações, muitos acessos, web e celular, e bom SEO. Compare opções e justifique.

> **Um caminho possível:** catálogo pré-renderizado, área do aluno dinâmica, BFF para as integrações, vídeo em serviço próprio com CDN e monólito modular até existirem vários times. Registre em um ADR.

## Para revisar

1. Quando microfrontend é custo sem ganho?
2. O que um ADR precisa ter?
3. Que página do seu projeto pede SSR?
