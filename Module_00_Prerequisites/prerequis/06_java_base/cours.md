# Module Prérequis 06 — Java — Bases du Langage

> **Durée estimée** : 4 heures | **Version** : Java 17 | **Niveau** : Débutant

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Comprendre la structure d'un programme Java
- Déclarer et utiliser les types primitifs et les objets
- Écrire des conditions, boucles et méthodes
- Manipuler les tableaux et les collections (List, Map)
- Comprendre la gestion des exceptions
- Lire et écrire des chaînes de caractères avec String

---

## 1. Structure d'un Programme Java

Contrairement à JavaScript, Java est un langage **fortement typé** et **compilé**. Chaque variable, paramètre et valeur de retour doit avoir un type déclaré.

```java
// Fichier : HelloMonde.java
// Le nom du fichier DOIT correspondre au nom de la classe publique

public class HelloMonde {

    // Point d'entrée du programme
    public static void main(String[] args) {
        System.out.println("Bonjour le monde !");
        System.out.println("Java version : " + System.getProperty("java.version"));
    }
}
```

```bash
# Compiler
javac HelloMonde.java
# Produit : HelloMonde.class

# Exécuter
java HelloMonde
# Bonjour le monde !
```

---

## 2. Types Primitifs

Java distingue les **types primitifs** (valeurs directes) des **types objets** (références).

```java
// Entiers
byte   petitNombre = 127;            // -128 à 127
short  nombreCourt = 32767;
int    nombre      = 2_147_483_647;  // Le plus courant (underscore OK)
long   grandNombre = 9_000_000_000L; // L obligatoire pour long

// Décimaux
float  flottant  = 3.14f;   // f obligatoire pour float
double precision = 3.14159; // Le plus courant

// Caractère (un seul caractère Unicode)
char lettre = 'A';
char unicode = 'é'; // 'é'

// Booléen
boolean estVrai = true;
boolean estFaux = false;

// Affichage
System.out.println("int : " + nombre);
System.out.println("double : " + precision);
System.out.printf("Formaté : %.2f%n", precision); // 3.14
```

### Types primitifs vs types objets (Wrapper Classes)

```java
// Type primitif — stocké directement en mémoire
int age = 25;

// Type objet — référence vers un objet en mémoire
Integer ageObj = 25;       // Integer est le "wrapper" de int
Integer ageNull = null;    // Peut être null, contrairement à int

// Autoboxing / Unboxing : Java convertit automatiquement
Integer boite = 42;    // Autoboxing : int → Integer
int valeur = boite;    // Unboxing : Integer → int

// Wrappers courants
Integer   i = Integer.valueOf(42);
Double    d = Double.valueOf(3.14);
Boolean   b = Boolean.valueOf(true);
Long      l = Long.valueOf(100L);

// Méthodes utiles des wrappers
int parsed = Integer.parseInt("42");       // String → int
String str = Integer.toString(42);         // int → String
int max    = Integer.MAX_VALUE;            // 2 147 483 647
int min    = Integer.MIN_VALUE;            // -2 147 483 648
```

---

## 3. Déclaration de Variables

```java
// Déclaration explicite du type
int compteur = 0;
String nom = "Alice";
boolean actif = true;

// Inférence de type (Java 10+) — var
var message = "Bonjour";      // Java infère String
var nombre = 42;               // Java infère int
var liste = new ArrayList<>(); // Java infère ArrayList

// Constantes (final)
final double TVA = 0.20;
final String PAYS_DEFAUT = "France";
// TVA = 0.21; // ERREUR de compilation !

// Convention de nommage
int nombreDUtilisateurs = 0;  // camelCase pour variables
final int MAX_TENTATIVES = 3;  // UPPER_SNAKE_CASE pour constantes
```

---

## 4. Opérateurs

```java
// Arithmétiques
int a = 10, b = 3;
System.out.println(a + b);   // 13
System.out.println(a - b);   // 7
System.out.println(a * b);   // 30
System.out.println(a / b);   // 3 (division entière !)
System.out.println(a % b);   // 1 (modulo)

// Division avec des doubles pour obtenir un résultat décimal
System.out.println((double) a / b); // 3.3333...
System.out.println(10.0 / 3);       // 3.3333...

// Incrémentation / Décrémentation
int x = 5;
x++;   // x = 6 (post-incrémentation)
++x;   // x = 7 (pré-incrémentation)
x--;   // x = 6

// Affectation composée
x += 3;  // x = x + 3
x -= 2;  // x = x - 2
x *= 4;  // x = x * 4

// Comparaison
System.out.println(5 == 5);    // true
System.out.println(5 != 3);    // true
System.out.println(10 > 5);    // true
System.out.println(3 >= 3);    // true

// IMPORTANT : pour les objets, == compare les références (pas les valeurs)
String s1 = new String("hello");
String s2 = new String("hello");
System.out.println(s1 == s2);       // false (références différentes)
System.out.println(s1.equals(s2));  // true  (valeurs identiques)

// Logiques
boolean condA = true, condB = false;
System.out.println(condA && condB); // false (ET)
System.out.println(condA || condB); // true  (OU)
System.out.println(!condA);         // false (NON)

// Ternaire
String statut = age >= 18 ? "majeur" : "mineur";
```

