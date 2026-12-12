# BehindTheScenes

---

---

## Objectif du challenge

On doit **récupérer le mot de passe (flag)** en analysant un binaire ELF 64 bits nommé `behindthescenes`. Ce binaire demande un argument en ligne de commande, puis vérifie si cet argument est correct en comparant des portions avec des valeurs cachées dans le code.

---

## Étape 1 : Analyse initiale du fichier

- On utilise la commande `file` pour identifier le type :
    
    ```bash
    file behindthescenes
    
    ```
    
    → C’est un exécutable ELF 64 bits.
    
- On utilise `strings` pour trouver des chaînes visibles dans le binaire :
    
    ```bash
    strings behindthescenes
    
    ```
    
    → On voit des mentions de `strlen`, `strncmp`, des fragments du flag, etc.
    

---

## Étape 2 : Essayer d’utiliser ltrace ou strace

- `ltrace` sert à observer les appels aux fonctions de bibliothèque (ex: `strlen`, `strncmp`).
- `strace` sert à observer les appels système (ex: ouverture fichiers, lecture).

Dans ce challenge, **ces outils plantent** avec une erreur `SIGILL` (Illegal instruction).

Cela est dû à la présence de l’instruction **`ud2`** dans le binaire.

---

### Qu’est-ce que `ud2` ?

- C’est une instruction assembleur x86 qui **génère volontairement une interruption illégale (exception CPU)**.
- Elle est utilisée souvent comme protection contre le débogage, ou pour empêcher l’exécution normale d’un code non prévu.

---

## Étape 3 : Comprendre le rôle de `ud2` et son impact

- L’instruction `ud2` provoque un **crash volontaire** si les conditions ne sont pas remplies (ex: si le mot de passe est incorrect).
- Elle bloque donc l’utilisation classique d’outils comme `ltrace` et `strace` qui veulent tracer l’exécution.
- Le binaire met aussi en place un gestionnaire de signal `sigaction` pour capturer ce crash et agir (protection contre crash trop simple).

---

## Étape 4 : Utilisation de GDB pour le debugging manuel

- On lance le débogueur :
    
    ```bash
    gdb ./behindthescenes
    
    ```
    
- On désassemble la fonction `main` :
    
    ```
    disassemble main
    
    ```
    
- Dans `main`, on remarque :
    - Appels à `strlen` et `strncmp`
    - Comparaison de la longueur de l’argument avec `0xc` (12 en décimal)
    - Plusieurs appels successifs à `strncmp` qui comparent différentes portions du mot de passe avec des chaînes codées en dur.
    - Des `ud2` qui sont là pour stopper le programme dès qu’une comparaison échoue.

---

## Étape 5 : Comprendre `strlen` et `strncmp` dans ce contexte

- `strlen` : renvoie la longueur de la chaîne de caractères passée en argument.
- `strncmp` : compare les premiers *n* caractères de deux chaînes, retourne 0 si elles sont identiques.

Ici :

- Le programme vérifie que l’argument (le mot de passe) a bien une longueur de 12 caractères.
- Puis compare des morceaux successifs du mot de passe avec des morceaux codés dans le binaire.

---

## Étape 6 : Analyse des appels `strncmp`

Exemple (simplifié) :

```
lea 0xcd2(%rip), %rsi   # rsi pointe vers la chaîne codée (ex: "Itz")
mov %rax, %rdi          # rdi pointe vers l'entrée utilisateur (mot de passe)
mov $0x3, %edx          # comparer les 3 premiers caractères
call strncmp@plt
test %eax, %eax
jne fail                # si différent, sauter à la fin (fail)

```

On comprend que la chaîne d’entrée doit commencer par `"Itz"`.

D’autres comparaisons similaires suivent pour reconstituer l’ensemble du mot de passe.

---

## Étape 7 : Pourquoi toutes ces vérifications ?

- Chaque `strncmp` valide une partie du mot de passe.
- Si une comparaison échoue, un `ud2` est exécuté → **crash immédiat**.
- Si tout passe, le programme affiche le flag.

---

## Étape 8 : Comment trouver le mot de passe ?

- En regardant chaque `strncmp`, on relève les chaînes à comparer.
- En assemblant ces morceaux, on reconstitue le mot de passe complet (exemple `Itz...UD2`).
- On peut lire ces chaînes en Ghidra ou via `gdb` (ex: `x/s 0xadresse` pour afficher la chaîne).

---

## Étape 9 : Autres protections détectées

- **Stack Canary** : Présent (protection contre corruption de pile).
- **Full RELRO** : Protection de la table GOT contre l'écriture.
- **NX Enabled** : La pile n’est pas exécutable (impossible d'exécuter du shellcode dans la pile).
- **PIE Enabled** : Adresse du binaire chargée aléatoirement (protection ASLR).

---

## Résumé final et recommandations

| Étape | Pourquoi ? | Outils / Concepts utilisés |
| --- | --- | --- |
| Identification | Trouver type du fichier | `file`, `strings` |
| Tentative d’analyse dynamique | Essayer de tracer les appels | `ltrace`, `strace` (bloqués ici par `ud2`) |
| Debug statique | Voir le code désassemblé et décompilé | `gdb`, `ghidra` |
| Analyse `strlen` | Vérifier la longueur entrée | `strlen` dans asm |
| Analyse `strncmp` | Valider morceau par morceau | `strncmp`, comparaison mémoire |
| Contournement `ud2` | Ignorer crash et continuer | `gdb` avec breakpoints, step |
| Reconstitution flag | Assembler chaînes comparées | Observation chaînes en mémoire |
| Protection détectées | Comprendre le contexte sécuritaire | Stack Canary, NX, RELRO, PIE |

---

## Concepts clés

- **`ud2`** : instruction invalide qui génère une exception (SIGILL) pour arrêter le programme volontairement.
- **`SIGILL`** : signal Linux indiquant une instruction illégale.
- **`strlen`** : calcule la longueur d’une chaîne (jusqu’au caractère `\0`).
- **`strncmp`** : compare deux chaînes jusqu’à `n` caractères.
- **`ltrace`** : trace les appels aux fonctions de bibliothèque.
- **`strace`** : trace les appels système.
- **`GDB`** : débogueur interactif pour exécuter, analyser et modifier le comportement du programme.

---