# Exercices — Java Bases

> **Prérequis** : Avoir lu [cours.md](./cours.md) + JDK 17 installé
> **Comment tester** : `javac Exercice.java && java Exercice`

---

## Exercice 1 — Manipulation de Strings

**Objectif** : Maîtriser les méthodes de la classe String.

Écrivez une classe `AnalyseurTexte` avec les méthodes suivantes :

```java
// 1. Inverser une chaîne
public static String inverser(String texte)
// inverser("Java") → "avaJ"

// 2. Compter les voyelles (a, e, i, o, u, y — insensible à la casse)
public static int compterVoyelles(String texte)
// compterVoyelles("Formation") → 4

// 3. Vérifier si un mot est un palindrome
public static boolean estPalindrome(String mot)
// estPalindrome("kayak") → true
// estPalindrome("java")  → false

// 4. Capitaliser chaque mot d'une phrase
public static String capitaliserMots(String phrase)
// capitaliserMots("hello world java") → "Hello World Java"

// 5. Compter les occurrences d'un caractère
public static int compterOccurrences(String texte, char cible)
// compterOccurrences("banana", 'a') → 3
```

<details>
<summary>Solution</summary>

```java
public class AnalyseurTexte {

    public static String inverser(String texte) {
        return new StringBuilder(texte).reverse().toString();
    }

    public static int compterVoyelles(String texte) {
        int count = 0;
        for (char c : texte.toLowerCase().toCharArray()) {
            if ("aeiouy".indexOf(c) != -1) count++;
        }
        return count;
    }

    public static boolean estPalindrome(String mot) {
        String nettoye = mot.toLowerCase().replaceAll("[^a-z0-9]", "");
        return nettoye.equals(inverser(nettoye));
    }

    public static String capitaliserMots(String phrase) {
        String[] mots = phrase.split(" ");
        StringBuilder sb = new StringBuilder();
        for (String mot : mots) {
            if (!mot.isEmpty()) {
                sb.append(Character.toUpperCase(mot.charAt(0)))
                  .append(mot.substring(1).toLowerCase())
                  .append(" ");
            }
        }
        return sb.toString().trim();
    }

    public static int compterOccurrences(String texte, char cible) {
        int count = 0;
        for (char c : texte.toCharArray()) {
            if (c == cible) count++;
        }
        return count;
    }

    public static void main(String[] args) {
        System.out.println(inverser("Java"));                    // avaJ
        System.out.println(compterVoyelles("Formation"));        // 4
        System.out.println(estPalindrome("kayak"));              // true
        System.out.println(estPalindrome("java"));               // false
        System.out.println(capitaliserMots("hello world java")); // Hello World Java
        System.out.println(compterOccurrences("banana", 'a'));   // 3
    }
}
```
</details>

---

## Exercice 2 — Gestion d'une Liste d'Étudiants

**Objectif** : Utiliser List, Map et les boucles for-each.

Créez une classe `GestionEtudiants` qui gère une liste d'étudiants avec les opérations suivantes :

```java
// Données de départ
// nom, note (sur 20)

// 1. Ajouter des étudiants à une List<Map<String, Object>>
// 2. Calculer la moyenne de la classe
// 3. Afficher les étudiants reçus (note >= 10) triés par note décroissante
// 4. Afficher le meilleur et le moins bon étudiant
// 5. Grouper les étudiants par mention dans une Map<String, List<String>>
//    TB (>=16), B (>=14), AB (>=12), P (>=10), F (<10)
```

**Données de test :**
```java
// Alice : 18, Bob : 9, Claire : 14, David : 7,
// Emma : 16, Félix : 11, Grace : 13, Hugo : 5
```

<details>
<summary>Solution</summary>

