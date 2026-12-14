
# Aplicações Móveis

## Laboratório 3 - Parte 2

## Jetpack Compose, Navigação & MVVM

---

### Objectivos

Neste laboratório, vamos explorar o desenvolvimento Android usando o **Jetpack Compose** para UI, **Jetpack Navigation** para o fluxo da aplicação, e **MVVM (Model-View-ViewModel)** para a arquitectura da aplicação.

* Construir interfaces de utilizador usando o Jetpack Compose, incluíndo entrada de texto, botões e apresentação de texto reactivo.
* Criar uma lógica interactiva de UI para gestão de estado **remember** e **mutableStateOf**.
* Implementar navegação básica da aplicação usando **Jetpack Navigation Compose** com múltiplas composição de telas e passagem de argumentos.
* Entender e aplicar o padrão arquitectural MVVM em aplicações Android usando ViewModel, estado, e separação de interesse.
* Desenvolver uma aplicação de **Gestão de Tarefas** funcional baseada em MVVM, demostrar a actualização interactiva da UI de um estado ViewModel.
* Reforçar o pensamento baseado em composição para composição de layout e separação da lógica em desenvolvimento Android moderno.

---

## Exercício 1 – Introdução ao Jetpack Compose

Objectivo: aprender o básico do Jetpack Compose pela construção da UI de uma calculadora simples.

![ex1](./img/ex1.png)

Tarefas:

Criar uma UI com:

* Dois componentes **TextField** para entrada dos números A e B.
* Quatro botões com etiqueta +, −, ×, e ÷ para realizar as operações.
* Uma composição **Text** para apresentar o resultado.
* Usar **remember** e **mutableStateOf** para rastrear:
  (1) os valores de entrada,
  (2) a operação seleccionada e
  (3) o cálculo do resultado.

Garantir as propriedades de validação de entrada (por exemplo, evitar divisão por zero, gerir entrada vazia).

Exemplo de dica de Layout:

```kotlin

var a by remember { mutableStateOf("") }
var b by remember { mutableStateOf("") }
var result by remember { mutableStateOf("") }

TextField(value = a, onValueChange = { a = it }, label = { Text("Value A") })
TextField(value = b, onValueChange = { b = it }, label = { Text("Value B") })

Row {
    Button(onClick = { result = (a.toDoubleOrNull() ?: 0.0 + b.toDoubleOrNull() ?: 0.0).toString() }) {
        Text("+")
    }
    // similarmente para -, ×, ÷
}

Text("Result: $result")

```

---

## Exercício 2 - Navegação com Jetpack Compose

Criar uma aplicação Android com múltiplos telas que implementa o componente **Navigation** do Jetpack Compose, para gerir a navegação entre telas, controlar a pilha de navegação e transmitir dados entre destinos.

![ex2](./img/ex2.png)

### Requisitos

1 - Crie um novo projecto Android com o modelo **Empty Compose Activity**.

2 - Adicione as seguintes dependências ao seu ficheiro build.gradle ao nível da aplicação:

```kotlin
  val navVersion = "2.9.8"

  // Jetpack Compose integration
  implementation("androidx.navigation:navigation-compose:$navVersion")

  // Views/Fragments integration
  implementation("androidx.navigation:navigation-fragment:$navVersion")
  implementation("androidx.navigation:navigation-ui:$navVersion")

  // Material UI Extended Icons
  implementation("androidx.compose.material:material-icons-extended")
```

3 - Crie actividades (Composible)

### Tarefa de Casa

* Apresentar uma mensagem de boas-vindas e o título da aplicação.
* Apresentar uma lista com, pelo menos, 5 itens (por exemplo, produtos, artigos ou tarefas).
* Cada item deve conter: um título, uma breve descrição e um ID (para passar à actividade de detalhes).
* Incluir um botão de definições na barra superior da aplicação.

### Detalhe da Actividade

