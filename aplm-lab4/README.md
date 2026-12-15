
# Aplicações Móveis

## Laboratório 4 - Parte 2

## Armazenamento Local e Back-ends no Android

---

### Objectivos

Neste laboratório, aprenderemos sobre armazenamento local no Android e como usar *back-ends*. Especificamente:

* Como usar o Android Room para criar uma base de dados para a sua aplicação;
* Como guardar definições no DataStore;
* Como criar e guardar ficheiros.

---

## Preparação para este guia

Adiciona as seguintes dependências

```kotlin

dependencies {

    // Compose View Model
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.10.0")

    // Extended Icons
    implementation("androidx.compose.material:material-icons-extended")

    // Room
    val roomVersion = "2.8.4"
    implementation("androidx.room:room-runtime:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    implementation("androidx.room:room-paging:$roomVersion")

    //navigation
    val navVersion = "2.9.8"
    implementation("androidx.navigation:navigation-fragment:$navVersion")
    implementation("androidx.navigation:navigation-ui:$navVersion")

    // DataStore
    implementation("androidx.datastore:datastore-preferences:1.2.1")
    implementation("androidx.datastore:datastore-preferences-rxjava2:1.2.1")
    implementation("androidx.datastore:datastore-preferences-rxjava3:1.2.1")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2")

    //supabase
    val supabaseVersion = "3.6.0"
    implementation("io.github.jan-tennert.supabase:postgrest-kt:$supabaseVersion")
    implementation("io.github.jan-tennert.supabase:storage-kt:$supabaseVersion")
    implementation("io.github.jan-tennert.supabase:auth-kt:$supabaseVersion")
    val ktorVersion = "3.4.3"
    implementation("io.ktor:ktor-client-android:$ktorVersion")
    implementation("io.ktor:ktor-client-core:$ktorVersion")
    implementation("io.ktor:ktor-utils:$ktorVersion")
 
    ...
}
```

Também é preciso adicionar esta linha aos plugins:

```kotlin
plugins {
    ....
    alias(libs.plugins.google.ksp)
}
```

Devido às versões mais recentes do Gradle, certifique-se de que no seu ficheiro `libs.versions.toml` tem as seguintes versões de plugins:

```kotlin
[versions]
agp = "9.2.0"
coreKtx = "1.18.0"
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"
lifecycleRuntimeKtx = "2.10.0"
activityCompose = "1.13.0"
kotlin = "2.3.21"
composeBom = "2026.04.01"
ksp = "2.3.7"
...
[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
google-ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

---

## Exercício 1 – Crie uma aplicação de notas com armazenamento local na base de dados

Comece por criar um ficheiro de base de dados: `NoteDatabase.kt`

```kotlin
@Database(entities = [Note::class], version = 1, exportSchema = false)
abstract class NoteDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile
        private var INSTANCE: NoteDatabase? = null

        fun getDatabase(context: Context): NoteDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    NoteDatabase::class.java,
                    "note_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

De seguida, crie uma entidade Nota. Esta representa a tabela Notas (`Note.kt`).

```kotlin

@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val content: String,
    val timestamp: Long = System.currentTimeMillis()
)

```

O `NoteDAO.kt` é o seu *Data Access Object*:

```kotlin
@Dao
interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY timestamp DESC")
    fun getAllNotes(): Flow<List<Note>>

    @Insert
    suspend fun insertNote(note: Note)

    @Delete
    suspend fun deleteNote(note: Note)
}

```

Parabéns, criou a sua primeira base de dados. No Android Room, cada base de dados é composta por três elementos: as entidades, o objeto da base de dados e o DAO.

É uma boa prática utilizar um repositório. A ideia é ter uma abstracção da base de dados. Isto será útil no futuro, quando a sua aplicação for sincronizada com um *back-end*.

```kotlin

class NoteRepository(private val noteDao: NoteDao) {
    val allNotes: Flow<List<Note>> = noteDao.getAllNotes()

    suspend fun insert(note: Note) {
        noteDao.insertNote(note)
    }

    suspend fun delete(note: Note) {
        noteDao.deleteNote(note)
    }
}

```

Agora, crie um ViewModel para implementar a lógica da aplicação. Pode adaptar o ViewModel do laboratório anterior.

