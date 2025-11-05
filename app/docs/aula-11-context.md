# Aula 11: Introdução ao Context API

## Objetivo da Aula

Entender os conceitos básicos do **Context API** do React e como utilizá-lo para compartilhar dados entre componentes sem prop drilling.

## Conceitos Fundamentais

### 1. **O que é Context API?**

O Context API é uma funcionalidade do React que permite compartilhar dados entre componentes sem a necessidade de passar props manualmente através de cada nível da árvore de componentes.

### 2. **Principais Conceitos:**

- **Context**: O "recipiente" que armazena os dados
- **Provider**: Componente que fornece os dados para seus filhos
- **Consumer/Hook**: Forma de acessar os dados do contexto

### 3. **Quando Usar Context?**

-  Dados que precisam ser acessados por muitos componentes
-  Estados globais da aplicação (usuário logado, tema, idioma)
-  Evitar prop drilling (passar props por muitos níveis)

### 4. **Prop drilling**

**Prop drilling** é o padrão (indesejado) de ter que **passar dados por muitos níveis de componentes via props** apenas para que um componente bem lá no fundo da árvore possa usá-los. O problema aparece quando dados "globais" (ex.: usuário autenticado, tema, idioma) precisam atravessar vários componentes intermediários que **não usam** esses dados — eles só "carregam" as props adiante.

#### Exemplo: Com prop drilling

```jsx
// App.jsx
function ProfileHeader({ user }) {
  return <Text>Olá, {user.name}</Text>;
}

function HomeScreen({ user }) {
  return (
    <View>
      {/* HomeScreen nem usa 'user' aqui, só repassa para um filho */}
      <ProfileHeader user={user} />
    </View>
  );
}

export default function App() {
  const [user] = useState({ id: 1, name: 'Herbert' });
  return <HomeScreen user={user} />; // vai repassando, repassando…
}
```

#### Exemplo: Sem prop drilling (Context)

```jsx
// auth-context.js
import React, { createContext, useContext, useState } from 'react';
const AuthContext = createContext(null);
export const useAuth = () => useContext(AuthContext);

export function AuthProvider({ children }) {
  const [user] = useState({ id: 1, name: 'Herbert' });
  return <AuthContext.Provider value={{ user }}>{children}</AuthContext.Provider>;
}

// App.jsx
function ProfileHeader() {
  const { user } = useAuth();         // lê direto da fonte
  return <Text>Olá, {user.name}</Text>;
}

function HomeScreen() {
  return (
    <View>
      <ProfileHeader />
    </View>
  );
}

export default function App() {
  return (
    <AuthProvider>
      <HomeScreen />
    </AuthProvider>
  );
}
```

### 5. **O que é Context**

**Context** é um mecanismo do React para **compartilhar dados "globais"** (ex.: usuário autenticado, tema, idioma) com qualquer componente da árvore **sem precisar passar props manualmente por todos os níveis**. Você cria uma "fonte" de dados (`createContext`), envolve sua árvore com um **Provider** que entrega um `value`, e consome esse valor onde precisar com `useContext`.

#### Como o Context resolve:

* **`createContext`** define uma "fonte" de dados compartilhada.
* **`Provider`** disponibiliza o valor para todos os descendentes.
* **`useContext`** permite que qualquer componente **consuma** o valor **sem precisar de props intermediárias**.

#### Boas práticas:

* **Centralize apenas o que é realmente global** (ex.: `user`, `isAuthenticated`, `signIn/signOut`).
* **Mantenha APIs do contexto simples** (ações claras como `login`, `logout`).
* **Use hooks personalizados** para facilitar o consumo e adicionar validações.

##  Implementação Básica


### 1) `createContext` - Criando a fonte de dados

```javascript
// contexts/AuthContext.js
import React, { createContext, useContext, useState } from 'react';

// Cria o contexto que vai carregar estado e ações de autenticação
const AuthContext = createContext({});
```

### 2) `useAuth` - Hook personalizado para consumo