* Apresentar informações detalhadas sobre um item selecionado.
* Obter e mostrar o ID do item transmitido como parâmetro de navegação.
* Mostrar informações adicionais sobre o item (nome, descrição, etc.).
* Incluir um botão "Voltar" para regressar à actividade inicial.

### Actividade de Definições

* Apresentar, pelo menos, 3 definições configuráveis ​​(por exemplo, tema, notificações, idioma).
* Implementar interruptores de alternância (toggle switches) ou botões de opção (radio buttons) para as definições.
* Incluir um botão "Guardar" que simule o armazenamento das definições.

4 - Configuração da Navegação

Crie uma NavHost e defina rotas.

Crie um novo ficheiro Kotlin chamado **Navigation.kt** para gerir a navegação
Defina uma **sealed class** para as rotas de navegação e os argumentos:

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Detail : Screen("detail/{itemId}") {
        fun createRoute(itemId: Int) = "detail/$itemId"
    }
    object Settings : Screen("settings")
}
```

Configure o NavHost na sua MainActivity:

```kotlin
@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = Screen.Home.route
    ) {
        composable(Screen.Home.route) {
            HomeScreen(
                onItemClick = { itemId ->
                    navController.navigate(Screen.Detail.createRoute(itemId))
                },
                onSettingsClick = {
                    navController.navigate(Screen.Settings.route)
                }
            )
        }
        
        composable(
            route = Screen.Detail.route,
            arguments = listOf(navArgument("itemId") { type = NavType.IntType })
        ) { backStackEntry ->
            val itemId = backStackEntry.arguments?.getInt("itemId") ?: -1
            DetailScreen(
                itemId = itemId,
                onBackClick = {
                    navController.popBackStack()
                }
            )
        }
        
        composable(Screen.Settings.route) {
            SettingsScreen(
                onBackClick = {
                    navController.popBackStack()
                },
                onSaveClick = {
                    // Navigate back to home after saving
                    navController.navigate(Screen.Home.route) {
                        popUpTo(Screen.Home.route) { inclusive = true }
                    }
                }
            )
        }
    }
}
```

Implemente navegação em **MainActivity**

Actualize sua **MainActivity** para usar configuração de navegação:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            YourAppTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    AppNavigation()
                }
            }
        }
    }
}
```

Actualize os Composables Screen para gerir a Navegação.

Modifique o seu HomeScreen para incluir callbacks de navegação:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeScreen(
    onItemClick: (Int) -> Unit,
    onSettingsClick: () -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("My App") },
                actions = {
                    IconButton(onClick = onSettingsClick) {
                        Icon(
                            imageVector = Icons.Default.Settings,
                            contentDescription = "Settings"
                        )
                    }
                }
            )
        }
    ) { paddingValues ->
        // Your home screen content
        // When an item is clicked, call onItemClick(itemId)
    }
}
```

Actualize DetailScreen para incluir parâmetros de navegação:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DetailScreen(
    itemId: Int,
    onBackClick: () -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Item Details") },
                navigationIcon = {
                    IconButton(onClick = onBackClick) {
                        Icon(
                            imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                }
            )
        }
    ) { paddingValues ->
        // Display item details using the itemId
    }
}
```

Actualize SettingsScreen com callbacks de navegação:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SettingsScreen(
    onBackClick: () -> Unit,
    onSaveClick: () -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Settings") },
                navigationIcon = {
                    IconButton(onClick = onBackClick) {
                        Icon(
                            imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                            contentDescription = "Back"
                        )
                    }
                }
            )
        },
        bottomBar = {
            Button(
                onClick = onSaveClick,
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp)
            ) {
                Text("Save Settings")
            }
        }
    ) { paddingValues ->
        // Your settings UI
    }
}
```

Pontos importantes a implementar:

Certifique-se de que importa as dependências de navegação necessárias:

```kotlin
import androidx.navigation.NavController
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
```

Lembre-se de tratar correctamente o premir do botão de retrocesso (back) para uma melhor experiência do utilizador:

```kotlin

