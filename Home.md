# for Developers

## Contribute

### Pull Request Process

1. Ensure all test are passed.
2. Update the README.md when you add new features.
3. If you would like, please list your account in the Contributors field of README.md.
4. After the author submits an approve, the pull request is merged at the author's discretion.

### Test

```shell
sbt test
```

## Directory Structure

```shell
/
├ docker-compose.yml            ... GraphDB for development
└ src/
  └ main/
    ├ resources/
    │ ├ conf/                   ... access settings to GraphDB
    │ └ application.conf        ... environment variables
    └ scala/
        ├ Main.scala            ... Entrypoint
        ├ domain/               ... case classes for conversion to DDL
        │ └ table/              ...   for Tables
        │     └ column/         ...   for Columns
        └ utils/                ... utility classes 
            ├ edge/             ...   for Edges
            ├ vertex/           ...   for Vertices
            └ FileUtility.scala ...   to output SQL
```

## Class Diagram

### domain

```mermaid
classDiagram
    class TableList {
        -value: Map[TableName, ColumnList]
        +merge(target: TableList): TableList
        +toSqlSentence(): String
    }
    class TableName {
        -value: String
        +toSqlSentence(): String
    }
    class ColumnList {
        -value: Map[ColumnName, ColumnType]
        +merge(target: ColumnList): ColumnList
        +toSqlSentence(): String
    }
    class ColumnName {
        -value: String
        +toSqlSentence(): String
    }
    class ColumnType {
        <<trait>>
        +merge(a: ColumnType, b: ColumnType): ColumnType
        +toSqlSentence(): String
    }
    class ColumnTypeInt {
        -value: ColumnLength
    }
    class ColumnTypeLong {
        -value: ColumnLength
    }
    class ColumnTypeDouble {
        -value: ColumnLength
    }
    class ColumnTypeString {
        -value: ColumnLength
    }
    class ColumnLength {
        -value: Int
        +max(target: ColumnLength): ColumnLength
        +max(target: Int): ColumnLength
        +toSqlSentence(): String
    }

    TableName "1" --* "1" TableList
    ColumnList "*" --* "1" TableList
    ColumnName "1" --* "1" ColumnList
    ColumnType "1" --* "1" ColumnList
    ColumnLength "0..1" --* "1" ColumnType

    ColumnTypeBoolean ..|> ColumnType
    ColumnTypeInt ..|> ColumnType
    ColumnTypeLong ..|> ColumnType
    ColumnTypeDouble ..|> ColumnType
    ColumnTypeString ..|> ColumnType
    ColumnTypeUnknown ..|> ColumnType
```

### utility

```mermaid
classDiagram
    class FileUtility {
        +outputSql(filename: String, sqlSentence: String): Unit
    }
    class EdgeQuery {
        -g: GraphTraversalSource
        +countAll(): Long
        +getEdgesList(start: Int, count: Int): Seq[Edge]
    }
    class EdgeUtility {
        -tableName: TableName
        -columnNamePrefixProperty: String
        -columnNamePrefixLabel: String
        +toTableList(edge: Edge): TableList
        +toSqlSentence(edge: Edge): String
    }
    class VertexQuery {
        -g: GraphTraversalSource
        +countAll(): Long
        +getVerticesList(start: Int, count: Int): Seq[Vertex]
    }
    class VertexUtility {
        -tableName: TableName
        -columnNamePrefixProperty: String
        -columnNamePrefixLabel: String
        +toTableList(vertex: Vertex): TableList
        +toSqlSentence(vertex: Vertex): String
    }

```

## Sequence Diagram

```mermaid
sequenceDiagram
    Main->>(Vertex|Edge)Query: try to get vertices / edges
    (Vertex|Edge)Query->>Main: return vertices / edges
    Main->>(Vertex|Edge)Utility: try to convert DDL and DML from vertices / edges
    (Vertex|Edge)Utility->>Main: return analysis result for conversion to SQL
    Main->>FileUtility: try to output SQL
```