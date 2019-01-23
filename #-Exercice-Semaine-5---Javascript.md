# Exercice Semaine 5 - Javascript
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
  - si `fruit` est égale à `"apple"` et `color` est égale à `red` ou `color` est égale à `yellow` ou `color` est égale à `green` afficher `c'est une belle pomme !`
  - sinon afficher `je ne suis pas sur que ça soit une pomme !`

___
___
**Les fonctions :**

**À retenir :**
- `function`
- `argument`
- `concatenate`
- [Refactoriser](https://en.wikipedia.org/wiki/Code_refactoring)

**Exercice :**

Dans votre dossier exercice vous allez créer un dossier `function_101`, dans celui-ci créer un `index.html` et `app.js`. Pour finir importé votre `app.js` dans votre `index.html`.

Dans un votre `app.js` vous allez :

- **Fonction 1 :**
  - créer une `function` qui aura pour nom `helloWorld`
  - dans cette fonction vous allez ajouter un `console.log('Hello World !');`
  - et pour finir vous allez rapeller cette `helloWorld` pour que pouvoir afficher `Hello World !` dans la console développeur de votre navigateur.

- **Fonction 2**:
  - Créer un `function` qui aura pour nom `sayHello`
  - Cette fonction aura deux `argument`, le premier `firstName` et le deuxième `lastName`
  - Dans cette `function` vous allez mettre une alert qui va concaténer `firstName` et `lastName` dans cette phrase `Bonjour je m'apelle [prénom] [nom]`
  - apeller votre `function sayHello` et il faut qu'il renvoie `Bonjour je m'apelle Michel Drucker`
  - ajouter un troisème `argument` qui sera `age`
  - modifier votre alert pour afficher l'age
  - et rapeller votre `function sayHello` en ajoutant l'age de Michel Drucker
- **Fonction 3** :
  - refactoriser ce code en une seul `function`:
  ```js
    var name = "Michel Drucker";
    var age = 76;
    var job = "Présentateur Télé"

    if((typeof name == 'string' && name != null || undefined) && (typeof age == "number" && age != null || undefined)){
      if(typeof job == 'string' && job != null || undefined){
        console.log("Bonjour je m'apelle "+name+" j'ai "+age+" et je suis actuellement "+job);
      }else{
        console.log("Bonjour je m'apelle ");
      }
    }else{
      console.log("les variables sont non définit ou son type de donnée ne correspond pas");
    }

    var name2 = "Phillipe Dupont"
    var age2 = 34

    if((typeof name2 == 'string' && name2 != null || undefined) && (typeof age2 == "number" && age2 != null || undefined)){
      if(typeof job2 == 'string' && job2 != null || undefined){
        console.log("Bonjour je m'apelle "+name2+" j'ai "+age2+" et je suis actuellement "+job2);
      }else{
        console.log("Bonjour je m'apelle "+name2+" j'ai "+age2+" et je suis actuellement sans emploie ");
      }
    }else{
      console.log("les variables sont non définit ou son type de donnée ne correspond pas");
    }

    var name3 = "Patrick Poivre d'Arvor"
    var age3 = 71
    var job2 = "Journaliste"

    if((typeof name3 == 'string' && name3 != null || undefined) && (typeof age3 == "number" && age3 != null || undefined)){
      if(typeof job2 == 'string' && job2 != null || undefined){
        console.log("Bonjour je m'apelle "+name3+" j'ai "+age3+" et je suis actuellement "+job2);
      }else{
        console.log("Bonjour je m'apelle "+name3+" j'ai "+age3+" et je suis actuellement sans emploie ");
      }
    }else{
      console.log("les variables sont non définit ou son type de donnée ne correspond pas");
    }

    if((typeof name4 == 'string' && name4 != null || undefined) && (typeof age3 == "number" && age3 != null || undefined)){
      if(typeof job3 == 'string' && job3 != null || undefined){
        console.log("Bonjour je m'apelle "+name4+" j'ai "+age3+" et je suis actuellement "+job3);
      }else{
        console.log("Bonjour je m'apelle "+name4+" j'ai "+age3+" et je suis actuellement sans emploie ");
      }
    }else{
      console.log("les variables sont non définit ou son type de donnée ne correspond pas");
    }
  ```
___

**Créer un algoritm** :

**À retenir :**
- [Logigramme](https://www.edrawsoft.com/fr/expliquer-logigramme-avec-exemples.php)
- [Diagrame de cas d'utilisation](https://fr.wikipedia.org/wiki/Diagramme_des_cas_d%27utilisation) (À voir)

**Exercice :**

Sur une feuille ou un éditeur de texte vous devez écrire un algorithm (logigramme, en français...) pour :

- un ascenceur
- un machine à café
- un péage
- un distributeur de billet

Une fois fait il ne vous reste plus cas faire les transformer en code javascript.

> IMPORTANT : un algorithme = un dossier d'exercice.
___