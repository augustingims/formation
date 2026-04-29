# Module Prérequis 08 — Programmation Orientée Objet (POO)

> **Durée estimée** : 4 heures | **Langages** : Java et TypeScript | **Niveau** : Intermédiaire
> **Prérequis** : Modules 06 (Java) et 07 (TypeScript)

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Expliquer les 4 piliers de la POO (Encapsulation, Héritage, Polymorphisme, Abstraction)
- Concevoir et implémenter des classes avec des responsabilités claires
- Utiliser l'héritage et la composition
- Définir et implémenter des interfaces et classes abstraites
- Comprendre et appliquer les principes SOLID (bases)
- Reconnaître les patterns courants (Factory, Strategy)

---

## 1. Pourquoi la POO ?

La **Programmation Orientée Objet** organise le code autour d'**objets** qui regroupent des données (attributs) et des comportements (méthodes). C'est le paradigme dominant en Java et en TypeScript/Angular.

```
Vision procédurale :          Vision POO :
─────────────────────          ──────────────────────────
données séparées du code       données + code = objet
getUtilisateur(id)             utilisateur.activer()
mettreAJourEmail(id, email)    utilisateur.changerEmail(email)
desactiverUtilisateur(id)      utilisateur.desactiver()
```

---

## 2. Les Quatre Piliers de la POO

### Pilier 1 — Encapsulation

Regrouper les données et les méthodes qui les manipulent. Protéger l'état interne avec des modificateurs d'accès.

```java
// Java
public class CompteBancaire {
    // Données privées : l'extérieur ne peut pas les modifier directement
    private final String iban;
    private double solde;
    private List<String> historique = new ArrayList<>();

    public CompteBancaire(String iban, double soldeInitial) {
        this.iban = iban;
        this.solde = soldeInitial;
    }

    // Interface publique contrôlée
    public void deposer(double montant) {
        if (montant <= 0) throw new IllegalArgumentException("Montant invalide");
        solde += montant;
        historique.add("Dépôt : +" + montant + "€");
    }

    public void retirer(double montant) {
        if (montant <= 0) throw new IllegalArgumentException("Montant invalide");
        if (montant > solde) throw new IllegalStateException("Solde insuffisant");
        solde -= montant;
        historique.add("Retrait : -" + montant + "€");
    }

    // Getter : lecture seule
    public double getSolde() { return solde; }
    public String getIban() { return iban; }
    public List<String> getHistorique() { return Collections.unmodifiableList(historique); }
}
```

```typescript
// TypeScript
class CompteBancaire {
    private solde: number;
    private readonly historique: string[] = [];

    constructor(
        private readonly iban: string,
        soldeInitial: number
    ) {
        this.solde = soldeInitial;
    }

    deposer(montant: number): void {
        if (montant <= 0) throw new Error("Montant invalide");
        this.solde += montant;
        this.historique.push(`Dépôt : +${montant}€`);
    }

    retirer(montant: number): void {
        if (montant <= 0) throw new Error("Montant invalide");
        if (montant > this.solde) throw new Error("Solde insuffisant");
        this.solde -= montant;
        this.historique.push(`Retrait : -${montant}€`);
    }

    get soldeActuel(): number { return this.solde; }
    get ibanCompte(): string { return this.iban; }
    get operationsEffectuees(): readonly string[] { return this.historique; }
}
```

**Règle** : les attributs sont `private` par défaut. Exposez uniquement ce qui doit l'être.

---

### Pilier 2 — Héritage

Une classe **enfant** hérite des attributs et méthodes de sa classe **parent** et peut les spécialiser.

```java
// Java : classe parent (superclasse)
public class Animal {
    protected String nom;
    protected int age;

    public Animal(String nom, int age) {
        this.nom = nom;
        this.age = age;
    }

    public void manger() {
        System.out.println(nom + " mange.");
    }

    public String sePresenter() {
        return "Je m'appelle " + nom + ", j'ai " + age + " ans.";
    }
}

// Classe enfant : hérite de Animal
public class Chien extends Animal {
    private String race;

    public Chien(String nom, int age, String race) {
        super(nom, age); // Appeler le constructeur parent
        this.race = race;
    }

    // Surcharge (override) d'une méthode
    @Override
    public String sePresenter() {
        return super.sePresenter() + " Je suis un " + race + ".";
    }

    // Méthode spécifique aux chiens
    public void aboyer() {
        System.out.println(nom + " : Wouf !");
    }
}

public class Chat extends Animal {
    public Chat(String nom, int age) {
        super(nom, age);
    }

    @Override
    public String sePresenter() {
        return super.sePresenter() + " Je suis un chat indépendant.";
    }

    public void ronronner() {
        System.out.println(nom + " ronronne...");
    }
}
```

