# for Developers

## Pull Request Process

1. Ensure all test are passed.
2. Update the README.md when you add new features.
3. If you would like, please list your account in the Contributors field of README.md.
4. After the author submits an approve, the pull request is merged at the author's discretion.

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

TODO

## Sequence Diagram

```mermaid
sequenceDiagram
    Main->>(Vertex|Edge)Query: try to get vertices / edges
    (Vertex|Edge)Query->>Main: return vertices / edges
    Main->>(Vertex|Edge)Utility: try to convert DDL and DML from vertices / edges
    (Vertex|Edge)Utility->>Main: return analysis result for conversion to SQL
    Main->>FileUtility: try to output SQL
```