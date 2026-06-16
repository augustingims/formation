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

---

## Exercice 5 — Création de Classes et Encapsulation

**Objectif** : Modéliser un compte bancaire avec encapsulation et constructeurs.

Créez une classe `CompteBancaire` avec les caractéristiques suivantes :

```java
// Champs privés : numero (String), titulaire (String), solde (double)

// Constructeur paramétré initialisant les 3 champs

// Getters : getNumero(), getTitulaire(), getSolde()

// Setter : setTitulaire(String titulaire)

// Pas de setter pour solde (lecture seule sauf via méthodes métier)

// Méthodes :
//   void deposer(double montant)    — ajoute le montant si positif
//   boolean retirer(double montant) — retire si montant positif ET solde suffisant, retourne true si OK
//   void afficherInfos()            — affiche le numéro, titulaire et solde
```

Créez une classe `BanqueTest` avec un `main` qui :
1. Crée deux comptes : "Alice" (solde 1000 €) et "Bob" (solde 500 €)
2. Effectue un dépôt de 250 € sur le compte d'Alice
3. Effectue un retrait de 100 € sur le compte de Bob
4. Tente un retrait de 2000 € sur le compte de Bob (doit échouer)
5. Affiche les informations de chaque compte

**Résultat attendu :**
```
Compte FR001 — Titulaire : Alice — Solde : 1250.0 €
Compte FR002 — Titulaire : Bob — Solde : 400.0 €
Retrait de 2000.0 € refusé (solde insuffisant)
```

<details>
<summary>Solution</summary>

```java
public class CompteBancaire {
    private String numero;
    private String titulaire;
    private double solde;

    public CompteBancaire(String numero, String titulaire, double solde) {
        this.numero = numero;
        this.titulaire = titulaire;
        this.solde = solde;
    }

    public String getNumero() { return numero; }
    public String getTitulaire() { return titulaire; }
    public double getSolde() { return solde; }

    public void setTitulaire(String titulaire) {
        this.titulaire = titulaire;
    }

    public void deposer(double montant) {
        if (montant > 0) {
            solde += montant;
        }
    }

    public boolean retirer(double montant) {
        if (montant > 0 && solde >= montant) {
            solde -= montant;
            return true;
        }
        return false;
    }

    public void afficherInfos() {
        System.out.printf("Compte %s — Titulaire : %s — Solde : %.1f €%n",
            numero, titulaire, solde);
    }
}

public class BanqueTest {
    public static void main(String[] args) {
        CompteBancaire c1 = new CompteBancaire("FR001", "Alice", 1000.0);
        CompteBancaire c2 = new CompteBancaire("FR002", "Bob", 500.0);

        c1.deposer(250);
        if (!c2.retirer(100)) {
            System.out.println("Retrait refusé");
        }
        if (!c2.retirer(2000)) {
            System.out.println("Retrait de 2000.0 € refusé (solde insuffisant)");
        }

        c1.afficherInfos();
        c2.afficherInfos();
    }
}
```
</details>

---

## Exercice 6 — Héritage

**Objectif** : Utiliser l'héritage et le polymorphisme pour modéliser une hiérarchie d'employés.

Créez les classes suivantes :

```java
// Employe (classe parente)
//   Champs : nom (String), salaireBase (double)
//   Constructeur paramétré
//   Méthode : calculerSalaire() → retourne salaireBase
//   Méthode : afficherInfos() → affiche nom et salaire

// Manager (extends Employe)
//   Champ : bonus (double)
//   Redéfinit calculerSalaire() → salaireBase + bonus
//   Redéfinit afficherInfos() → affiche nom, salaire (après bonus), et "(Manager)"

// Developpeur (extends Employe)
//   Champ : langages (List<String>)
//   Redéfinit calculerSalaire() → salaireBase + (100 * nombre de langages)
//   Redéfinit afficherInfos() → affiche nom, salaire, et "(Développeur)"
```

Dans une classe `EntrepriseTest`, créez :
- Un employé simple : "Sophie", 2400 €
- Un manager : "Pierre", 2800 €, bonus 500 €
- Deux développeurs : "Léa" (2200 €, Java, Python) et "Tom" (2100 €, JavaScript)

Stockez-les dans une `List<Employe>`, puis :
1. Affichez les infos de chacun (polymorphisme : `afficherInfos()` appelle la bonne version)
2. Calculez et affichez le salaire total de l'entreprise

**Résultat attendu :**
```
Sophie — 2400.0 € (Employé)
Pierre — 3300.0 € (Manager)
Léa — 2400.0 € (Développeur)
Tom — 2200.0 € (Développeur)
Salaire total : 10300.0 €
```