**Quand utiliser l'héritage ?** Seulement quand la relation est **"est-un"** (un Chien EST un Animal). Pas pour la réutilisation de code seule → préférer la composition.

---

### Pilier 3 — Polymorphisme

Le même code peut fonctionner avec des objets de types différents grâce à un type parent commun.

```java
// Java
public class EcoleVeterinaire {
    public static void main(String[] args) {
        // Collection de type Animal : peut contenir Chien, Chat, etc.
        List<Animal> animaux = new ArrayList<>();
        animaux.add(new Chien("Rex", 3, "Berger Allemand"));
        animaux.add(new Chat("Mimi", 5));
        animaux.add(new Chien("Buddy", 2, "Golden Retriever"));

        // Le même code fonctionne pour tous les animaux
        for (Animal animal : animaux) {
            System.out.println(animal.sePresenter()); // Appelle la bonne surcharge
            animal.manger();
        }

        // instanceof pour le dispatch spécifique si nécessaire
        for (Animal animal : animaux) {
            if (animal instanceof Chien chien) {
                chien.aboyer();
            } else if (animal instanceof Chat chat) {
                chat.ronronner();
            }
        }
    }
}
```

```typescript
// TypeScript
class Animal {
    constructor(protected nom: string, protected age: number) {}
    manger(): void { console.log(`${this.nom} mange.`); }
    sePresenter(): string { return `Je m'appelle ${this.nom}, j'ai ${this.age} ans.`; }
}

class Chien extends Animal {
    constructor(nom: string, age: number, private race: string) { super(nom, age); }
    override sePresenter(): string { return `${super.sePresenter()} Je suis un ${this.race}.`; }
    aboyer(): void { console.log(`${this.nom} : Wouf !`); }
}

// Polymorphisme
const animaux: Animal[] = [new Chien("Rex", 3, "Berger"), new Chien("Buddy", 2, "Golden")];
animaux.forEach(a => console.log(a.sePresenter())); // Appelle la bonne version
```

---

### Pilier 4 — Abstraction

Masquer la complexité d'implémentation derrière une interface claire. Se fait via les **classes abstraites** et les **interfaces**.

```java
// Java : Classe abstraite (ne peut pas être instanciée directement)
public abstract class FormePlanimetrique {
    protected String couleur;

    public FormePlanimetrique(String couleur) {
        this.couleur = couleur;
    }

    // Méthode abstraite : DOIT être implémentée par les sous-classes
    public abstract double calculerAire();
    public abstract double calculerPerimetre();

    // Méthode concrète : fournie à toutes les sous-classes
    public void afficherInfos() {
        System.out.printf("%s %s — Aire : %.2f — Périmètre : %.2f%n",
            couleur, getClass().getSimpleName(), calculerAire(), calculerPerimetre());
    }
}

public class Cercle extends FormePlanimetrique {
    private double rayon;
    public Cercle(String couleur, double rayon) { super(couleur); this.rayon = rayon; }

    @Override
    public double calculerAire() { return Math.PI * rayon * rayon; }

    @Override
    public double calculerPerimetre() { return 2 * Math.PI * rayon; }
}

public class Rectangle extends FormePlanimetrique {
    private double largeur, hauteur;
    public Rectangle(String couleur, double l, double h) { super(couleur); largeur = l; hauteur = h; }

    @Override
    public double calculerAire() { return largeur * hauteur; }

    @Override
    public double calculerPerimetre() { return 2 * (largeur + hauteur); }
}
```

---

## 3. Interfaces vs Classes Abstraites

| | Interface | Classe Abstraite |
|--|-----------|-----------------|
| Instanciation | Non | Non |
| Attributs | Non (seulement constantes) | Oui |
| Méthodes concrètes | Non (sauf `default` en Java 8+) | Oui |
| Héritage multiple | Oui (une classe peut implémenter plusieurs interfaces) | Non (une seule classe mère) |
| Quand l'utiliser | Définir un contrat ("peut faire X") | Partager du code commun entre classes liées |

```java
// Java : Interface
public interface Exportable {
    String exporter();              // Méthode abstraite
    default String getFormat() {    // Méthode concrète (Java 8+)
        return "generic";
    }
}

public interface Archivable {
    void archiver(String destination);
}

// Une classe peut implémenter plusieurs interfaces
public class Rapport implements Exportable, Archivable {

    @Override
    public String exporter() {
        return "{ rapport: ... }";
    }

    @Override
    public void archiver(String destination) {
        System.out.println("Archivé dans : " + destination);
    }
}
```