```javascript
// Hook personalizado que facilita o acesso e adiciona validação
export const useAuth = () => {
  const context = useContext(AuthContext);
  
  // Valida se está sendo usado dentro do Provider
  if (!context) {
    throw new Error('useAuth deve ser usado dentro de um AuthProvider');
  }
  
  return context;
};
```

### 3) `AuthProvider` - Componente que fornece os dados

```javascript
// Provider que envolve a aplicação e fornece os dados
export const AuthProvider = ({ children }) => {
  // Estados que serão compartilhados
  const [user, setUser] = useState(null);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  
  // Funções que serão compartilhadas
  const login = (userData) => {
    console.log('Login realizado:', userData);
    setUser(userData);
    setIsAuthenticated(true);
  };
  
  const logout = () => {
    console.log('Logout realizado');
    setUser(null);
    setIsAuthenticated(false);
  };
  
  // Tudo que colocamos em 'value' fica disponível para os filhos
  return (
    <AuthContext.Provider value={{ user, isAuthenticated, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};
```

### 4) Envolvendo a aplicação com o Provider

```javascript
// App.js
import { AuthProvider } from './contexts/AuthContext';

export default function App() {
  return (
    <AuthProvider>  {/* Provider envolve toda a aplicação */}
      <AppNavigator />
    </AuthProvider>
  );
}
```

### 5) Consumindo o contexto nos componentes




```javascript
// screens/Login.js
import { useAuth } from '../../contexts/AuthContext';

const Login = () => {
  const { login } = useAuth();  // Acessa a função login do contexto
  
  const handleLogin = () => {
    const userData = { name: 'João', email: 'joao@email.com' };
    login(userData);  // Chama a função do contexto
  };
};

// screens/Home.js
import { useAuth } from '../../contexts/AuthContext';

const Home = () => {
  const { user, logout } = useAuth();  // Acessa dados e funções do contexto
  
  return (
    <View>
      <Text>Bem-vindo, {user?.name}!</Text>
      <Button title="Logout" onPress={logout} />
    </View>
  );
};
```

####  **Por que usamos `useAuth()` e não acessamos o Provider diretamente?**

Esta é uma dúvida muito comum! Vamos entender a diferença:

** O que NÃO fazemos (acesso direto):**
```javascript
// ERRADO - Não podemos fazer isso
import { AuthProvider } from '../../contexts/AuthContext';

const Login = () => {
  // AuthProvider é um COMPONENTE, não possui os dados
  // Isso não funciona!
  const { login } = AuthProvider; // Undefined!
};
```

** O que fazemos (via useAuth):**
```javascript
// CORRETO - Usamos o hook
import { useAuth } from '../../contexts/AuthContext';

const Login = () => {
  const { login } = useAuth(); //  Funciona perfeitamente!
};
```

####  **Explicação:**

1. **Provider é um COMPONENTE**: 
   - `AuthProvider` é apenas um componente React que **envolve** outros componentes
   - Ele **NÃO CONTÉM** os dados diretamente
   - Ele **FORNECE** os dados através do `Context.Provider`

2. **useAuth é um HOOK**:
   - Hook que **acessa** os dados do contexto via `useContext(AuthContext)`
   - É a **ponte** entre o componente e os dados do Provider
   - Adiciona **validações** e **facilita** o uso

####  **Fluxo real dos dados:**

```
AuthProvider (componente)
    ↓ fornece via Context.Provider
AuthContext (contexto)
    ↓ acessado via useContext
useAuth() (hook personalizado)
    ↓ usado nos componentes
Login/Home/Header (componentes consumidores)
```




## Fluxo de Dados Completo

```
App.js (AuthProvider)
    ↓ (fornece contexto)
├── Login.js (useAuth) ← chama login()
├── Home.js (useAuth) ← lê user, chama logout()
└── Header.js (useAuth) ← lê user
```


## Próximos Passos (Aula 12)

Na próxima aula, vamos adicionar:
- **AsyncStorage** para persistir dados



## Recursos Adicionais

- [React Context API - Documentação Oficial](https://react.dev/learn/passing-data-deeply-with-context)
- [When to use Context](https://react.dev/learn/passing-data-deeply-with-context#before-you-use-context)
