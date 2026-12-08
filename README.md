# Projet Compilation

Compilateur d'un sous-ensemble du langage C, écrit en C avec Flex et Bison. Il
construit un arbre syntaxique, effectue des vérifications sémantiques (dont les
déclarations, les types et les retours de fonctions) et peut générer un fichier
assembleur NASM x86-64.

## Prérequis

- GNU Make et GCC
- Flex et Bison
- Les bibliothèques de développement requises par Flex et Bison pour l'édition
  de liens
- NASM uniquement si vous souhaitez assembler le fichier généré

## Compilation

Depuis la racine du dépôt :

```sh
mkdir -p bin obj
make
```

L'exécutable est créé dans `bin/tpcc`. Les répertoires `bin` et `obj` doivent
exister avant l'exécution de `make`.

## Utilisation

Le compilateur lit le programme source depuis l'entrée standard :

```sh
./bin/tpcc < chemin/vers/programme.tpc
```

Sans option, le compilateur analyse la syntaxe et effectue les vérifications
sémantiques. Les options disponibles sont :

| Option | Description |
| --- | --- |
| `-h`, `--help` | Affiche l'aide |
| `-t`, `--tree` | Affiche l'arbre syntaxique |
| `-s`, `--symtabs` | Affiche les tables des symboles |
| `-c`, `--compile` | Génère l'assembleur dans `_anonymous.asm` |

Par exemple, pour générer l'assembleur :

```sh
./bin/tpcc --compile < chemin/vers/programme.tpc
```

Cette option génère le fichier assembleur ; l'assemblage et l'édition de liens
doivent être effectués séparément.

## Exemple

```c
int main(void) {
    int resultat;
    resultat = 2 + 3;
    return resultat;
}
```

Le langage pris en charge inclut notamment les types `int`, `char` et `void`,
les fonctions, les variables globales et locales, `if`/`else`, `while`,
`return`, les opérateurs arithmétiques, relationnels et logiques, ainsi que les
commentaires `//` et `/* ... */`.

## Tests

Le script `test.py` exécute les fichiers d'exemple dans `test/good`,
`test/syn-err`, `test/sem-err` et `test/warn`. Après avoir installé les
prérequis et compilé le projet, lancez :

```sh
python3 test.py
```
