# Exercices — Programmation Orientée Objet

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Choisissez votre langage** : Java ou TypeScript (les deux sont proposés)

---

## Exercice 1 — Encapsulation : Compte Bancaire

**Objectif** : Concevoir une classe avec état protégé et interface publique contrôlée.

Implémentez une classe `CompteBancaire` avec :
- `iban` (lecture seule, défini à la création)
- `solde` (privé, modifiable uniquement via les méthodes)
- `dateOuverture` (lecture seule)
- `deposer(montant)` : lève une exception si montant ≤ 0
- `retirer(montant)` : lève une exception si montant ≤ 0 ou solde insuffisant
- `virer(montant, compteDestination)` : effectue un virement vers un autre compte
- `getSolde()` : retourne le solde
- `toString()` : `IBAN : FR76... — Solde : 1250.00€`

**Tests à passer :**
```java
CompteBancaire c1 = new CompteBancaire("FR7612345678901234567890143", 1000.0);
CompteBancaire c2 = new CompteBancaire("FR7698765432109876543210987", 500.0);

c1.deposer(250.0);         // solde c1 : 1250
c1.virer(300.0, c2);       // solde c1 : 950, solde c2 : 800
c2.retirer(100.0);         // solde c2 : 700

c1.retirer(2000.0);        // Exception : Solde insuffisant
c1.deposer(-50.0);         // Exception : Montant invalide
```

<details>
<summary>Solution Java</summary>

```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class CompteBancaire {
    private final String iban;
    private double solde;
    private final LocalDate dateOuverture;
    private final List<String> historique = new ArrayList<>();

    public CompteBancaire(String iban, double soldeInitial) {
        if (soldeInitial < 0) throw new IllegalArgumentException("Solde initial invalide");
        this.iban = iban;
        this.solde = soldeInitial;
        this.dateOuverture = LocalDate.now();
    }

    public void deposer(double montant) {
        if (montant <= 0) throw new IllegalArgumentException("Montant invalide : " + montant);
        solde += montant;
        historique.add(String.format("Dépôt : +%.2f€ — Solde : %.2f€", montant, solde));
    }

    public void retirer(double montant) {
        if (montant <= 0) throw new IllegalArgumentException("Montant invalide : " + montant);
        if (montant > solde) throw new IllegalStateException("Solde insuffisant");
        solde -= montant;
        historique.add(String.format("Retrait : -%.2f€ — Solde : %.2f€", montant, solde));
    }

    public void virer(double montant, CompteBancaire destination) {
        this.retirer(montant);
        destination.deposer(montant);
        historique.add(String.format("Virement vers %s : -%.2f€", destination.iban, montant));
    }

    public double getSolde() { return solde; }
    public String getIban() { return iban; }
    public List<String> getHistorique() { return Collections.unmodifiableList(historique); }

    @Override
    public String toString() {
        return String.format("IBAN : %s — Solde : %.2f€", iban, solde);
    }

    public static void main(String[] args) {
        CompteBancaire c1 = new CompteBancaire("FR7612345678901234567890143", 1000.0);
        CompteBancaire c2 = new CompteBancaire("FR7698765432109876543210987", 500.0);

        c1.deposer(250.0);
        c1.virer(300.0, c2);
        c2.retirer(100.0);

        System.out.println(c1); // 950
        System.out.println(c2); // 700

        try {
            c1.retirer(2000.0);
        } catch (IllegalStateException e) {
            System.out.println("Erreur : " + e.getMessage()); // Solde insuffisant
        }
    }
}
```
</details>

<details>
<summary>Solution TypeScript</summary>