```kotlin

class NoteViewModel(application: Application) : AndroidViewModel(application) {
    private val repository: NoteRepository
    val allNotes: StateFlow<List<Note>>

    private val _noteTitle = MutableStateFlow("")
    val noteTitle: StateFlow<String> = _noteTitle

    private val _noteContent = MutableStateFlow("")
    val noteContent: StateFlow<String> = _noteContent

    init {
        val noteDao = NoteDatabase.getDatabase(application).noteDao()
        repository = NoteRepository(noteDao)
        allNotes = repository.allNotes.stateIn(
            viewModelScope,
            SharingStarted.WhileSubscribed(5000),
            emptyList()
        )
    }

    fun updateTitle(title: String) {
        _noteTitle.value = title
    }

    fun updateContent(content: String) {
        _noteContent.value = content
    }

    fun saveNote() {
        val title = noteTitle.value
        val content = noteContent.value

        if (title.isNotBlank() || content.isNotBlank()) {
            viewModelScope.launch {
                repository.insert(Note(title = title, content = content))
                _noteTitle.value = ""
                _noteContent.value = ""
            }
        }
    }

    fun deleteNote(note: Note) {
        viewModelScope.launch {
            repository.delete(note)
        }
    }
}

```

Por fim, crie um composable para a interface de utilizador:

```kotlin

@Composable
fun NoteScreen(viewModel: NoteViewModel = viewModel(), innerPadding: PaddingValues) {
    val notes by viewModel.allNotes.collectAsState()
    val title by viewModel.noteTitle.collectAsState()
    val content by viewModel.noteContent.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(innerPadding.calculateTopPadding())
    ) {
        Text(
            text = "Room Database Example",
            modifier = Modifier.padding(bottom = 16.dp)
        )

        // Input fields
        OutlinedTextField(
            value = title,
            onValueChange = { viewModel.updateTitle(it) },
            label = { Text("Title") },
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(8.dp))

        OutlinedTextField(
            value = content,
            onValueChange = { viewModel.updateContent(it) },
            label = { Text("Content") },
            modifier = Modifier
                .fillMaxWidth()
                .height(100.dp)
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = { viewModel.saveNote() },
            modifier = Modifier.align(Alignment.End)
        ) {
            Text("Save Note")
        }

        Spacer(modifier = Modifier.height(16.dp))

        LazyColumn {
            items(notes) { note ->
                NoteItem (
                    note = note,
                    onDelete = { viewModel.deleteNote(note) }
                )
            }
        }
    }
}


@Composable
fun NoteItem(note: Note, onDelete: () -> Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 4.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = note.title
                )
                Text(
                    text = note.content
                )
                Text(
                    text = SimpleDateFormat("MM/dd/yyyy HH:mm", Locale.getDefault())
                        .format(Date(note.timestamp))
                )
            }

            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Delete, contentDescription = "Delete")
            }
        }
    }
}

```

Inclua este composable na Actividade Principal para ver o resultado.

*******


## Exercício 2 - Faça com que a sua aplicação de Notas sincronize com um *backend*

Pretende-se:
* Configurar um *backend* Supabase.
* Conectar uma aplicação Android ao Supabase.
* Armazenar e recuperar notas utilizando o Supabase, em vez do Room.
* Compreender as capacidades REST e de tempo real do Supabase num contexto móvel.

### Parte 1: Configurar o Projecto Supabase

1 - Aceda a https://supabase.com, inicie sessão e crie um novo projecto.
2 - No Editor de Tabelas, crie uma tabela chamada **notes** com as seguintes colunas:
* id – Int4 - Primary Key
* title – Text
* content – Text
* timestamp – Int8


3 - Ainda no Editor de Tabelas, aceda a `Connect` (canto superior esquerdo), selecione `Framework` -> `Android Kotlin` e guarde o código de amostra para **Parte 2** **Passo 2**

4 - No editor de tabelas, clique nos três pontos (...) junto à tabela Notes -> View Policies -> Create Policy (canto superior direito)
e preencha com o seguinte:

* Policy name: `Insert notes`
* Table: `public.notes`
* Policy Behavior: `Permissive`
* Policy Command: `ALL`

* USE OPTIONS ABOVE TO EDIT (complete o código):

```sql
create policy "Insert notes"
on "public"."notes"
to public
using (
     true
)
with check (
    true
);
```


### Parte 2: Adicione o Supabase a Android App

#### Passo 1: Adicione o Supabase Kotlin SDK



Adicione o seguinte plugin ao seu ficheiro `build.gradle`(app module):
```kotlin
plugins {
    ...
    id("org.jetbrains.kotlin.plugin.serialization") version "2.3.21"
    ...
}
```



Adicione o seguinte no seu ficheiro `build.gradle` (app module):