<details>
<summary>Solution</summary>

```java
import java.util.ArrayList;
import java.util.List;

public class Employe {
    protected String nom;
    protected double salaireBase;

    public Employe(String nom, double salaireBase) {
        this.nom = nom;
        this.salaireBase = salaireBase;
    }

    public double calculerSalaire() {
        return salaireBase;
    }

    public void afficherInfos() {
        System.out.println(nom + " — " + calculerSalaire() + " € (Employé)");
    }
}

public class Manager extends Employe {
    private double bonus;

    public Manager(String nom, double salaireBase, double bonus) {
        super(nom, salaireBase);
        this.bonus = bonus;
    }

    @Override
    public double calculerSalaire() {
        return salaireBase + bonus;
    }

    @Override
    public void afficherInfos() {
        System.out.println(nom + " — " + calculerSalaire() + " € (Manager)");
    }
}

public class Developpeur extends Employe {
    private List<String> langages;

    public Developpeur(String nom, double salaireBase, List<String> langages) {
        super(nom, salaireBase);
        this.langages = langages;
    }

    @Override
    public double calculerSalaire() {
        return salaireBase + (100 * langages.size());
    }

    @Override
    public void afficherInfos() {
        System.out.println(nom + " — " + calculerSalaire() + " € (Développeur)");
    }
}

public class EntrepriseTest {
    public static void main(String[] args) {
        List<Employe> equipe = new ArrayList<>();
        equipe.add(new Employe("Sophie", 2400.0));
        equipe.add(new Manager("Pierre", 2800.0, 500.0));
        equipe.add(new Developpeur("Léa", 2200.0, List.of("Java", "Python")));
        equipe.add(new Developpeur("Tom", 2100.0, List.of("JavaScript")));

        double total = 0;
        for (Employe e : equipe) {
            e.afficherInfos();
            total += e.calculerSalaire();
        }
        System.out.println("Salaire total : " + total + " €");
    }
}
```
</details>

---

## Exercice 7 — Classes Abstraites et Interfaces

**Objectif** : Combiner classe abstraite, héritage et interfaces.

Créez les éléments suivants :

```java
// Classe abstraite Forme
//   Champ : couleur (String)
//   Méthodes abstraites : double calculerAire(), double calculerPerimetre()
//   Méthode concrète : void afficherInfos() affiche la couleur, l'aire et le périmètre

// Interface Dessinable
//   Méthode : void dessiner()

// Cercle extends Forme implements Dessinable
//   Champ : rayon (double)
//   Implémente calculerAire() (π × r²) et calculerPerimetre() (2 × π × r)
//   Implémente dessiner() → affiche "Dessin d'un cercle de rayon X"

// Rectangle extends Forme implements Dessinable
//   Champs : longueur, largeur (double)
//   Implémente calculerAire() (L × l) et calculerPerimetre() (2×(L+l))
//   Implémente dessiner() → affiche "Dessin d'un rectangle L × l"

// Triangle extends Forme (PAS Dessinable)
//   Champs : base, hauteur, cote1, cote2, cote3 (double)
//   Implémente calculerAire() (base × hauteur / 2) et calculerPerimetre()
```

Dans le `main` (classe `GeometrieTest`) :
1. Créez une `List<Forme>` contenant un cercle, un rectangle et un triangle
2. Pour chaque forme, affichez ses informations
3. Si la forme est `Dessinable`, appelez aussi `dessiner()`

**Résultat attendu :**
```
Forme rouge — Aire : 78.54 — Périmètre : 31.42
Dessin d'un cercle de rayon 5.0
Forme bleue — Aire : 24.00 — Périmètre : 20.00
Dessin d'un rectangle 6.0 × 4.0
Forme verte — Aire : 12.00 — Périmètre : 16.00
```

<details>
<summary>Solution</summary>