```typescript
class CompteBancaire {
    private solde: number;
    private readonly dateOuverture: Date;
    private readonly historique: string[] = [];

    constructor(
        private readonly iban: string,
        soldeInitial: number
    ) {
        if (soldeInitial < 0) throw new Error("Solde initial invalide");
        this.solde = soldeInitial;
        this.dateOuverture = new Date();
    }

    deposer(montant: number): void {
        if (montant <= 0) throw new Error(`Montant invalide : ${montant}`);
        this.solde += montant;
        this.historique.push(`Dépôt : +${montant.toFixed(2)}€ — Solde : ${this.solde.toFixed(2)}€`);
    }

    retirer(montant: number): void {
        if (montant <= 0) throw new Error(`Montant invalide : ${montant}`);
        if (montant > this.solde) throw new Error("Solde insuffisant");
        this.solde -= montant;
        this.historique.push(`Retrait : -${montant.toFixed(2)}€ — Solde : ${this.solde.toFixed(2)}€`);
    }

    virer(montant: number, destination: CompteBancaire): void {
        this.retirer(montant);
        destination.deposer(montant);
    }

    get soldeActuel(): number { return this.solde; }
    get operations(): readonly string[] { return this.historique; }

    toString(): string {
        return `IBAN : ${this.iban} — Solde : ${this.solde.toFixed(2)}€`;
    }
}
```
</details>

---

## Exercice 2 — Héritage et Polymorphisme : Catalogue de Véhicules

**Objectif** : Concevoir une hiérarchie de classes.

```
Vehicule (abstract)
├── VehiculeTerre (abstract)
│   ├── Voiture
│   └── Moto
└── VehiculeAir (abstract)
    └── Avion
```

Chaque véhicule a :
- `marque`, `modele`, `annee`, `vitesseMax` (km/h)
- `decrire()` : méthode abstraite
- `calculerAgeVehicule()` : méthode concrète (année courante - annee)

`VehiculeTerre` ajoute : `nombreRoues`
`VehiculeAir` ajoute : `altitudeMaximale` (mètres)

`Voiture` ajoute : `nombrePortes`, surcharge `decrire()`
`Moto` ajoute : `typeMoto` ("sportive" | "custom" | "enduro"), surcharge `decrire()`
`Avion` ajoute : `nombreMoteurs`, surcharge `decrire()`

Créez une liste de véhicules mixtes et affichez leurs descriptions avec une seule boucle.

<details>
<summary>Solution Java</summary>

```java
import java.util.List;

public abstract class Vehicule {
    protected String marque;
    protected String modele;
    protected int annee;
    protected int vitesseMax;

    public Vehicule(String marque, String modele, int annee, int vitesseMax) {
        this.marque = marque;
        this.modele = modele;
        this.annee = annee;
        this.vitesseMax = vitesseMax;
    }

    public abstract String decrire();

    public int calculerAge() {
        return 2026 - annee;
    }
}

abstract class VehiculeTerre extends Vehicule {
    protected int nombreRoues;
    public VehiculeTerre(String marque, String modele, int annee, int vitesse, int roues) {
        super(marque, modele, annee, vitesse);
        this.nombreRoues = roues;
    }
}

abstract class VehiculeAir extends Vehicule {
    protected int altitudeMax;
    public VehiculeAir(String marque, String modele, int annee, int vitesse, int altitude) {
        super(marque, modele, annee, vitesse);
        this.altitudeMax = altitude;
    }
}

class Voiture extends VehiculeTerre {
    private int nombrePortes;
    public Voiture(String marque, String modele, int annee, int vitesse, int portes) {
        super(marque, modele, annee, vitesse, 4);
        this.nombrePortes = portes;
    }

    @Override
    public String decrire() {
        return String.format("Voiture %s %s (%d) — %d portes — %d km/h — %d ans",
            marque, modele, annee, nombrePortes, vitesseMax, calculerAge());
    }
}

class Moto extends VehiculeTerre {
    private String type;
    public Moto(String marque, String modele, int annee, int vitesse, String type) {
        super(marque, modele, annee, vitesse, 2);
        this.type = type;
    }

    @Override
    public String decrire() {
        return String.format("Moto %s (%s) %s %s — %d km/h",
            type, marque, modele, annee, vitesseMax);
    }
}

class Avion extends VehiculeAir {
    private int nombreMoteurs;
    public Avion(String marque, String modele, int annee, int vitesse, int alt, int moteurs) {
        super(marque, modele, annee, vitesse, alt);
        this.nombreMoteurs = moteurs;
    }

    @Override
    public String decrire() {
        return String.format("Avion %s %s (%d) — %d moteurs — %d km/h — altitude max %dm",
            marque, modele, annee, nombreMoteurs, vitesseMax, altitudeMax);
    }
}

class Main {
    public static void main(String[] args) {
        List<Vehicule> flotte = List.of(
            new Voiture("Peugeot", "308", 2022, 210, 5),
            new Moto("Honda", "CBR600RR", 2023, 260, "sportive"),
            new Avion("Airbus", "A320", 2019, 900, 12500, 2),
            new Voiture("Tesla", "Model 3", 2024, 250, 4)
        );

        flotte.forEach(v -> System.out.println(v.decrire()));
    }
}
```
</details>

