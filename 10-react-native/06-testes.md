# Testes

## Em uma frase

Teste o que o usuário vê e faz, não como o componente funciona por dentro.

```js
import { render, screen, userEvent } from '@testing-library/react-native'
import { Login } from './Login'

test('mostra erro quando a senha está errada', async () => {
  const entrar = jest.fn().mockRejectedValue(new Error('inválido'))
  const usuario = userEvent.setup()
  render(<Login onEntrar={entrar} />)

  await usuario.type(screen.getByLabelText('E-mail'), 'ana@exemplo.com')
  await usuario.type(screen.getByLabelText('Senha'), 'errada')
  await usuario.press(screen.getByRole('button', { name: 'Entrar' }))

  expect(await screen.findByText('E-mail ou senha inválidos')).toBeOnTheScreen()
  expect(entrar).toHaveBeenCalledTimes(1)
})
```

*(Exemplo ilustrativo; não foi executado.)*

- `getBy`: precisa existir agora. `findBy`: vai aparecer. `queryBy`: conferir que **não** existe.
- Busque por papel ou rótulo. `testID` é o último recurso.
- Simule só o que está fora: rede, câmera, relógio.

## TDD

1. Escreva um teste que falha.
2. Faça o mínimo para passar.
3. Melhore o código com o teste verde.

Rende mais em regras de negócio do que em ajuste visual.

## Em projetos grandes

- Testes independentes e com nomes que descrevem o comportamento.
- Prioridade para o que é crítico: login, dinheiro, cálculo.
- 100% de cobertura não é meta. Cobertura mostra o que **não** foi testado, não a qualidade.
- Rodar no CI a cada pull request.

> **Vale saber:** O Jest não mede fluidez, pois não usa o aparelho. Para desempenho, use as ferramentas da [Medir e otimizar](01-performance.md). Para fluxos completos, Maestro ou Detox.

## Para revisar

1. Quando usar `queryBy`?
2. O que simular e o que não simular?
3. Por que o Jest não detecta animação travada?

## Para aprofundar

- [Testes unitários no Expo](https://docs.expo.dev/develop/unit-testing/)
- [Prioridade das queries](https://testing-library.com/docs/queries/about)
- [Testes no React Native](https://reactnative.dev/docs/testing-overview) · [React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/)

---

← [Segurança, biometria e Firebase](05-seguranca-e-firebase.md) · [Índice](../README.md) · [Módulos nativos](07-modulos-nativos.md) →