```java
import java.util.*;

public class GestionEtudiants {

    record Etudiant(String nom, int note) {}

    public static void main(String[] args) {
        List<Etudiant> etudiants = List.of(
            new Etudiant("Alice", 18),
            new Etudiant("Bob", 9),
            new Etudiant("Claire", 14),
            new Etudiant("David", 7),
            new Etudiant("Emma", 16),
            new Etudiant("Félix", 11),
            new Etudiant("Grace", 13),
            new Etudiant("Hugo", 5)
        );

        // 2. Moyenne
        double somme = 0;
        for (Etudiant e : etudiants) somme += e.note();
        double moyenne = somme / etudiants.size();
        System.out.printf("Moyenne : %.2f%n", moyenne);

        // 3. Reçus triés par note décroissante
        List<Etudiant> recus = new ArrayList<>();
        for (Etudiant e : etudiants) {
            if (e.note() >= 10) recus.add(e);
        }
        recus.sort((a, b) -> b.note() - a.note());
        System.out.println("\nReçus :");
        for (Etudiant e : recus) {
            System.out.printf("  %s : %d/20%n", e.nom(), e.note());
        }

        // 4. Meilleur et moins bon
        Etudiant meilleur = etudiants.get(0);
        Etudiant moinsBon = etudiants.get(0);
        for (Etudiant e : etudiants) {
            if (e.note() > meilleur.note()) meilleur = e;
            if (e.note() < moinsBon.note()) moinsBon = e;
        }
        System.out.println("\nMeilleur : " + meilleur.nom() + " (" + meilleur.note() + ")");
        System.out.println("Moins bon : " + moinsBon.nom() + " (" + moinsBon.note() + ")");

        // 5. Grouper par mention
        Map<String, List<String>> groupes = new HashMap<>();
        groupes.put("TB", new ArrayList<>());
        groupes.put("B",  new ArrayList<>());
        groupes.put("AB", new ArrayList<>());
        groupes.put("P",  new ArrayList<>());
        groupes.put("F",  new ArrayList<>());

        for (Etudiant e : etudiants) {
            String mention;
            if (e.note() >= 16)      mention = "TB";
            else if (e.note() >= 14) mention = "B";
            else if (e.note() >= 12) mention = "AB";
            else if (e.note() >= 10) mention = "P";
            else                     mention = "F";
            groupes.get(mention).add(e.nom());
        }

        System.out.println("\nGroupes par mention :");
        for (Map.Entry<String, List<String>> entree : groupes.entrySet()) {
            if (!entree.getValue().isEmpty()) {
                System.out.println("  " + entree.getKey() + " : " + entree.getValue());
            }
        }
    }
}
```
</details>

---

## Exercice 3 — Gestion des Exceptions

**Objectif** : Écrire du code robuste avec les exceptions.

Créez une classe `Validateur` qui valide des données utilisateur :

```java
// Valider un email (contient @, au moins un point après @)
public static void validerEmail(String email) throws IllegalArgumentException

// Valider un mot de passe (min 8 chars, au moins 1 chiffre, 1 majuscule)
public static void validerMotDePasse(String mdp) throws IllegalArgumentException

// Valider un âge (entre 0 et 150)
public static void validerAge(int age) throws IllegalArgumentException

// Méthode principale qui valide tout et retourne un message de succès
// ou capture et affiche toutes les erreurs
public static void validerUtilisateur(String email, String mdp, int age)
```

<details>
<summary>Solution</summary>

```java
public class Validateur {

    public static void validerEmail(String email) {
        if (email == null || email.isBlank())
            throw new IllegalArgumentException("Email requis");
        if (!email.contains("@"))
            throw new IllegalArgumentException("Email invalide : manque '@'");
        String apresArobase = email.substring(email.indexOf('@') + 1);
        if (!apresArobase.contains("."))
            throw new IllegalArgumentException("Email invalide : domaine sans point");
    }

    public static void validerMotDePasse(String mdp) {
        if (mdp == null || mdp.length() < 8)
            throw new IllegalArgumentException("Mot de passe : minimum 8 caractères");
        boolean aChiffre = false, aMajuscule = false;
        for (char c : mdp.toCharArray()) {
            if (Character.isDigit(c)) aChiffre = true;
            if (Character.isUpperCase(c)) aMajuscule = true;
        }
        if (!aChiffre)
            throw new IllegalArgumentException("Mot de passe : au moins 1 chiffre requis");
        if (!aMajuscule)
            throw new IllegalArgumentException("Mot de passe : au moins 1 majuscule requise");
    }

    public static void validerAge(int age) {
        if (age < 0 || age > 150)
            throw new IllegalArgumentException("Âge invalide : " + age);
    }

    public static void validerUtilisateur(String email, String mdp, int age) {
        List<String> erreurs = new ArrayList<>();

        try { validerEmail(email); }
        catch (IllegalArgumentException e) { erreurs.add("Email : " + e.getMessage()); }

        try { validerMotDePasse(mdp); }
        catch (IllegalArgumentException e) { erreurs.add("Mot de passe : " + e.getMessage()); }

        try { validerAge(age); }
        catch (IllegalArgumentException e) { erreurs.add("Âge : " + e.getMessage()); }

        if (erreurs.isEmpty()) {
            System.out.println("Utilisateur valide !");
        } else {
            System.out.println("Erreurs de validation :");
            for (String err : erreurs) System.out.println("  - " + err);
        }
    }

    public static void main(String[] args) {
        validerUtilisateur("alice@exemple.com", "Securite1", 25);  // OK
        validerUtilisateur("emailinvalide", "court", -5);           // 3 erreurs
    }
}
```
</details>