---

## 5. Conditions

```java
int score = 75;

// if / else if / else
if (score >= 90) {
    System.out.println("Mention Très Bien");
} else if (score >= 80) {
    System.out.println("Mention Bien");
} else if (score >= 70) {
    System.out.println("Mention Assez Bien");
} else if (score >= 60) {
    System.out.println("Passable");
} else {
    System.out.println("Insuffisant");
}

// switch classique
String jour = "LUNDI";
switch (jour) {
    case "LUNDI":
    case "MARDI":
    case "MERCREDI":
    case "JEUDI":
    case "VENDREDI":
        System.out.println("Jour de semaine");
        break;
    case "SAMEDI":
    case "DIMANCHE":
        System.out.println("Week-end !");
        break;
    default:
        System.out.println("Jour inconnu");
}

// switch expression (Java 14+) — plus concis
String type = switch (jour) {
    case "LUNDI", "MARDI", "MERCREDI", "JEUDI", "VENDREDI" -> "Jour de semaine";
    case "SAMEDI", "DIMANCHE" -> "Week-end";
    default -> "Inconnu";
};
System.out.println(type);
```

---

## 6. Boucles

```java
// for classique
for (int i = 0; i < 5; i++) {
    System.out.println("Tour " + i);
}

// for-each (pour parcourir des collections)
int[] nombres = {1, 2, 3, 4, 5};
for (int n : nombres) {
    System.out.println(n);
}

// while
int compteur = 0;
while (compteur < 5) {
    System.out.println("Compteur : " + compteur);
    compteur++;
}

// do-while (s'exécute au moins une fois)
int tentatives = 0;
do {
    System.out.println("Tentative " + (tentatives + 1));
    tentatives++;
} while (tentatives < 3);

// break et continue
for (int i = 0; i < 10; i++) {
    if (i == 5) break;              // Sortir de la boucle
    if (i % 2 == 0) continue;      // Passer à l'itération suivante
    System.out.println(i);          // Affiche 1, 3
}
```

---

## 7. Méthodes

Une méthode regroupe du code réutilisable. En Java, toute méthode appartient à une classe.

```java
public class Calculateur {

    // Méthode avec paramètres et valeur de retour
    public static int additionner(int a, int b) {
        return a + b;
    }

    // Méthode sans valeur de retour (void)
    public static void afficherBonjour(String nom) {
        System.out.println("Bonjour, " + nom + " !");
    }

    // Méthode avec plusieurs types de retour possibles
    public static String evaluerNote(int note) {
        if (note < 0 || note > 20) {
            throw new IllegalArgumentException("Note invalide : " + note);
        }
        if (note >= 16) return "Très Bien";
        if (note >= 14) return "Bien";
        if (note >= 10) return "Passable";
        return "Insuffisant";
    }

    // Surcharge de méthodes (overloading) : même nom, paramètres différents
    public static double additionner(double a, double b) {
        return a + b;
    }

    public static int additionner(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        System.out.println(additionner(3, 4));         // 7
        System.out.println(additionner(3.5, 1.2));     // 4.7
        System.out.println(additionner(1, 2, 3));      // 6
        afficherBonjour("Alice");
        System.out.println(evaluerNote(15));           // "Bien"
    }
}
```

---

## 8. La Classe String

`String` est l'une des classes les plus utilisées en Java. Attention : les Strings sont **immutables** (une modification crée un nouvel objet).