```typescript
// TypeScript : Interface
interface Exportable {
    exporter(): string;
}

interface Archivable {
    archiver(destination: string): void;
}

// Classe implémentant plusieurs interfaces
class Rapport implements Exportable, Archivable {
    exporter(): string {
        return "{ rapport: ... }";
    }
    archiver(destination: string): void {
        console.log("Archivé dans :", destination);
    }
}

// Classe abstraite TypeScript
abstract class FormePlanimetrique {
    constructor(protected couleur: string) {}
    abstract calculerAire(): number;
    abstract calculerPerimetre(): number;

    afficherInfos(): void {
        console.log(`${this.couleur} — Aire : ${this.calculerAire().toFixed(2)}`);
    }
}
```

---

## 4. Composition vs Héritage

La **composition** consiste à inclure un objet dans un autre (relation "a-un"), plutôt que d'hériter (relation "est-un").

```java
// Mauvais : Héritage abusif
class Moteur extends Voiture { }  // Un moteur N'EST PAS une voiture !

// Bon : Composition
public class Moteur {
    private int puissance;
    private String carburant;

    public Moteur(int puissance, String carburant) {
        this.puissance = puissance;
        this.carburant = carburant;
    }

    public void demarrer() { System.out.println("Vrouuuum !"); }
    public int getPuissance() { return puissance; }
}

public class Voiture {
    private String marque;
    private Moteur moteur;   // La voiture A UN moteur (composition)
    private List<Roue> roues;

    public Voiture(String marque, Moteur moteur) {
        this.marque = marque;
        this.moteur = moteur;
        this.roues = List.of(new Roue(), new Roue(), new Roue(), new Roue());
    }

    public void demarrer() {
        moteur.demarrer();
        System.out.println(marque + " démarre.");
    }
}
```

**Règle pratique** : préférez la composition à l'héritage. L'héritage crée du couplage fort ; la composition est plus flexible.

---

## 5. Principes SOLID (Introduction)

Les principes SOLID guident la conception de code maintenable. Vous les verrez en détail en Java/Spring Boot.

### S — Single Responsibility Principle

Une classe = une seule responsabilité.

```java
// Mauvais : une classe qui fait tout
public class Utilisateur {
    public void sauvegarder() { /* SQL */ }     // Persistance
    public void envoyerEmail() { /* SMTP */ }    // Email
    public String formaterJson() { /* JSON */ }  // Formatage
}

// Bon : responsabilités séparées
public class Utilisateur { /* seulement les données */ }
public class UtilisateurRepository { public void sauvegarder(Utilisateur u) { } }
public class EmailService { public void envoyer(String destinataire) { } }
public class UtilisateurMapper { public String versJson(Utilisateur u) { return ""; } }
```

### O — Open/Closed Principle

Ouvert à l'extension, fermé à la modification.

```java
// Mauvais : modifier la classe pour chaque nouveau type de remise
public class CalculateurPrix {
    public double calculer(Commande commande, String typeRemise) {
        if (typeRemise.equals("VIP")) return commande.getTotal() * 0.80;
        if (typeRemise.equals("ETUDIANT")) return commande.getTotal() * 0.90;
        return commande.getTotal();
    }
}

// Bon : étendre sans modifier
public interface StrategieRemise {
    double appliquer(double montant);
}

public class RemiseVIP implements StrategieRemise {
    public double appliquer(double montant) { return montant * 0.80; }
}

public class RemiseEtudiant implements StrategieRemise {
    public double appliquer(double montant) { return montant * 0.90; }
}

public class CalculateurPrix {
    public double calculer(double montant, StrategieRemise strategie) {
        return strategie.appliquer(montant);
    }
}
// Pour ajouter une remise senior : créer RemiseSenior, sans toucher à CalculateurPrix
```

### D — Dependency Inversion Principle

Dépendre des abstractions, pas des implémentations concrètes.

```java
// Mauvais : dépend d'une implémentation concrète
public class CommandeService {
    private MySQLCommandeRepository repo = new MySQLCommandeRepository(); // Couplage fort
}

// Bon : dépend d'une interface
public class CommandeService {
    private final CommandeRepository repo; // Interface

    public CommandeService(CommandeRepository repo) { // Injection de dépendance
        this.repo = repo;
    }
}
// On peut injecter MySQLCommandeRepository, PostgreSQLCommandeRepository, ou un mock pour les tests
```

---

## 6. Design Patterns Courants

### Pattern Strategy

Encapsuler des algorithmes interchangeables.

