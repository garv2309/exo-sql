## DEA

```plantuml
@startuml
skinparam classIconStyle true
hide empty methods
hide empty fields

entity Utilisateur {
    *pseudonyme : VARCHAR
    *email : VARCHAR
}

entity Article {
    *id_article : INT
    *titre : VARCHAR
    *contenu : TEXT
    *date_publication : DATE
}

entity Theme {
    *id_theme : INT
    *nom : VARCHAR
    *description : TEXT
}

entity Commentaire {
    *id_commentaire : INT
    *contenu : TEXT
    *date_commentaire : DATE
}

Utilisateur "1" -- "0..*" Article : écrit >
Article "0..*" -- "1..*" Theme : est classé dans >
Utilisateur "1" -- "0..*" Commentaire : publie >
Article "0..1" -- "0..*" Commentaire : reçoit >
Commentaire "0..*" -- "0..1" Commentaire : répond à >
@enduml
```

## Modele Physique

```plantuml
@startuml
!define TABLE(name,desc) class name as "desc" << (T,#FFAAAA) >>
!define PK(x) <u>x</u>
!define FK(x) <i>x</i>

skinparam classIconStyle false
hide empty methods
hide empty fields

Table(UTILISATEUR, "utilisateur") {
    *(PK(pseudonyme) : VARCHAR (255)
}
```