```java
String prenom = "Alice";
String nom = "Dupont";

// Concaténation
String nomComplet = prenom + " " + nom;      // "Alice Dupont"
String message = String.format("Bonjour %s, vous avez %d ans", prenom, 25);

// Java 15+ : Text Blocks (chaînes multi-lignes)
String json = """
        {
            "nom": "Alice",
            "age": 25
        }
        """;

// Méthodes courantes
System.out.println(prenom.length());           // 5
System.out.println(prenom.toUpperCase());      // "ALICE"
System.out.println(prenom.toLowerCase());      // "alice"
System.out.println(prenom.charAt(0));          // 'A'
System.out.println(prenom.substring(1, 3));    // "li"
System.out.println(prenom.contains("lic"));    // true
System.out.println(prenom.startsWith("Al"));   // true
System.out.println(prenom.endsWith("ce"));     // true
System.out.println(prenom.indexOf("i"));       // 2
System.out.println(prenom.replace("A", "E")); // "Elice"
System.out.println("  hello  ".trim());        // "hello"
System.out.println("  hello  ".strip());       // "hello" (Java 11+, gère Unicode)
System.out.println(prenom.isEmpty());          // false
System.out.println("".isBlank());             // true  (Java 11+)
System.out.println("   ".isBlank());          // true

// Diviser une chaîne
String csv = "Alice,Bob,Claire,David";
String[] noms = csv.split(",");   // ["Alice", "Bob", "Claire", "David"]
for (String n : noms) {
    System.out.println(n);
}

// Joindre des chaînes
String rejointe = String.join(", ", "Alice", "Bob", "Claire"); // "Alice, Bob, Claire"

// Comparer des chaînes
String s1 = "hello";
String s2 = "HELLO";
System.out.println(s1.equals(s2));               // false
System.out.println(s1.equalsIgnoreCase(s2));     // true
System.out.println(s1.compareTo(s2));            // positif (h > H en ASCII)

// Convertir entre types et String
int n = 42;
String s = String.valueOf(n);       // "42"
String s2 = Integer.toString(n);    // "42"
int parsed = Integer.parseInt("42"); // 42
double d = Double.parseDouble("3.14"); // 3.14

// StringBuilder : pour construire des chaînes efficacement dans une boucle
StringBuilder sb = new StringBuilder();
for (int i = 1; i <= 5; i++) {
    sb.append("Item ").append(i).append("\n");
}
System.out.println(sb.toString());
```

---

## 9. Tableaux

```java
// Déclaration et initialisation
int[] notes = new int[5];         // Tableau de 5 entiers (initialisés à 0)
notes[0] = 18;
notes[1] = 14;

int[] notesDirect = {18, 14, 12, 16, 10};  // Initialisation directe

String[] prenoms = {"Alice", "Bob", "Claire"};

// Accès
System.out.println(notesDirect[0]);           // 18
System.out.println(notesDirect.length);       // 5
System.out.println(notesDirect[notesDirect.length - 1]); // 10 (dernier)

// Parcourir un tableau
for (int i = 0; i < notes.length; i++) {
    System.out.println("Note " + i + " : " + notes[i]);
}

// For-each (plus lisible)
for (int note : notesDirect) {
    System.out.println(note);
}

// Tableaux 2D
int[][] grille = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
System.out.println(grille[1][2]); // 6 (ligne 1, colonne 2)

// Utilitaires (java.util.Arrays)
import java.util.Arrays;

int[] nombres = {3, 1, 4, 1, 5, 9, 2, 6};
Arrays.sort(nombres);                           // Tri en place
System.out.println(Arrays.toString(nombres));   // [1, 1, 2, 3, 4, 5, 6, 9]

int[] copie = Arrays.copyOf(nombres, nombres.length);
int[] tranche = Arrays.copyOfRange(nombres, 2, 5); // Indices 2 à 4
```

---

## 10. Collections — List et Map

Les collections sont plus flexibles que les tableaux (taille dynamique).

### List (ArrayList)

```java
import java.util.ArrayList;
import java.util.List;

// Créer une liste
List<String> prenoms = new ArrayList<>();

// Ajouter des éléments
prenoms.add("Alice");
prenoms.add("Bob");
prenoms.add("Claire");
prenoms.add(1, "David"); // Insérer à l'index 1

// Lire
System.out.println(prenoms.get(0));    // "Alice"
System.out.println(prenoms.size());    // 4
System.out.println(prenoms.contains("Bob")); // true
System.out.println(prenoms.indexOf("Claire")); // 2

// Modifier
prenoms.set(0, "Emma");  // Remplacer à l'index 0

// Supprimer
prenoms.remove("Bob");         // Par valeur
prenoms.remove(0);             // Par index

// Parcourir
for (String prenom : prenoms) {
    System.out.println(prenom);
}

// Initialisation rapide (Java 9+) — liste immuable
List<String> couleurs = List.of("rouge", "vert", "bleu");

// Conversion tableau ↔ liste
String[] tableau = {"a", "b", "c"};
List<String> liste = new ArrayList<>(Arrays.asList(tableau));
String[] retourTableau = liste.toArray(new String[0]);
```

### Map (HashMap)