---

## Exercice 3 — Interfaces : Système de Notifications

**Objectif** : Utiliser les interfaces pour définir un contrat, et le polymorphisme pour les interchangeabilité.

Implémentez un système de notifications avec :

```java
interface ServiceNotification {
    void envoyer(String destinataire, String sujet, String corps);
    boolean estDisponible();
    String getTypeService();
}
```

Implémentez trois classes : `ServiceEmail`, `ServiceSMS`, `ServicePush`

Créez un `GestionnaireNotifications` qui :
- Contient une liste de services
- `notifierTous(...)` : envoie la notification via tous les services disponibles
- `notifierVia(type, ...)` : envoie via le service du type spécifié

<details>
<summary>Solution Java</summary>

```java
import java.util.ArrayList;
import java.util.List;

interface ServiceNotification {
    void envoyer(String destinataire, String sujet, String corps);
    boolean estDisponible();
    String getTypeService();
}

class ServiceEmail implements ServiceNotification {
    private boolean actif;
    public ServiceEmail(boolean actif) { this.actif = actif; }

    @Override
    public void envoyer(String dest, String sujet, String corps) {
        System.out.printf("[EMAIL] À : %s | Sujet : %s | Corps : %s%n", dest, sujet, corps);
    }
    @Override
    public boolean estDisponible() { return actif; }
    @Override
    public String getTypeService() { return "EMAIL"; }
}

class ServiceSMS implements ServiceNotification {
    @Override
    public void envoyer(String dest, String sujet, String corps) {
        System.out.printf("[SMS] À : %s | %s%n", dest, corps.substring(0, Math.min(160, corps.length())));
    }
    @Override
    public boolean estDisponible() { return true; }
    @Override
    public String getTypeService() { return "SMS"; }
}

class ServicePush implements ServiceNotification {
    private boolean serveurOperationnel;
    public ServicePush(boolean operationnel) { this.serveurOperationnel = operationnel; }

    @Override
    public void envoyer(String dest, String sujet, String corps) {
        System.out.printf("[PUSH] Appareil : %s | Titre : %s%n", dest, sujet);
    }
    @Override
    public boolean estDisponible() { return serveurOperationnel; }
    @Override
    public String getTypeService() { return "PUSH"; }
}

class GestionnaireNotifications {
    private List<ServiceNotification> services = new ArrayList<>();

    public void ajouterService(ServiceNotification service) {
        services.add(service);
    }

    public void notifierTous(String destinataire, String sujet, String corps) {
        System.out.println("--- Notification via tous les services ---");
        for (ServiceNotification s : services) {
            if (s.estDisponible()) {
                s.envoyer(destinataire, sujet, corps);
            } else {
                System.out.println("[" + s.getTypeService() + "] Service indisponible — ignoré");
            }
        }
    }

    public void notifierVia(String type, String destinataire, String sujet, String corps) {
        for (ServiceNotification s : services) {
            if (s.getTypeService().equals(type)) {
                if (s.estDisponible()) s.envoyer(destinataire, sujet, corps);
                else System.out.println("Service " + type + " indisponible");
                return;
            }
        }
        System.out.println("Service inconnu : " + type);
    }
}

class Main {
    public static void main(String[] args) {
        GestionnaireNotifications gn = new GestionnaireNotifications();
        gn.ajouterService(new ServiceEmail(true));
        gn.ajouterService(new ServiceSMS());
        gn.ajouterService(new ServicePush(false)); // serveur hors ligne

        gn.notifierTous("alice@exemple.com", "Commande expédiée", "Votre colis est en route !");
        System.out.println();
        gn.notifierVia("SMS", "+33612345678", "Alerte", "Connexion depuis un nouvel appareil");
    }
}
```
</details>

