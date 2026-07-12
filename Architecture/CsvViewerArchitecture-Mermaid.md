```mermaid
flowchart LR

    subgraph JavaDesktop["Java Desktop"]
        direction LR
        Swing["CsvViewerSwing<br/>(Java Desktop Application)"]
        JUnitTests
    end

    subgraph Android["CsvViewer Android"]
        direction LR
        A5["Android 5"]
        A6["Android 6"]
        A7["Android 7"]
        A10["Android 10"]
    end

    subgraph CsvModelLib["CsvModelLib"]
        direction LR
        CsvReader["CsvReader"]
        TableModel["TableModel<br/>Row<br/>Colum<br/>Header<br/>Cell(Value Type Formatter)"]
        Analyser["Analyser"]
        Filter["Filter"]
        Sorter["Sorter"]
    end

    JavaDesktop --> CsvModelLib
    Android --> CsvModelLib

    CsvReader --> TableModel
    Analyser <--> TableModel
    Filter <--> TableModel
    Sorter <--> TableModel
```