// Handle system back button
BackHandler {
    // Custom back navigation logic if needed
    navController.popBackStack()
}
```

Para padrões de navegação avançados, considere adicionar:

* Suporte para **deep linking**.
* Transições animadas entre telas.
* Transições de elementos partilhados, se adequado.

Teste a navegação de forma exaustiva:

* Certifique-se de que a pilha de retrocesso (*back stack*) se comporta correctamente.
* Teste a passagem de diferentes valores de parâmetros.
* Verifique se os argumentos são recebidos correctamente.

---

## Exercício 3 - MVVM

Neste exercício, pretende-se criar uma aplicação de notas simples utilizando o padrão arquitectural MVVM (Model-View-ViewModel) com o Jetpack Compose. Este exercício ajudá-lo-á a compreender como separar correctamente as responsabilidades em aplicações Android, utilizando uma interface de utilizador declarativa e moderna com o Compose.

### O Padrão Arquitectural MVVM

MVVM significa Model-View-ViewModel e é um padrão arquitectural que permite a separação do desenvolvimento da interface gráfica do utilizador da lógica de negócio e dos dados da aplicação.

![Padrão Arquitectural MVVM]([https://](https://developer.android.com/topic/libraries/architecture/images/final-architecture.png))

* **Model**: Representa os dados e a lógica de negócio da aplicação.
* **View**: Apresenta a interface de utilizador e observa o ViewModel.
* **ViewModel**: Actua como uma ponte entre o Model e a View, tratando os dados e a lógica relacionados com a interface de utilizador.

### Estrutura do Projecto

```

com.joaojdacosta.notesapp/
├── data/
│   ├── model/
│   │   └── Note.kt
│   └── repository/
│       └── NoteRepository.kt
├── ui/
│   ├── components/
│   │   ├── NoteItem.kt
│   │   └── NoteInput.kt
│   ├── screens/
│   │   └── NotesScreen.kt
│   └── theme/
│       └── Theme.kt
└── viewmodel/
    └── NotesViewModel.kt

```

### Parte 1: Configuração do Projecto

* Passo 1: Criar um novo projecto Android.
* Passo 2: Adicionar as dependências necessárias.
  
Abra o ficheiro `build.gradle` ao nível da aplicação e adicione as seguintes dependências:

```kotlin

dependencies {
    val lifecycleVersion = "2.10.0"
    val archVersion = "2.2.0"

    // ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:$lifecycleVersion")
    // ViewModel utilities for Compose
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:$lifecycleVersion")
    // LiveData
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:$lifecycleVersion")
    // Lifecycles only (without ViewModel or LiveData)
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:$lifecycleVersion")
    // Lifecycle utilities for Compose
    implementation("androidx.lifecycle:lifecycle-runtime-compose:$lifecycleVersion")

    // Saved state module for ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-savedstate:$lifecycleVersion")

    // alternately - if using Java8, use the following instead of lifecycle-compiler
    implementation("androidx.lifecycle:lifecycle-common-java8:$lifecycleVersion")

    // optional - helpers for implementing LifecycleOwner in a Service
    implementation("androidx.lifecycle:lifecycle-service:$lifecycleVersion")

    // optional - ProcessLifecycleOwner provides a lifecycle for the whole application process
    implementation("androidx.lifecycle:lifecycle-process:$lifecycleVersion")

    // optional - ReactiveStreams support for LiveData
    implementation("androidx.lifecycle:lifecycle-reactivestreams-ktx:$lifecycleVersion")

    // optional - Test helpers for LiveData
    testImplementation("androidx.arch.core:core-testing:$archVersion")

    // optional - Test helpers for Lifecycle runtime
    testImplementation ("androidx.lifecycle:lifecycle-runtime-testing:$lifecycleVersion")

    // Material UI Extended Icons
    implementation("androidx.compose.material:material-icons-extended")
    ...

    
}

