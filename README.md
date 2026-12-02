# archive: leitura de arquivo CSV em Java

Exercício de **orientação a objetos e entrada/saída de arquivos** em Java. O programa lê um cadastro de pessoas de um arquivo **CSV**, transforma cada linha em um objeto `Pessoa`, guarda tudo em uma lista e imprime os dados de cada uma.

Projeto Maven em **Java 21**, parte da sequência de estudos de POO deste perfil.

---

## O que o programa faz

1. Abre `cadastro.csv` com `FileInputStream`, encapsulado em `InputStreamReader` e `BufferedReader`.
2. Lê a primeira linha (o **cabeçalho**) e descarta, avançando para os dados.
3. Para cada linha de dados: separa os campos pela vírgula (`split(",")`), limpa os espaços (`trim()`), converte os tipos (`Integer.parseInt`, `Double.valueOf`) e cria uma `Pessoa`.
4. Guarda cada `Pessoa` em um `ArrayList<Pessoa>`.
5. Ao final, percorre a lista chamando `apresentar()` em cada objeto.
6. Trata o caso de arquivo inexistente (`FileNotFoundException`) com uma mensagem, e relança erros de leitura (`IOException`).

## Estrutura

```
archive/
├── cadastro.csv
├── pom.xml
└── src/main/java/POO/
    ├── Main.java      # leitura do CSV e impressão
    └── Pessoa.java    # modelo: nome, idade, estado civil, profissão e salário
```

### O modelo (`Pessoa`)

| Campo | Tipo |
|---|---|
| `nome` | `String` |
| `idade` | `int` |
| `estadocivil` | `String` |
| `profissao` | `String` |
| `salario` | `double` |

O construtor recebe os cinco valores e o método `apresentar()` imprime cada um em uma linha.

### O arquivo de dados (`cadastro.csv`)

Um cabeçalho (`nome, idade, estado civil, profissão, salário.`) e 13 registros: 12 idênticos (salário 4000) e 1 com salário 5000. Os dados servem apenas de massa de teste.

## Conceitos praticados

- **Classe e objeto**: modelagem de uma entidade (`Pessoa`) e instanciação a partir de dados externos.
- **Coleções**: `ArrayList` para guardar uma quantidade de registros não conhecida de antemão. Um comentário no código lembra as outras famílias de coleções: `Set`, `List` e `Map`.
- **Leitura de arquivo em camadas**: `FileInputStream` (bytes) → `InputStreamReader` (caracteres) → `BufferedReader` (leitura por linha).
- **Tratamento de exceções**: `try / catch` para arquivo ausente e erro de I/O.
- **Conversão de tipos**: o CSV é texto; `parseInt` e `valueOf` produzem os tipos corretos.

## Como rodar

**Pré-requisitos:** JDK 21 e Maven.

O programa lê `cadastro.csv` por **caminho relativo**, então execute a partir da **raiz do repositório**:

```bash
mvn -q compile
java -cp target/classes POO.Main
```

Ou abra o projeto no IntelliJ IDEA e execute a classe `POO.Main` com a raiz do projeto como diretório de trabalho.

## Pontos de atenção

Anotados aqui como material de estudo, porque são os típicos tropeços de quem aprende a ler CSV:

- **O nome é lido da coluna errada.** No `Main`, `nome = texto[1].trim()` usa o índice `1`, que é a idade. O correto é o índice `0`. Por isso o nome impresso por `apresentar()` sai igual à idade.
- **Variáveis de escrita sem uso.** `OutputStream`, `OutputStreamWriter` e `BufferedWriter` são declarados mas não usados, o que sugere a intenção de gravar o cadastro de volta.
- **Fechamento manual dos recursos.** Hoje o programa fecha `is`, `isr` e `br` à mão. O recomendado é o `try-with-resources`, que fecha tudo automaticamente, mesmo com erro.
- **Rótulos sem espaço.** `"Estado Civil"+estadocivil` e `"Salário"+salario` não têm separador entre o rótulo e o valor.

## Próximos passos

- Corrigir o índice do nome (`texto[0]`).
- Trocar o fechamento manual por `try-with-resources`.
- Gravar a lista de volta em arquivo (aproveitando as variáveis de escrita já declaradas).
- Separar a leitura em uma classe própria, aproximando o projeto do padrão MVC explorado em [mvcarchitecture](https://github.com/VFSVINI/mvcarchitecture).