```java
import java.util.HashMap;
import java.util.Map;

// Créer une map (clé → valeur)
Map<String, Integer> ages = new HashMap<>();

// Ajouter
ages.put("Alice", 25);
ages.put("Bob", 32);
ages.put("Claire", 28);

// Lire
System.out.println(ages.get("Alice"));          // 25
System.out.println(ages.get("Inconnu"));        // null
System.out.println(ages.getOrDefault("Inconnu", 0)); // 0

// Vérifier
System.out.println(ages.containsKey("Bob"));    // true
System.out.println(ages.containsValue(32));     // true
System.out.println(ages.size());                // 3

// Modifier et supprimer
ages.put("Alice", 26);     // Mettre à jour
ages.remove("Bob");         // Supprimer

// Parcourir
for (Map.Entry<String, Integer> entree : ages.entrySet()) {
    System.out.println(entree.getKey() + " → " + entree.getValue());
}

// Parcourir avec forEach (Java 8+)
ages.forEach((nom, age) -> System.out.println(nom + " : " + age));

// Initialisation rapide (Java 9+)
Map<String, String> capitales = Map.of(
    "France", "Paris",
    "Allemagne", "Berlin",
    "Espagne", "Madrid"
);
```

---

## 11. Gestion des Exceptions

```java
// try-catch-finally
public static int diviser(int a, int b) {
    try {
        return a / b;
    } catch (ArithmeticException e) {
        System.err.println("Erreur : " + e.getMessage()); // / by zero
        return 0;
    } finally {
        System.out.println("Bloc finally toujours exécuté");
    }
}

// Capturer plusieurs exceptions
public static void lireFichier(String chemin) {
    try {
        // Code susceptible de lancer des exceptions
        var fichier = new java.io.FileReader(chemin);
        // ...
    } catch (java.io.FileNotFoundException e) {
        System.err.println("Fichier introuvable : " + chemin);
    } catch (java.io.IOException e) {
        System.err.println("Erreur de lecture : " + e.getMessage());
    }
}

// Lancer une exception
public static void validerAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("L'âge ne peut pas être négatif : " + age);
    }
    if (age > 150) {
        throw new IllegalArgumentException("L'âge semble invalide : " + age);
    }
}

// Exceptions courantes
// NullPointerException  — accès à une référence null
// ArrayIndexOutOfBoundsException — index hors des limites
// ClassCastException    — conversion de type impossible
// NumberFormatException — Integer.parseInt("abc")
// IllegalArgumentException — argument invalide
// IllegalStateException    — état incohérent

// try-with-resources (fermeture automatique des ressources)
try (var reader = new java.io.BufferedReader(new java.io.FileReader("fichier.txt"))) {
    String ligne;
    while ((ligne = reader.readLine()) != null) {
        System.out.println(ligne);
    }
} catch (java.io.IOException e) {
    e.printStackTrace();
}
```

---

## 12. Nouveautés Java 17 à Connaître

```java
// Records (Java 16) — classes de données immuables concises
public record Utilisateur(String nom, String email, int age) {}

var u = new Utilisateur("Alice", "alice@exemple.com", 25);
System.out.println(u.nom());    // "Alice"
System.out.println(u.email());  // "alice@exemple.com"
System.out.println(u);          // Utilisateur[nom=Alice, email=alice@exemple.com, age=25]

// Text Blocks (Java 15)
String sql = """
        SELECT u.nom, u.email
        FROM utilisateurs u
        WHERE u.ville = 'Paris'
        ORDER BY u.nom;
        """;

// Pattern Matching pour instanceof (Java 16)
Object obj = "Bonjour";
// Ancienne façon
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
// Nouvelle façon
if (obj instanceof String s) {
    System.out.println(s.length()); // s est directement disponible
}

// Switch expressions (Java 14)
int jour = 3;
String nomJour = switch (jour) {
    case 1 -> "Lundi";
    case 2 -> "Mardi";
    case 3 -> "Mercredi";
    case 4 -> "Jeudi";
    case 5 -> "Vendredi";
    default -> "Week-end";
};
```

---

## Récapitulatif

| Concept | Java | Équivalent JS |
|---------|------|---------------|
| Variable | `int age = 25;` | `let age = 25;` |
| Constante | `final int MAX = 10;` | `const MAX = 10;` |
| Type inféré | `var x = 42;` | `let x = 42;` |
| Méthode | `public static int f(int a) { return a; }` | `const f = (a) => a;` |
| Chaîne | `"hello".length()` | `"hello".length` |
| Tableau fixe | `int[] t = {1,2,3};` | Pas d'équivalent direct |
| Liste dynamique | `List<String> l = new ArrayList<>();` | `const l = [];` |
| Map | `Map<String,Integer> m = new HashMap<>();` | `const m = {};` |
| Exception | `throw new IllegalArgumentException("msg")` | `throw new Error("msg")` |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