```kotlin
dependencies {
    //supabase
    val supabaseVersion = "3.6.0"
    implementation("io.github.jan-tennert.supabase:postgrest-kt:$supabaseVersion")
    implementation("io.github.jan-tennert.supabase:storage-kt:$supabaseVersion")
    implementation("io.github.jan-tennert.supabase:auth-kt:$supabaseVersion")

    val ktorVersion = "3.4.3"
    implementation("io.ktor:ktor-client-android:$ktorVersion")
    implementation("io.ktor:ktor-client-core:$ktorVersion")
    implementation("io.ktor:ktor-utils:$ktorVersion")
}
```

(*Para saber mais sobre como configurar um projecto Android com o Supabase, consulte a documentação oficial [aqui](https://supabase.com/docs/guides/getting-started/tutorials/with-kotlin)*)

Em seu ficheiro `AndroidManifest.xml`, permita o acesso a internet:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

#### Passo 2: Iniciar o Cliente Supabase

Crie um `SupabaseClient.kt`:

```kotlin
val supabase = createSupabaseClient(
    supabaseUrl = "YOUR_PROJECT_URL",
    supabaseKey = "YOUR_PROJECT_KEY"
  ) {
    install(Postgrest)
}


```




#### Parte 3: Substituir o Repositório pela Lógica do Supabase

Crie um novo `SupabaseNoteRepository` com uma versão baseada no Supabase:

```kotlin
class SupabaseNoteRepository {
    private val notesTable = supabase.postgrest["notes"]

    fun getAllNotes(): Flow<List<Note>> = flow {
        val result = notesTable.select().decodeList<Note>()
        emit(result)
    }

    suspend fun insert(note: Note) {
        notesTable.insert(note)
    }

    suspend fun delete(note: Note) {
        notesTable.delete {
            filter{
                eq("id", note.id)
            }
        }
    }
}

```


Actualize o seu ficheiro `Note.kt` :

```kotlin
@Serializable
@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val title: String,
    val content: String,
    val timestamp: Long = System.currentTimeMillis()
)
```

#### Parte 4: Actualizar a ViewModel

```kotlin

class NoteViewModel(application: Application) : AndroidViewModel(application) {
    //private val repository: NoteRepository
    private val repository = SupabaseNoteRepository()
    val allNotes: StateFlow<List<Note>>

    private val _noteTitle = MutableStateFlow("")
    val noteTitle: StateFlow<String> = _noteTitle

    private val _noteContent = MutableStateFlow("")
    val noteContent: StateFlow<String> = _noteContent

    private val _noteId = MutableStateFlow(0)
    val noteId: StateFlow<Int> = _noteId


    init {
        val noteDao = NoteDatabase.getDatabase(application).noteDao()
        //repository = NoteRepository(noteDao)
        allNotes = repository.getAllNotes().stateIn(
            viewModelScope,
            SharingStarted.WhileSubscribed(5000),
            emptyList()
        )
    }

    fun updateTitle(title: String) {
        _noteTitle.value = title
    }

    fun updateContent(content: String) {
        _noteContent.value = content
    }

    fun updateId(id: Int){
        _noteId.value = id
    }

    fun saveNote() {
        val id = noteId.value
        val title = noteTitle.value
        val content = noteContent.value

        if (title.isNotBlank() || content.isNotBlank()) {
            viewModelScope.launch {
                repository.insert(Note(id = id, title = title, content = content))
                _noteTitle.value = ""
                _noteContent.value = ""
            }
        }
    }

    fun deleteNote(note: Note) {
        viewModelScope.launch {
            repository.delete(note)
        }
    }
}

```

Agora, teste a sua aplicação e verifique se as notas que cria são sincronizadas com o SupaBase.

### Parte 5 - Conclua sua aplicação

Com estas alterações, a aplicação de Notas deixa de armazenar dados na base de dados Room do Android. No entanto, é desejável manter as notas mais recentes no Room, sob a forma de uma cache local. Isto ajuda a reduzir a utilização de dados e melhora o desempenho quando a aplicação está offline ou tem conectividade limitada.

Uma boa prática na arquitectura Android consiste em deixar que a camada de repositório decida a origem dos dados — local ou remota — com base na disponibilidade, na actualidade da informação ou na conectividade.

A sua tarefa agora é adaptar o repositório para que este obtenha, em primeiro lugar, as notas da base de dados local e, de seguida, actualize a cache local com as notas mais recentes provenientes do Supabase.