---

## Exercice 4 — Collections Avancées

**Objectif** : Combiner List et Map pour résoudre un problème concret.

Simulez un **système de vote** : une liste de votants peuvent voter pour un candidat. Chaque votant ne peut voter qu'une seule fois.

```java
// Données :
// Candidats : ["Alice", "Bob", "Claire"]
// Votes à traiter (nom_votant, candidat) :
// ("Marie", "Alice"), ("Paul", "Bob"), ("Jean", "Alice"),
// ("Marie", "Claire"),  // Vote invalide : Marie a déjà voté
// ("Luc", "Bob"), ("Ana", "Claire"), ("Remi", "Alice")

// Résultat attendu :
// === Résultats du vote ===
// Vote de Marie pour Alice : accepté
// Vote de Paul pour Bob : accepté
// Vote de Jean pour Alice : accepté
// Vote de Marie pour Claire : REFUSÉ (a déjà voté)
// Vote de Luc pour Bob : accepté
// Vote de Ana pour Claire : accepté
// Vote de Remi pour Alice : accepté
//
// === Dépouillement ===
// Alice : 3 votes (42.9%)
// Bob   : 2 votes (28.6%)
// Claire: 2 votes (28.6%)
// Total : 7 votes valides sur 8 tentatives
// Gagnant : Alice
```

<details>
<summary>Solution</summary>

```java
import java.util.*;

public class SystemeVote {

    record Vote(String votant, String candidat) {}

    public static void main(String[] args) {
        List<String> candidats = List.of("Alice", "Bob", "Claire");
        List<Vote> votes = List.of(
            new Vote("Marie", "Alice"),
            new Vote("Paul", "Bob"),
            new Vote("Jean", "Alice"),
            new Vote("Marie", "Claire"),
            new Vote("Luc", "Bob"),
            new Vote("Ana", "Claire"),
            new Vote("Remi", "Alice")
        );

        Set<String> aDejaVote = new HashSet<>();
        Map<String, Integer> comptage = new HashMap<>();
        for (String c : candidats) comptage.put(c, 0);

        int votesValides = 0;
        System.out.println("=== Résultats du vote ===");

        for (Vote v : votes) {
            if (aDejaVote.contains(v.votant())) {
                System.out.printf("Vote de %s pour %s : REFUSÉ (a déjà voté)%n",
                    v.votant(), v.candidat());
            } else if (!comptage.containsKey(v.candidat())) {
                System.out.printf("Vote de %s pour %s : REFUSÉ (candidat inconnu)%n",
                    v.votant(), v.candidat());
            } else {
                aDejaVote.add(v.votant());
                comptage.put(v.candidat(), comptage.get(v.candidat()) + 1);
                votesValides++;
                System.out.printf("Vote de %s pour %s : accepté%n",
                    v.votant(), v.candidat());
            }
        }

        System.out.println("\n=== Dépouillement ===");
        String gagnant = "";
        int maxVotes = 0;
        for (Map.Entry<String, Integer> e : comptage.entrySet()) {
            double pct = votesValides > 0 ? (double) e.getValue() / votesValides * 100 : 0;
            System.out.printf("%-8s : %d votes (%.1f%%)%n",
                e.getKey(), e.getValue(), pct);
            if (e.getValue() > maxVotes) {
                maxVotes = e.getValue();
                gagnant = e.getKey();
            }
        }
        System.out.printf("Total : %d votes valides sur %d tentatives%n",
            votesValides, votes.size());
        System.out.println("Gagnant : " + gagnant);
    }
}
```
</details>
