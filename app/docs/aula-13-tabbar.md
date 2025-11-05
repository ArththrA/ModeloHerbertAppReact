# Aula 13 - TabBar e Consultas no Firestore

## Objetivo da Aula
Nesta aula vamos aprender como criar navegação por TabBar e como fazer consultas no Firestore para popular componentes da interface.


## TabBar e Navegação



### Estrutura do TabBar

```javascript
// components/TabBar.js
import { useNavigation } from '@react-navigation/native';

const TabBar = () => {
    const navigation = useNavigation();

    const handleAddTransaction = () => {
        navigation.navigate('AddTransaction');
    };

    return (
        <View style={styles.tabBar}>
            <TouchableOpacity>
                <Text style={styles.tabItem}>H</Text> {/* Home */}
            </TouchableOpacity>
            <TouchableOpacity>
                <Text style={styles.tabItem}>R</Text> {/* Relatórios */}
            </TouchableOpacity>
            <TouchableOpacity onPress={handleAddTransaction}>
                <Text style={[styles.tabItem, styles.addButton]}>+</Text> {/* Adicionar */}
            </TouchableOpacity>
            <TouchableOpacity>
                <Text style={styles.tabItem}>A</Text> {/* Alertas */}
            </TouchableOpacity>
            <TouchableOpacity>
                <Text style={styles.tabItem}>E</Text> {/* Configurações */}
            </TouchableOpacity>
        </View>
    );
};
```



**Hook useNavigation:**
- Permite acessar o objeto de navegação em qualquer componente


**Função navigation.navigate():**
- Navega para uma tela específica
- Recebe o nome da tela como parâmetro
- A tela deve estar registrada no Stack Navigator



---

## Tela AddTransaction - Estrutura e Estados

###  Estados Principais

```javascript
const AddTransaction = ({ navigation }) => {
  // Estados para dados do formulário
  const [isIncome, setIsIncome] = useState(false);
  const [amount, setAmount] = useState('');
  const [description, setDescription] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('');
  
  // Estados para dados externos (Firebase)
  const [categories, setCategories] = useState([]);
  const [loading, setLoading] = useState(false);
  
  // Context para dados do usuário
  const { user } = useAuth();
};
```

###  Explicação dos Estados:

**Estados de formulário:**
- `isIncome`: boolean para receita/despesa
- `amount`: string com o valor digitado
- `description`: string com descrição opcional
- `selectedCategory`: ID da categoria selecionada

**Estados para dados externos:**
- `categories`: array com categorias do Firebase
- `loading`: boolean para mostrar carregamento

---

## useEffect - Ciclo de Vida

### O que é useEffect?

O `useEffect` é um Hook que permite executar efeitos colaterais em componentes funcionais. É equivalente aos métodos `componentDidMount`, `componentDidUpdate` e `componentWillUnmount` das classes.

### Quando é executado?

```javascript
useEffect(() => {
    loadHouseData();
}, []); // Array vazio = executa apenas uma vez após a montagem
```

**Momentos de execução:**

1. **Após a renderização inicial** (componentDidMount)
2. **Após atualizações** (componentDidUpdate) - se houver dependências
3. **Antes da desmontagem** (componentWillUnmount) - com cleanup function

### 3.3. Diferentes formas de usar useEffect:

```javascript
// 1. Executa sempre após cada renderização
useEffect(() => {
    console.log('Executa sempre');
});

// 2. Executa apenas uma vez (na montagem)
useEffect(() => {
    console.log('Executa uma vez');
}, []);

// 3. Executa quando dependências mudam
useEffect(() => {
    console.log('Executa quando user muda');
}, [user]);


```

---

## Consultas no Firestore

### Estrutura da Consulta

```javascript
const loadHouseData = async () => {
    try {
        setLoading(true);
        
        // 1. Criar a query com filtro
        const categoriesQuery = query(
            collection(db, 'categories'),           // Coleção
            where('houseId', '==', user.houseId)    // Filtro
        );

        // 2. Executar a consulta
        const categoriesSnapshot = await getDocs(categoriesQuery);
        
        // 3. Processar os resultados
        const categoriesData = categoriesSnapshot.docs.map(doc => ({
            id: doc.id,
            ...doc.data()
        }));

        // 4. Atualizar o estado
        setCategories(categoriesData);

    } catch (error) {
        console.error('Erro:', error);
        Alert.alert('Erro', 'Não foi possível carregar os dados.');
    } finally {
        setLoading(false);
    }
};
```

###  Explicação :

**1. Função `query()`:**
- Cria uma consulta para filtrar documentos
- Primeiro parâmetro: referência da coleção
- Demais parâmetros: filtros e ordenações

**2. Função `collection()`:**
- Cria referência para uma coleção
- Parâmetros: (db, 'nome-da-coleção')

**3. Função `where()`:**
- Adiciona filtro à consulta
- Parâmetros: ('campo', 'operador', 'valor')
- Operadores: '==', '!=', '<', '<=', '>', '>=', 'in', 'array-contains'

**4. Função `getDocs()`:**
- Executa a consulta e retorna os documentos
- Retorna um QuerySnapshot
- É uma função assíncrona (precisa de await)

### Processamento dos Dados:

```javascript
// ERRO COMUM - QuerySnapshot não tem .data()
const data = categoriesSnapshot.data(); // Não funciona!

// CORRETO - Acessar docs e fazer map
const categoriesData = categoriesSnapshot.docs.map(doc => ({
    id: doc.id,        // ID do documento
    ...doc.data()      // Dados do documento
}));
```

**Por que usar .map()?**
- `categoriesSnapshot.docs` é um array de DocumentSnapshot
- Cada DocumentSnapshot tem métodos `.id` e `.data()`
- O `.map()` transforma cada documento em um objeto JavaScript



---

## Populando o Picker

###  Como funciona o Picker:

```javascript
<Picker
    selectedValue={selectedCategory}                    // Valor selecionado
    onValueChange={(itemValue) => setSelectedCategory(itemValue)} // Callback
    style={styles.picker}
>
    <Picker.Item label="Selecione uma categoria" value="" />
    {categories.map((category) => (
        <Picker.Item
            key={category.id}
            label={category.name}        // Texto mostrado
            value={category.id}          // Valor interno
        />
    ))}
</Picker>
```

###  Fluxo de Dados:

1. **useEffect executa** → chama `loadHouseData()`
2. **loadHouseData()** → faz consulta no Firestore
3. **Dados retornados** → `setCategories(categoriesData)`
4. **Estado atualizado** → componente re-renderiza
5. **Picker atualizado** → mostra as categorias carregadas

