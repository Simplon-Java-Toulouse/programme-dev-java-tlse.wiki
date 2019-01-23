# Exercice Semaine 5 - Javascript

> WIP: Il manque la partie :
> - Créer une fonction
> - Créer un algorithm sur papier
___
## Javascript - On commence par où ?

### Objectifs :
- Créer et importer un fichier javascript
- Les variable et les type de donnée
- Connaitre les opérateurs logique et les conditions
- Créer une fonction
- Créer un algorithm sur papier

### Exercices :

**Créer et importer un fichier javascript :**
**À retenir :**
- script

**Objectif :**
Importer un/des fichiers javascript dans l'index.html.

**Exercice :**
Vous allez créer un nouveau dossier qui s'apelle `JS101`:
Ce dossier il y aura :
- `index.html`
- `variables.js`
- `operateurs_conditions.js`
- `fonction.js`

Vous allez devoir importer les différents fichier `js` dans votre `index.html`.
___

**Les variables et les types de données:**

**À retenir :**
- `var`
- `console.log`
- `string`
- `integer`
- `boolean`
- `array`

**Exercice :**

Dans le fichier `operateurs_conditions.js` vous allez devoir créer des variables :

- une variable qui va contenir un `string`
- une variable qui va contenir un `integer`
- une variable qui va contenir un `boolean`
- une variable qui va contenir un `array` et dans votre `array` il y aura :
  - deux `integer`
  - deux `string`
  - deux `boolean`

Puis il afficher dans la console développeur du navigateur les différente variables.

___
**Les opérateurs logique et les conditions**

**À retenir :**
- `if`
- `else`
- `else if`
- `typeof`
- `==` (equal)
- `!=` (unequal)
- `===` (strictly equal)
- `!==` (strictly unequal)
- `>` & `>=` (bigger, bigger or equal)
- `<` & `<=` (smaller, smaller or equal)
- `&&` (and)
- `||` (or)

**Exercice :**

Dans le fichier `operateurs_conditions.js` vous allez faire des conditions.

- **Condition 1 :** 
  -  si `"michel"` est égale `"drucker"` afficher `les valeurs sont égaux`
  -  sinon afficher `les valeurs sont différente`.

- **Condition 2 :**
  -  si `42` est inégale `42` afficher `les valeurs sont inégaux`
  - sinon si le type de `42` est inégale au type de `42` afficher `les types de donnée sont inégaux`,
  -  sinon afficher `les valeurs et leurs types sont égaux`.

- **Condition 3:**
  -  si `2` est strictement égale `"2"`afficher `les valeurs et leur types de donnée sont égaux`
  - sinon afficher `les valeurs ou leur types de donnée sont différente`

- **Condition 4:**
  -  si `123` est supérieur que `321` afficher `123 est plus grand que 321`
  - sinon afficher `123 est plus petit que 321`

- **Condition 5:**
  -  si `1444` est inférieur que `1449` afficher `1444 est plus petite que 1449`
  - sinon afficher `1444 est plus grand que 1449`

- **Condition 5:**
  -  si `1552` est supérieur où égale à `1558` afficher `1552 est plus grand ou égale à 1558`
  -  sinon si `1552` est inférieur où égale à `1558` afficher `1552 est plus petite ou égale à 1558`
  - sinon afficher `je ne serais jamais afficher !`
- **Condition 6 :**
  - créer un variable `email` et stocker un email dans celle-ci
  - créer une variable `password` et stocker un mot de passe dans celle-ci
  - si `email` est égal à `michel@drucker.com` et `password` est égal à `password` afficher `vous êtes maintenant connecter`
  - sinon afficher `les identifiants sont incorrect`
  
- **Condition 6 :**
  - créer une variable `fruit` et stocker `"apple"` dans celle-ci
  - créer une variable `color` et stocker `"green"` dans celle-ci
  - si `fruit` est égale à `"green"` et `"apple"` est égale à `red` ou `color` est égale à `yellow` ou `color` est égale à `green` afficher `c'est une belle pomme !`
  - sinon afficher `je ne suis pas sur que ça soit une pomme !`
___