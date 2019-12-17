# projet calculatrice en python

### Explication projet
Ce projet a pour but de faire un code capable de faire les 4 opérations de base (addition, soustraction, division, multiplication)

### Explication code
1.Dans le code je commence par déclarer trois variables:

**valeur=float(input()) **

**valeur2=float(input())**

les deux premières variables seront entrer par l'utilisateur et seront transformer avec la fonction float pour prendre aussi en compte les nombres a virgules

**signe= input()**

la variable prendra en compte les signes pour les opérations sous formes de chaîne de caractères

2.Ensuite je définis les différentes fonctions qui feront les calculs

**def multiplication (valeur, signe, valeur2):
return valeur * valeur2**

**def soustraction(valeur, signe, valeur2):
return valeur - valeur2**

**def addition(valeur, signe, valeur2):
return valeur + valeur2**

**def division(valeur, signe, valeur2):
return valeur / valeur2**

Dans chaque fonction je met les paramètres qui correspondent aux variables que j'ai déclarer précédemment et ensuite en je lui demande de renvoyer la valeur du calcul

3. Ensuite je crée les différentes conditions qui permettent de choisir l'opération

**if signe == "*":
    print(multiplication(valeur,signe,valeur2))**

**elif signe == "/":
    print(division(valeur,signe,valeur2))**

**elif signe == "+":
    print(addition(valeur,signe,valeur2))**

**else:
    print(soustraction(valeur,signe,valeur2))**

je crée les if et je dis que signe doit etre **strictement** égale a la valeur de la variable signe et ensuite comme dans mes fonctions j'ai demander que l'on retourne la valeur du calcul donc le print des conditions
affiche le résultat du calcul 