```typescript
// TypeScript
interface StrategieCalcul {
    calculer(a: number, b: number): number;
}

class Addition implements StrategieCalcul {
    calculer(a: number, b: number): number { return a + b; }
}

class Multiplication implements StrategieCalcul {
    calculer(a: number, b: number): number { return a * b; }
}

class Calculateur {
    constructor(private strategie: StrategieCalcul) {}

    changerStrategie(strategie: StrategieCalcul): void {
        this.strategie = strategie;
    }

    executer(a: number, b: number): number {
        return this.strategie.calculer(a, b);
    }
}

const calc = new Calculateur(new Addition());
console.log(calc.executer(5, 3)); // 8
calc.changerStrategie(new Multiplication());
console.log(calc.executer(5, 3)); // 15
```

### Pattern Factory

Déléguer la création d'objets à une méthode de fabrique.

```java
// Java
public interface Notification {
    void envoyer(String destinataire, String message);
}

public class NotificationEmail implements Notification {
    public void envoyer(String dest, String msg) {
        System.out.println("Email à " + dest + " : " + msg);
    }
}

public class NotificationSMS implements Notification {
    public void envoyer(String dest, String msg) {
        System.out.println("SMS à " + dest + " : " + msg);
    }
}

public class NotificationFactory {
    public static Notification creer(String type) {
        return switch (type.toUpperCase()) {
            case "EMAIL" -> new NotificationEmail();
            case "SMS"   -> new NotificationSMS();
            default -> throw new IllegalArgumentException("Type inconnu : " + type);
        };
    }
}

// Usage
Notification notif = NotificationFactory.creer("EMAIL");
notif.envoyer("alice@exemple.com", "Votre commande est expédiée !");
```

---

## 7. Exemple Complet — Système de Paiement

Un exemple qui réunit encapsulation, héritage, polymorphisme, interfaces et composition.

```java
// Interface
public interface MoyenPaiement {
    boolean payer(double montant);
    String getNom();
}

// Implémentations
public class CarteBancaire implements MoyenPaiement {
    private String numero;
    private double plafond;
    private double utilise;

    public CarteBancaire(String numero, double plafond) {
        this.numero = numero;
        this.plafond = plafond;
    }

    @Override
    public boolean payer(double montant) {
        if (utilise + montant > plafond) {
            System.out.println("Plafond dépassé.");
            return false;
        }
        utilise += montant;
        System.out.printf("Paiement CB ****%s : %.2f€%n",
            numero.substring(numero.length() - 4), montant);
        return true;
    }

    @Override
    public String getNom() { return "Carte bancaire"; }
}

public class PaypalCompte implements MoyenPaiement {
    private String email;
    private double solde;

    public PaypalCompte(String email, double solde) {
        this.email = email;
        this.solde = solde;
    }

    @Override
    public boolean payer(double montant) {
        if (montant > solde) {
            System.out.println("Solde PayPal insuffisant.");
            return false;
        }
        solde -= montant;
        System.out.printf("Paiement PayPal (%s) : %.2f€%n", email, montant);
        return true;
    }

    @Override
    public String getNom() { return "PayPal"; }
}

// Classe utilisant le polymorphisme
public class Caisse {
    public void effectuerPaiement(MoyenPaiement moyen, double montant) {
        System.out.println("--- Paiement via " + moyen.getNom() + " ---");
        boolean succes = moyen.payer(montant);
        System.out.println(succes ? "✓ Paiement accepté" : "✗ Paiement refusé");
    }
}

// Test
public class Main {
    public static void main(String[] args) {
        Caisse caisse = new Caisse();
        MoyenPaiement cb = new CarteBancaire("1234567890123456", 500.0);
        MoyenPaiement pp = new PaypalCompte("alice@exemple.com", 200.0);

        caisse.effectuerPaiement(cb, 89.99);   // Accepté
        caisse.effectuerPaiement(pp, 299.99);  // Refusé (solde insuffisant)
        caisse.effectuerPaiement(pp, 150.00);  // Accepté
    }
}
```

---

## Récapitulatif

| Pilier | Résumé | Mot-clé |
|--------|--------|---------|
| **Encapsulation** | Protéger l'état interne, exposer une interface contrôlée | `private` / `public` |
| **Héritage** | Réutiliser et spécialiser le comportement parent | `extends` / `super` |
| **Polymorphisme** | Même code, comportements différents selon le type réel | `@Override` / virtual |
| **Abstraction** | Masquer la complexité derrière une interface claire | `abstract` / `interface` |

| Principe SOLID | Règle |
|----------------|-------|
| **S** — SRP | Une classe = une responsabilité |
| **O** — OCP | Étendre sans modifier |
| **L** — LSP | Les sous-classes sont substituables |
| **I** — ISP | Interfaces spécifiques plutôt que générales |
| **D** — DIP | Dépendre des abstractions |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
