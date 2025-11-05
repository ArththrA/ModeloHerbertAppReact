# Aula 14 - FlatList e Gerenciamento de Categorias

## Objetivo da Aula
Implementar um sistema de categorias utilizando FlatList para exibição de dados dinâmicos e Context API para gerenciamento de estado global, integrando com Firebase Firestore para persistência de dados.

## 1. Salvando Categorias com Context de HouseId

### 1.1 Estrutura do Context
O sistema utiliza o Context API para acessar informações da casa do usuário logado:

```javascript
const { user, userHouse, logout } = useAuth();
```

- `user`: contém dados do usuário autenticado
- `userHouse`: contém informações da casa associada ao usuário
- `userHouse.id`: identificador único da casa usado para associar categorias

### 1.2 Processo de Salvamento

#### Passo 1: Validação Inicial
```javascript
const handleSave = async () => {
  if (!categoryName.trim() || !userHouse?.id) return;
```
- Verifica se o nome da categoria não está vazio
- Confirma se existe um houseId disponível no context

#### Passo 2: Estrutura dos Dados
```javascript
const categoryData = {
  name: categoryName.trim(),
  houseId: userHouse.id,
  createdAt: new Date()
};
```
- `name`: nome da categoria inserido pelo usuário
- `houseId`: identificador da casa obtido do context
- `createdAt`: timestamp de criação

#### Passo 3: Salvamento no Firebase
```javascript
const docRef = await addDoc(collection(db, 'categories'), categoryData);
```

**Diferenças entre addDoc e setDoc:**

#### addDoc
- **ID automático**: Firebase gera automaticamente um ID único
- **Sempre cria**: Sempre adiciona um novo documento
- **Uso típico**: Quando você não se importa com o ID específico
- **Sintaxe**: `addDoc(collection(db, 'categories'), data)`

#### setDoc
- **ID manual**: Você define o ID do documento
- **Pode substituir**: Se o documento existir, ele é sobrescrito
- **Uso típico**: Quando você quer controlar o ID ou atualizar documento específico
- **Sintaxe**: `setDoc(doc(db, 'categories', 'meuId'), data)`

**Exemplo setDoc:**
```javascript
// Com ID personalizado
await setDoc(doc(db, 'categories', 'categoria-casa'), categoryData);

// Com merge (atualiza campos sem sobrescrever tudo)
await setDoc(doc(db, 'categories', 'categoria-casa'), categoryData, { merge: true });
```

**Para categorias**, `addDoc` é mais apropriado pois:
- Não precisamos de IDs específicos
- Queremos sempre criar novos documentos
- Firebase garante IDs únicos automaticamente
- Utiliza `addDoc` para criar novo documento na coleção 'categories'
- Firebase gera automaticamente um ID único para o documento
- Retorna referência do documento criado

#### Passo 4: Atualização do Estado Local
```javascript
const newCategory = {
  id: docRef.id,
  ...categoryData
};

setCategories(prev => [...prev, newCategory]);
setCategoryName('');
```
- Cria objeto completo com ID gerado pelo Firebase
- Adiciona nova categoria ao estado local sem recarregar da base de dados
- Limpa o campo de entrada para próxima categoria

## 2. Como Funciona a Lista: FlatList

### 2.1 Conceito do FlatList
O FlatList é um componente otimizado do React Native para renderizar listas de dados:

```javascript
<FlatList
  data={categories}
  renderItem={renderCategoryItem}
  keyExtractor={(item) => item.id}
  scrollEnabled={false}
/>
```

### 2.2 Propriedades Essenciais

#### data
- Array de objetos que será renderizado
- No caso: `categories` (estado que contém todas as categorias)

#### renderItem
- Função que define como cada item será exibido
- Recebe um objeto `{item, index}` como parâmetro

#### keyExtractor
- Função que retorna uma chave única para cada item
- Usado pelo React para otimizar renderização
- No caso: `item.id` (ID único do Firebase)

#### scrollEnabled
- Controla se a lista pode ser rolada
- `false`: desabilita scroll interno (usa ScrollView principal)

### 2.3 Função renderItem
```javascript
const renderCategoryItem = ({ item }) => (
  <View style={styles.categoryItem}>
    <Text style={styles.categoryName}>{item.name}</Text>
  </View>
);
```
- Recebe cada categoria individual
- Retorna JSX que define a aparência do item
- Reutilizada automaticamente para todos os itens

## 3. Reatividade: FlatList e Atualizações de Estado

### 3.1 Conceito de Reatividade
O FlatList é automaticamente atualizado quando o estado `categories` é modificado devido ao sistema de reatividade do React.

### 3.2 Fluxo de Atualização

#### Estado Inicial
```javascript
const [categories, setCategories] = useState([]);
```
- Estado vazio inicialmente
- FlatList renderiza lista vazia

#### Carregamento de Dados
```javascript
useEffect(() => {
  loadCategories();
}, []);
```
- Executa uma vez quando componente é montado
- Carrega categorias do Firebase
- Atualiza estado com `setCategories(categoriesData)`
- FlatList re-renderiza automaticamente com novos dados

#### Adição de Nova Categoria
```javascript
setCategories(prev => [...prev, newCategory]);
```
- Cria novo array com categoria adicional
- React detecta mudança no estado
- FlatList re-renderiza incluindo novo item
- Não requer recarga manual da lista



#### IMPORTANTE
```javascript
// Correto: cria novo array
setCategories(prev => [...prev, newCategory]);

// Incorreto: modifica array existente
// categories.push(newCategory); // React não detecta mudança
```


### 3.4 Ciclo Completo de Atualização

1. **Usuário digita** nome da categoria
2. **Clica em Salvar** → `handleSave()` executado
3. **Dados salvos** no Firebase via `addDoc()`
4. **Estado local atualizado** com `setCategories()`
5. **React detecta** mudança no estado `categories`
6. **FlatList re-renderiza** automaticamente
7. **Nova categoria aparece** na lista instantaneamente

