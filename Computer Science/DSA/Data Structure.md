A data structure is a representation of the logical relationship between individual elements of data.
OR
Data structure is a way of organising all data elements such that it considers both the elements stored and the relationship between them.

Data Structure = Organised Data + Allowed Operations

Data structure mainly specifies the following four things:
1. Organisation
2. Accessing method
3. Degree of associativity
4. Processing alternatives for information

### Classification
```mermaid
flowchart TD
    A["Data Structure"]

    A --> B["Primitive Data Structure"]
    A --> C["Non-Primitive"]

    B --> D["Integer"]
    B --> E["Float"]
    B --> F["Character"]
    B --> G["Pointer"]

    C --> H["Arrays"]
    C --> I["List"]
    C --> J["Files"]

    I --> K["Linear Lists"]
    I --> L["Non-Linear Lists"]

    K --> M["Stacks"]
    K --> N["Queues"]

    L --> O["Graphs"]
    L --> P["Trees"]

    classDef root fill:#f0eaf5,stroke:#8062a5,stroke-width:2px,color:#000
    classDef primary fill:#fff2e8,stroke:#ff994d,stroke-width:2px,color:#000
    classDef secondary fill:#eaf1fa,stroke:#5083c2,stroke-width:2px,color:#000
    classDef tertiary fill:#f9ebeb,stroke:#c65050,stroke-width:2px,color:#000

    class A root
    class B,C primary
    class D,E,F,G,H,I,J secondary
    class K,L,M,N,O,P tertiary
```

###### Notes:
Primitive data structures are atomic while non-primitive (or composite)are not atomic.

In Linear Data Structures the data is arranged in a linear sequence while in Non-Linear Data Structure the items are not in a sequence.

Homogeneous DS means same kind of elements while non-homogeneous means all-elements may not be of the same type.

Static DS means those with fixed size, structure and associated memory at compile time. Dynamic DS are ones that can expand or shrink in size and do not have an associated memory (meaning they can change during execution).