```



### Parte 2: Criação da camada Model

* Passo 1: Defina a classe de dado **Note**. Crie um novo ficheiro `Note.kt` no pacote `data/model` :

```kotlin
package pt.ist.cmu.notesapp.data.model

import java.util.Date
import java.util.UUID

data class Note(
    val id: String = UUID.randomUUID().toString(),
    val title: String,
    val content: String,
    val timestamp: Date = Date()
)
```

* Passo 2: Criar um Repository. Crie um novo ficheiro `NoteRepository.kt` no pacote `data/repository` :

```kotlin
package pt.ist.cmu.notesapp.data.repository

import pt.ist.cmu.notesapp.data.model.Note
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update

class NoteRepository {
    private val _notes = MutableStateFlow<List<Note>>(emptyList())
    val notes: Flow<List<Note>> = _notes.asStateFlow()

    fun addNote(note: Note) {
        _notes.update { currentNotes ->
            currentNotes + note
        }
    }

    fun deleteNote(noteId: String) {
        _notes.update { currentNotes ->
            currentNotes.filter { it.id != noteId }
        }
    }
}
```

### Parte 3: Criação do ViewModel

Crie um novo ficheiro `NotesViewModel.kt` no pacote viewmodel:

```kotlin
package pt.ist.cmu.notesapp.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import pt.ist.cmu.notesapp.data.model.Note
import pt.ist.cmu.notesapp.data.repository.NoteRepository
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.flow.update

class NotesViewModel(
    private val repository: NoteRepository = NoteRepository()
) : ViewModel() {

    val notes: StateFlow<List<Note>> = repository.notes
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = emptyList()
        )

    private val _noteTitle = MutableStateFlow("")
    val noteTitle: StateFlow<String> = _noteTitle.asStateFlow()

    private val _noteContent = MutableStateFlow("")
    val noteContent: StateFlow<String> = _noteContent.asStateFlow()

    fun updateNoteTitle(title: String) {
        _noteTitle.update { title }
    }

    fun updateNoteContent(content: String) {
        _noteContent.update { content }
    }

    fun saveNote() {
        if (_noteTitle.value.isBlank() && _noteContent.value.isBlank()) {
            return
        }
        
        val newNote = Note(
            title = _noteTitle.value,
            content = _noteContent.value
        )
        
        repository.addNote(newNote)
        
        // Clear the input fields
        _noteTitle.update { "" }
        _noteContent.update { "" }
    }

    fun deleteNote(noteId: String) {
        repository.deleteNote(noteId)
    }
}
```

### Parte 4: Criação da camada de UI com Jetpack Compose

* Passo 1: Criar um componente Note Item. Crie um novo ficheiro `NoteItem.kt` no pacote `ui/components` :
  
```kotlin
package pt.ist.cmu.notesapp.ui.components

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material3.Card
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import pt.ist.cmu.notesapp.data.model.Note
import java.text.SimpleDateFormat
import java.util.Locale