```java
import java.util.ArrayList;
import java.util.List;

public abstract class Forme {
    protected String couleur;

    public Forme(String couleur) {
        this.couleur = couleur;
    }

    public abstract double calculerAire();
    public abstract double calculerPerimetre();

    public void afficherInfos() {
        System.out.printf("Forme %s — Aire : %.2f — Périmètre : %.2f%n",
            couleur, calculerAire(), calculerPerimetre());
    }
}

public interface Dessinable {
    void dessiner();
}

public class Cercle extends Forme implements Dessinable {
    private double rayon;

    public Cercle(String couleur, double rayon) {
        super(couleur);
        this.rayon = rayon;
    }

    @Override
    public double calculerAire() {
        return Math.PI * rayon * rayon;
    }

    @Override
    public double calculerPerimetre() {
        return 2 * Math.PI * rayon;
    }

    @Override
    public void dessiner() {
        System.out.println("Dessin d'un cercle de rayon " + rayon);
    }
}

public class Rectangle extends Forme implements Dessinable {
    private double longueur;
    private double largeur;

    public Rectangle(String couleur, double longueur, double largeur) {
        super(couleur);
        this.longueur = longueur;
        this.largeur = largeur;
    }

    @Override
    public double calculerAire() {
        return longueur * largeur;
    }

    @Override
    public double calculerPerimetre() {
        return 2 * (longueur + largeur);
    }

    @Override
    public void dessiner() {
        System.out.println("Dessin d'un rectangle " + longueur + " × " + largeur);
    }
}

public class Triangle extends Forme {
    private double base, hauteur, cote1, cote2, cote3;

    public Triangle(String couleur, double base, double hauteur,
                    double cote1, double cote2, double cote3) {
        super(couleur);
        this.base = base;
        this.hauteur = hauteur;
        this.cote1 = cote1;
        this.cote2 = cote2;
        this.cote3 = cote3;
    }

    @Override
    public double calculerAire() {
        return (base * hauteur) / 2;
    }

    @Override
    public double calculerPerimetre() {
        return cote1 + cote2 + cote3;
    }
}

public class GeometrieTest {
    public static void main(String[] args) {
        List<Forme> formes = new ArrayList<>();
        formes.add(new Cercle("rouge", 5.0));
        formes.add(new Rectangle("bleue", 6.0, 4.0));
        formes.add(new Triangle("verte", 6.0, 4.0, 5.0, 5.0, 6.0));

        for (Forme f : formes) {
            f.afficherInfos();
            if (f instanceof Dessinable d) {
                d.dessiner();
            }
        }
    }
}
```
</details>

---

## Exercice 8 — Polymorphisme

**Objectif** : Exploiter le polymorphisme à travers une interface unique.

Créez les éléments suivants :

```java
// Interface Paiement
//   Méthode : void payer(double montant)

// PaiementCarte implements Paiement
//   Champ : numeroCarte (String — affiché masqué : ****XXXX)
//   payer() affiche : "Paiement de X € par carte ****XXXX"

// PaiementPayPal implements Paiement
//   Champ : email (String)
//   payer() affiche : "Paiement de X € via PayPal (email)"

// PaiementVirement implements Paiement
//   Champ : iban (String)
//   payer() affiche : "Paiement de X € par virement (IBAN : XX...XX)"
```

Créez une classe `CaisieTest` avec :
1. Une méthode `traiterPaiement(Paiement methode, double montant)` qui appelle `payer()`
2. Un `main` qui crée un tableau de `Paiement` contenant les 3 types
3. Boucle sur le tableau pour payer 150.50 € avec chaque méthode, puis appelle `traiterPaiement` une fois de plus avec une carte

**Résultat attendu :**
```
Paiement de 150.5 € par carte ****1234
Paiement de 150.5 € via PayPal (alice@exemple.com)
Paiement de 150.5 € par virement (IBAN : FR76...)
Paiement de 99.99 € par carte ****5678
```

<details>
<summary>Solution</summary>

```java
public interface Paiement {
    void payer(double montant);
}

public class PaiementCarte implements Paiement {
    private String numeroCarte;

    public PaiementCarte(String numeroCarte) {
        this.numeroCarte = numeroCarte;
    }

    @Override
    public void payer(double montant) {
        String masque = "****" + numeroCarte.substring(numeroCarte.length() - 4);
        System.out.println("Paiement de " + montant + " € par carte " + masque);
    }
}

public class PaiementPayPal implements Paiement {
    private String email;

    public PaiementPayPal(String email) {
        this.email = email;
    }

    @Override
    public void payer(double montant) {
        System.out.println("Paiement de " + montant + " € via PayPal (" + email + ")");
    }
}

public class CaisseTest {
    public static void traiterPaiement(Paiement methode, double montant) {
        methode.payer(montant);
    }

    public static void main(String[] args) {
        Paiement[] methodes = {
            new PaiementCarte("1234567812341234"),
            new PaiementPayPal("alice@exemple.com"),
            new PaiementVirement("FR7612345678901234567890123")
        };

        for (Paiement p : methodes) {
            traiterPaiement(p, 150.50);
        }

        traiterPaiement(new PaiementCarte("9876543298765678"), 99.99);
    }
}

public class PaiementVirement implements Paiement {
    private String iban;

    public PaiementVirement(String iban) {
        this.iban = iban;
    }

    @Override
    public void payer(double montant) {
        System.out.println("Paiement de " + montant + " € par virement (IBAN : " + iban + ")");
    }
}
```
</details>
