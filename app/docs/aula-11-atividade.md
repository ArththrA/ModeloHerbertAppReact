#  Atividade 11 - Implementando Context na Tela HouseSelection

## Objetivo
Implementar o uso do **AuthContext** na tela `HouseSelection.js` para substituir o uso direto do Firebase Auth e manter a consistência do estado global da aplicação.

## Problema Atual
Atualmente, a tela `HouseSelection.js` está usando:
```javascript
const user = auth.currentUser; //  ERRADO: Acesso direto ao Firebase
```
Isso cria inconsistência porque:
- A tela usa dados diretamente do Firebase
- Não atualiza o estado global do Context
- A tela Home pode não ter os dados atualizados do usuário

##  O que você precisa fazer

### Passo 1: Importar o Hook do Context
Adicione a importação do hook `useAuth` no início do arquivo:

```javascript
// Adicione esta linha junto com as outras importações
import { useAuth } from '../../contexts/AuthContext';
```

### Passo 2: Substituir auth.currentUser
Encontre esta linha no código:
```javascript
const user = auth.currentUser;
```

Substitua por:
```javascript
const { user } = useAuth();
```

### Passo 3: Atualizar o Context após criar/entrar na casa
Adicione a função `login` do Context:
```javascript
const { user, login } = useAuth();
```

### Passo 4: Atualizar o estado global nas funções
Nas funções `handleCreateHouse` e `handleJoinHouse`, depois de atualizar o Firestore, você precisa atualizar o Context.

#### Na função handleCreateHouse:
Encontre o local onde você faz:
```javascript
await updateDoc(doc(db, 'users', user.uid), {
  houseId: houseId,
});
```

**Depois** desta linha, adicione:
```javascript
// Atualiza o Context com os novos dados do usuário
const updatedUser = {
  ...user,
  houseId: houseId
};
login(updatedUser);
```

#### Na função handleJoinHouse:
Faça a mesma coisa - depois de atualizar o documento do usuário no Firestore, adicione:
```javascript
// Atualiza o Context com os novos dados do usuário
const updatedUser = {
  ...user,
  houseId: houseId
};
login(updatedUser);
```

## Como testar sua implementação

1. **Console.log para debug**: Adicione no início da função um console.log para ver os dados do Context:
```javascript
console.log('Dados do Context:', { user });
```

2. **Teste o fluxo completo**:
   - Faça login
   - Vá para HouseSelection
   - Crie uma casa OU entre em uma casa existente
   - Verifique se a Home mostra os dados atualizados

3. **Verifique no console**: Os dados do usuário devem incluir o `houseId` após criar/entrar na casa.

## Critérios de Avaliação

Sua implementação estará correta quando:

- [ ] **Importação correta**: Hook `useAuth` importado
- [ ] **Substituição do Firebase**: `auth.currentUser` substituído por `useAuth()`
- [ ] **Atualização do Context**: Estado global atualizado após criar/entrar na casa
- [ ] **Navegação funcionando**: Redirecionamento para Home funciona
- [ ] **Dados consistentes**: Home mostra dados atualizados do usuário

## Dicas Importantes

### Ordem das operações
```javascript
// 1. Primeiro: Atualiza o Firestore
await updateDoc(doc(db, 'users', user.uid), {
  houseId: houseId,
});

// 2. Depois: Atualiza o Context
const updatedUser = { ...user, houseId: houseId };
login(updatedUser);

// 3. Por último: Navega para a próxima tela
navigation.reset({
  index: 0,
  routes: [{ name: 'Home' }],
});
```

###  Por que esta ordem?
- **Firestore primeiro**: Garante que os dados estão salvos no banco
- **Context depois**: Atualiza o estado global da aplicação
- **Navegação por último**: Garante que tudo está atualizado antes de mudar de tela