---

## Exercice 4 — Composition et Pattern Strategy

**Objectif** : Appliquer la composition et le pattern Strategy pour créer un moteur de calcul de prix flexible.

Implémentez un système de calcul du prix final d'un produit avec :
- Interface `StrategieRemise` avec méthode `appliquer(double prix): double`
- `SansRemise` — retourne le prix tel quel
- `RemisePourcentage(double pct)` — ex: 20% de remise
- `RemiseMontantFixe(double montant)` — ex: -10€
- `RemiseSoldes(double pct, double plafond)` — remise en % avec plafond max

Classe `PrixCalculateur` qui :
- Reçoit une `StrategieRemise` (composition)
- Applique la TVA (20%) après la remise
- Peut changer de stratégie dynamiquement
- Affiche un récapitulatif : prix original, remise, prix HT, TVA, prix TTC

<details>
<summary>Solution TypeScript</summary>

```typescript
interface StrategieRemise {
    appliquer(prix: number): number;
    description(): string;
}

class SansRemise implements StrategieRemise {
    appliquer(prix: number): number { return prix; }
    description(): string { return "Aucune remise"; }
}

class RemisePourcentage implements StrategieRemise {
    constructor(private pct: number) {}
    appliquer(prix: number): number { return prix * (1 - this.pct / 100); }
    description(): string { return `Remise ${this.pct}%`; }
}

class RemiseMontantFixe implements StrategieRemise {
    constructor(private montant: number) {}
    appliquer(prix: number): number { return Math.max(0, prix - this.montant); }
    description(): string { return `Remise -${this.montant}€`; }
}

class RemiseSoldes implements StrategieRemise {
    constructor(private pct: number, private plafond: number) {}
    appliquer(prix: number): number {
        const remise = Math.min(prix * this.pct / 100, this.plafond);
        return prix - remise;
    }
    description(): string { return `Soldes ${this.pct}% (max ${this.plafond}€)`; }
}

class PrixCalculateur {
    private readonly TVA = 0.20;

    constructor(private strategie: StrategieRemise) {}

    changerStrategie(strategie: StrategieRemise): void {
        this.strategie = strategie;
    }

    calculer(prixOriginal: number): void {
        const prixApresRemise = this.strategie.appliquer(prixOriginal);
        const montantTVA = prixApresRemise * this.TVA;
        const prixTTC = prixApresRemise + montantTVA;
        const remise = prixOriginal - prixApresRemise;

        console.log(`\n--- Récapitulatif (${this.strategie.description()}) ---`);
        console.log(`Prix original  : ${prixOriginal.toFixed(2)}€`);
        console.log(`Remise         : -${remise.toFixed(2)}€`);
        console.log(`Prix HT        : ${prixApresRemise.toFixed(2)}€`);
        console.log(`TVA (20%)      : ${montantTVA.toFixed(2)}€`);
        console.log(`Prix TTC       : ${prixTTC.toFixed(2)}€`);
    }
}

// Test
const calc = new PrixCalculateur(new SansRemise());
calc.calculer(100);

calc.changerStrategie(new RemisePourcentage(20));
calc.calculer(100); // -20€

calc.changerStrategie(new RemiseMontantFixe(15));
calc.calculer(100); // -15€

calc.changerStrategie(new RemiseSoldes(30, 25));
calc.calculer(100); // 30% mais max 25€ → -25€
```
</details>