@Composable
fun NoteItem(
    note: Note,
    onDeleteClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Card(
        modifier = modifier
            .fillMaxWidth()
            .padding(8.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            verticalAlignment = Alignment.Top
        ) {
            Column(
                modifier = Modifier
                    .weight(1f)
            ) {
                Text(
                    text = note.title,
                    style = MaterialTheme.typography.titleMedium,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis
                )
                Spacer(modifier = Modifier.height(4.dp))
                Text(
                    text = note.content,
                    style = MaterialTheme.typography.bodyMedium,
                    maxLines = 3,
                    overflow = TextOverflow.Ellipsis
                )
                Spacer(modifier = Modifier.height(8.dp))
                
                val formattedDate = SimpleDateFormat("MMM dd, yyyy HH:mm", Locale.getDefault())
                    .format(note.timestamp)
                
                Text(
                    text = formattedDate,
                    style = MaterialTheme.typography.bodySmall
                )
            }
            
            Spacer(modifier = Modifier.width(8.dp))
            
            IconButton(onClick = onDeleteClick) {
                Icon(
                    imageVector = Icons.Default.Delete,
                    contentDescription = "Delete Note"
                )
            }
        }
    }
}
```

* Passo 2: Criar um componente Note Input. Crie um novo ficheiro `NoteInput.kt` no pacote `ui/components` :

```kotlin
package pt.ist.cmu.notesapp.ui.components

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material3.Button
import androidx.compose.material3.Icon
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun NoteInput(
    title: String,
    onTitleChange: (String) -> Unit,
    content: String,
    onContentChange: (String) -> Unit,
    onSaveClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(16.dp),
        horizontalAlignment = Alignment.End
    ) {
        OutlinedTextField(
            value = title,
            onValueChange = onTitleChange,
            label = { Text("Title") },
            modifier = Modifier.fillMaxWidth()
        )
        
        OutlinedTextField(
            value = content,
            onValueChange = onContentChange,
            label = { Text("Note") },
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp),
            minLines = 3
        )
        
        Button(
            onClick = onSaveClick,
            modifier = Modifier.padding(top = 16.dp)
        ) {
            Icon(
                imageVector = Icons.Default.Add,
                contentDescription = null
            )
            Text(
                text = "Add Note",
                modifier = Modifier.padding(start = 4.dp)
            )
        }
    }
}
```

* Passo 3: Criar a tela das notas. Crie um novo ficheiro `NotesScreen.kt` no pacote `ui/screens`:


```kotlin

package pt.ist.cmu.notesapp.ui.screens

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.material3.TopAppBarDefaults
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.viewmodel.compose.viewModel
import pt.ist.cmu.notesapp.ui.components.NoteInput
import pt.ist.cmu.notesapp.ui.components.NoteItem
import pt.ist.cmu.notesapp.viewmodel.NotesViewModel

@Composable
fun NotesScreen(
    viewModel: NotesViewModel = viewModel()
) {
    val notes by viewModel.notes.collectAsState()
    val noteTitle by viewModel.noteTitle.collectAsState()
    val noteContent by viewModel.noteContent.collectAsState()

    Scaffold{ paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            NoteInput(
                title = noteTitle,
                onTitleChange = viewModel::updateNoteTitle,
                content = noteContent,
                onContentChange = viewModel::updateNoteContent,
                onSaveClick = viewModel::saveNote
            )
            
            HorizontalDivider(modifier = Modifier.padding(horizontal = 16.dp))
            
            LazyColumn(
                contentPadding = PaddingValues(vertical = 8.dp)
            ) {
                items(
                    items = notes,
                    key = { it.id }
                ) { note ->
                    NoteItem(
                        note = note,
                        onDeleteClick = { viewModel.deleteNote(note.id) }
                    )
                }
            }
        }
    }
}

```

* Passo 4: Actualizar o ficheiro `MainActivity.kt` para usar o seu `NotesScreen`:

```kotlin
package pt.ist.cmu.notesapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import pt.ist.cmu.notesapp.ui.screens.NotesScreen
import pt.ist.cmu.notesapp.ui.theme.NotesAppTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            NotesAppTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    NotesScreen()
                }
            }
        }
    }
}
```

## Entendimento da Implementação do MVVM

### Camada do Model

A classe de dados **Note** representa o modelo de dados.
O **NoteRepository** gere as operações de dados.

### Camada da ViewModel

O **NotesViewModel** gere a lógica da interface de utilizador e o estado.
Comunica com o repositório para realizar operações sobre os dados.
Disponibiliza fluxos de estado para a interface de utilizador observar.

### Camada da View

Os componentes de interface do Jetpack Compose apresentam os dados.
A interface observa o estado do **ViewModel** e actualiza-se em conformidade.
As interações do utilizador são encaminhadas para o **ViewModel**.
