## Criando o Primeiro Componente

Vamos criar uma pasta chamada `components` dentro de `src`, e dentro dela, uma pasta chamada `Botao`, contendo um arquivo `index.tsx`.

### Estrutura:

```
src/
└── components/
    └── Botao/
        └── index.tsx
```

### Código do componente `Botao`:

```tsx
import React from 'react';

class Botao extends React.Component {
  render() {
    return (
      <button>
        Botão
      </button>
    );
  }
}

export default Botao;
```

---

## Usando o Componente no App.tsx

No arquivo `App.tsx`, importe o componente e o utilize:

```tsx
import React from 'react';
import Botao from './components/Botao';

function App() {
  return (
    <div className="App">
      <Botao />
    </div>
  );
}

export default App;
```

> ⚠️ Dica: Renderize o componente como uma tag HTML (`<Botao />`), **não** como função (`{Botao()}`) ou como variável (`{Botao}`).

---

## Boas Práticas com Componentes

### DRY - *Don't Repeat Yourself*

Evite repetir código. Crie componentes reutilizáveis, como um botão que pode ser usado em várias partes da aplicação.

### SRP - *Single Responsibility Principle*

Cada componente deve ter uma única responsabilidade. Por exemplo, um componente para botão só deve se preocupar com o botão. Um formulário deve ser um componente separado.
