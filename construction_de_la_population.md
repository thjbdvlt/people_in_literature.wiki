Cette page présente les requête SPARQL utilisées pour construire la population.

La population utilisée pour cet exercice regroupe des personnes exerçant différentes activités liées à la littérature et/ou au livre, et notamment des _writers_. Sur Wikipedia et DBPedia, des neuroscientifiques peuvent être des _writers_ s'iels publient des livres, il m'a semblé donc pertinent, pour pouvoir poser des questions plus spécifiques aux mondes de la littérature, d'inclure des catégories d'occupations plus spécifiques elles aussi à ces mondes: _poets_, _novelists_, _dramatists_, pour les activités d'écritures traditionnelles, mais aussi les _critics_ et _traductors_ qui participent activement aux mondes littéraires. À l'inverse, puisque la catégorie de _writer_ inclut des personnes hors des mondes littéraires, j'ai inclus également des personnes liés aux mondes du livre, de sa production et de sa diffusion: _librarians_ et _editors_.

Sur cette population, j'ai recueilli les informations (propriétés) suivantes:

- birthDate
- occupation

Elles seront complétées par des informations recueillies par scraping sur les pages wikipedia: par exemple le nombre de mention des villes de Paris et New York dans le corps du texte (relativement ou non au nombre de mot dans l'article)

Requêtes SPARQL
===

occupation
---

```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT DISTINCT ?person ?occupation
WHERE {
  {
  ?person ?p dbr:Novelist ;
            dbo:occupation ?occupation .
  }
  UNION
  {
  ?person ?p dbo:Poet ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Writer ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Poet ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Dramatist ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Translator ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Librarian ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Editor ;
            dbo:occupation ?occupation .
  }
  UNION
  {
    ?person ?p dbo:Critic ;
            dbo:occupation ?occupation .
  }
  UNION
  {
  ?person ?p dbo:Anthologist ;
            dbo:birthDate ?yearOfBirth .
  }
}
```

birthDate
---

```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbr: <http://dbpedia.org/resource/>

SELECT DISTINCT ?person ?birthDate
WHERE {
  {
  ?person ?p dbr:Novelist ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
  ?person ?p dbo:Poet ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Writer ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Poet ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Dramatist ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Translator ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Librarian ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Editor ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
    ?person ?p dbo:Critic ;
            dbo:birthDate ?birthDate .
  }
  UNION
  {
  ?person ?p dbo:Anthologist ;
            dbo:birthDate ?yearOfBirth .
  }
}
```
