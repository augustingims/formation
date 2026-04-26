# Module 04 — Spring Security : Sécurisation d'une API REST avec JWT

---

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

1. Expliquer les concepts fondamentaux de l'authentification et de l'autorisation dans une application Spring Boot.
2. Comprendre l'architecture interne de Spring Security (FilterChain, DelegatingFilterProxy, SecurityContext).
3. Implémenter une authentification stateless basée sur les JSON Web Tokens (JWT).
4. Configurer Spring Security 6 avec `SecurityFilterChain` (nouvelle API sans `WebSecurityConfigurerAdapter`).
5. Implémenter `UserDetailsService` et `UserDetails` pour charger les utilisateurs depuis une base de données.
6. Sécuriser les endpoints avec les rôles et les permissions (`@PreAuthorize`, `@Secured`).
7. Configurer CORS pour permettre les appels depuis une application Angular.
8. Gérer correctement les erreurs d'authentification (401 Unauthorized, 403 Forbidden).
9. Mettre en place une stratégie de Refresh Token.
10. Appliquer les bonnes pratiques de sécurité en production.

---

## 1. Concepts fondamentaux

### 1.1 Authentication vs Authorization

Ces deux concepts sont souvent confondus mais sont fondamentalement différents :

**Authentication (Authentification)**
> "Qui êtes-vous ?"

L'authentification est le processus de vérification de l'identité d'un utilisateur. Elle répond à la question : "Est-ce que cette personne est bien celle qu'elle prétend être ?"

Exemples :
- Vérifier qu'un nom d'utilisateur et un mot de passe correspondent à un enregistrement en base de données.
- Valider un token JWT.
- Vérifier un certificat client.

**Authorization (Autorisation)**
> "Qu'avez-vous le droit de faire ?"

L'autorisation est le processus de vérification des droits d'accès d'un utilisateur authentifié. Elle répond à la question : "Est-ce que cet utilisateur a le droit d'effectuer cette action ?"

Exemples :
- Un utilisateur avec le rôle `USER` peut lire ses propres données mais pas celles des autres.
- Seul un `ADMIN` peut supprimer des utilisateurs.
- Un `MANAGER` peut approuver des demandes.

**Ordre important :** L'authentification toujours **avant** l'autorisation.

---

### 1.2 Principals

Dans Spring Security, un **Principal** représente l'identité de l'entité actuellement authentifiée. C'est généralement un utilisateur, mais cela peut être un service ou une application.

Le `Principal` est accessible via :

```java
// Injection dans un controller
@GetMapping("/me")
public ResponseEntity<String> getCurrentUser(Principal principal) {
    return ResponseEntity.ok("Utilisateur connecté : " + principal.getName());
}

// Ou via le SecurityContext
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
String username = authentication.getName();
```

---

### 1.3 Granted Authorities et Roles

**GrantedAuthority** est une interface Spring Security représentant une permission accordée à un Principal.

```java
public interface GrantedAuthority extends Serializable {
    String getAuthority();
}
```

**Roles vs Authorities :**

- Un **Role** est une `GrantedAuthority` avec le préfixe `ROLE_`. Exemple : `ROLE_ADMIN`, `ROLE_USER`.
- Une **Authority** est une permission fine-grained. Exemple : `READ_PRIVILEGE`, `WRITE_PRIVILEGE`, `DELETE_USER`.

```java
// Dans UserDetails, les rôles sont retournés ainsi :
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
}
```

**Différence entre `hasRole` et `hasAuthority` :**

```java
// hasRole ajoute automatiquement le préfixe ROLE_
// Ces deux expressions sont équivalentes :
.hasRole("ADMIN")               // vérifie ROLE_ADMIN
.hasAuthority("ROLE_ADMIN")     // vérifie ROLE_ADMIN explicitement

// hasAuthority est utilisé pour les permissions fines
.hasAuthority("READ_PRIVILEGE")
```

---

## 2. Architecture Spring Security

### 2.1 Vue d'ensemble

Spring Security est basé sur une chaîne de **Servlet Filters** (filtres). Chaque requête HTTP passe à travers cette chaîne avant d'atteindre le `DispatcherServlet` de Spring MVC.

```
Client HTTP
    │
    ▼
┌─────────────────────────────────────────────────┐
│              DelegatingFilterProxy              │
│         (registered in Servlet Container)       │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│               FilterChainProxy                  │
│  (sélectionne la bonne SecurityFilterChain)     │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│            SecurityFilterChain                  │
│  ┌─────────────────────────────────────────┐    │
│  │  SecurityContextPersistenceFilter       │    │
│  │  UsernamePasswordAuthenticationFilter   │    │
│  │  JwtAuthenticationFilter (custom)       │    │
│  │  ExceptionTranslationFilter             │    │
│  │  FilterSecurityInterceptor              │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
    │
    ▼
DispatcherServlet → Controller
```

### 2.2 DelegatingFilterProxy

`DelegatingFilterProxy` est un filtre Servlet standard (javax/jakarta) qui **délègue** le traitement à un bean Spring. Il fait le pont entre le conteneur de Servlet et le contexte d'application Spring.

Spring Boot enregistre automatiquement `DelegatingFilterProxy` pour vous. Vous n'avez généralement pas à vous en préoccuper.

### 2.3 FilterChainProxy

`FilterChainProxy` est le vrai point d'entrée de Spring Security. Il contient une liste de `SecurityFilterChain` et délègue la requête à la première chaîne dont le `RequestMatcher` correspond à l'URL de la requête.

### 2.4 SecurityFilterChain

`SecurityFilterChain` est une interface qui regroupe un ensemble de filtres Spring Security applicables à un ensemble d'URL.

```java
public interface SecurityFilterChain {
    boolean matches(HttpServletRequest request);
    List<Filter> getFilters();
}
```

Vous définissez votre `SecurityFilterChain` en tant que bean dans votre classe de configuration :

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    // configuration ici
    return http.build();
}
```

### 2.5 SecurityContext et SecurityContextHolder

`SecurityContext` stocke les détails de sécurité de l'utilisateur courant, notamment l'objet `Authentication`.

`SecurityContextHolder` est le mécanisme de stockage (par défaut en `ThreadLocal`).

```java
// Stocker l'authentification (fait par les filtres)
SecurityContext context = SecurityContextHolder.createEmptyContext();
Authentication auth = new UsernamePasswordAuthenticationToken(userDetails, null, authorities);
context.setAuthentication(auth);
SecurityContextHolder.setContext(context);

// Lire l'authentification courante
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
UserDetails userDetails = (UserDetails) authentication.getPrincipal();
```

---

## 3. JSON Web Token (JWT)

### 3.1 Qu'est-ce qu'un JWT ?

Un JWT (JSON Web Token) est un standard ouvert (RFC 7519) pour transmettre de manière sécurisée des informations entre parties sous forme d'objet JSON. Ces informations sont vérifiables car elles sont **signées numériquement**.

Un JWT se compose de **trois parties** séparées par des points (`.`) :

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyQGV4YW1wbGUuY29tIiwiaWF0IjoxNjgwMDAwMDAwLCJleHAiOjE2ODAwMDM2MDB9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
│                 HEADER                  │               PAYLOAD                                         │          SIGNATURE           │
```

#### Header (En-tête)

Le header contient le type du token et l'algorithme de signature utilisé.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Il est encodé en **Base64Url**.

#### Payload (Charge utile)

Le payload contient les **claims** (affirmations) — les données de l'utilisateur. Il existe des claims standards :

- `sub` (subject) : identifiant du sujet (généralement le username/email)
- `iat` (issued at) : date d'émission du token (timestamp Unix)
- `exp` (expiration) : date d'expiration du token
- `iss` (issuer) : émetteur du token
- `aud` (audience) : destinataire prévu

Plus des claims personnalisés :

```json
{
  "sub": "user@example.com",
  "iat": 1680000000,
  "exp": 1680003600,
  "role": "ADMIN",
  "userId": 42
}
```

**ATTENTION :** Le payload est encodé en Base64Url, **pas chiffré** ! Ne jamais stocker des données sensibles (mots de passe, numéros de carte) dans un JWT.

#### Signature

La signature garantit l'intégrité du token. Elle est calculée ainsi :

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret_key
)
```

Si quelqu'un modifie le payload, la signature ne correspondra plus et le token sera rejeté.

---

### 3.2 Dépendances Maven pour JWT

```xml
<!-- pom.xml -->
<dependencies>
    <!-- Spring Boot Security -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- JJWT - Java JWT Library -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.11.5</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.11.5</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.11.5</version>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

---

### 3.3 Configuration dans application.yml

```yaml
# application.yml
application:
  security:
    jwt:
      secret-key: 404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
      expiration: 86400000       # 24 heures en millisecondes
      refresh-token:
        expiration: 604800000    # 7 jours en millisecondes
```

---

### 3.4 Classe JwtService — Analyse complète

```java
package com.formation.security.service;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

/**
 * Service responsable de toutes les opérations liées aux JWT :
 * - Génération de tokens d'accès et de refresh tokens
 * - Validation des tokens
 * - Extraction des claims (données) depuis un token
 */
@Service
public class JwtService {

    // Clé secrète HMAC-SHA256 lue depuis application.yml
    // Cette clé doit avoir au moins 256 bits (32 caractères en hex = 64 chars)
    @Value("${application.security.jwt.secret-key}")
    private String secretKey;

    // Durée de validité du token d'accès (en millisecondes)
    @Value("${application.security.jwt.expiration}")
    private long jwtExpiration;

    // Durée de validité du refresh token (en millisecondes)
    @Value("${application.security.jwt.refresh-token.expiration}")
    private long refreshExpiration;

    // =========================================================
    //  EXTRACTION DES CLAIMS
    // =========================================================

    /**
     * Extrait le "subject" (username/email) du token.
     * Le subject est le claim standard "sub" dans le payload JWT.
     *
     * @param token le JWT en format String (header.payload.signature)
     * @return le username/email de l'utilisateur
     */
    public String extractUsername(String token) {
        // Claims::getSubject est une méthode référence qui appelle claims.getSubject()
        return extractClaim(token, Claims::getSubject);
    }

    /**
     * Méthode générique pour extraire n'importe quel claim du token.
     * Utilise le pattern Function<T,R> pour être flexible.
     *
     * @param token          le JWT
     * @param claimsResolver une fonction qui extrait le claim souhaité de l'objet Claims
     * @param <T>            le type du claim à retourner
     * @return la valeur du claim
     */
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        // 1. Extraire tous les claims du token
        final Claims claims = extractAllClaims(token);
        // 2. Appliquer la fonction fournie par l'appelant
        return claimsResolver.apply(claims);
    }

    /**
     * Parse le token JWT et retourne tous les claims du payload.
     * Lance une exception si le token est invalide ou expiré.
     *
     * @param token le JWT à parser
     * @return l'objet Claims contenant toutes les données du payload
     */
    private Claims extractAllClaims(String token) {
        return Jwts
                .parserBuilder()
                // Définit la clé de signature pour vérifier l'intégrité du token
                .setSigningKey(getSignInKey())
                .build()
                // Parse et valide le token. Lance ExpiredJwtException si expiré,
                // SignatureException si la signature est invalide.
                .parseClaimsJws(token)
                .getBody(); // getBody() retourne l'objet Claims (le payload)
    }

    // =========================================================
    //  GÉNÉRATION DE TOKENS
    // =========================================================

    /**
     * Génère un token d'accès JWT pour l'utilisateur.
     * Surcharge simple sans claims supplémentaires.
     *
     * @param userDetails les détails de l'utilisateur Spring Security
     * @return le token JWT signé
     */
    public String generateToken(UserDetails userDetails) {
        // Appel à la méthode principale avec une Map vide (pas de claims supplémentaires)
        return generateToken(new HashMap<>(), userDetails);
    }

    /**
     * Génère un token d'accès JWT avec des claims supplémentaires.
     *
     * @param extraClaims claims additionnels à inclure dans le payload
     *                    (ex: {"role": "ADMIN", "userId": 42})
     * @param userDetails les détails de l'utilisateur
     * @return le token JWT signé
     */
    public String generateToken(Map<String, Object> extraClaims, UserDetails userDetails) {
        return buildToken(extraClaims, userDetails, jwtExpiration);
    }

    /**
     * Génère un refresh token pour l'utilisateur.
     * Le refresh token a une durée de vie plus longue que le token d'accès.
     *
     * @param userDetails les détails de l'utilisateur
     * @return le refresh token JWT signé
     */
    public String generateRefreshToken(UserDetails userDetails) {
        return buildToken(new HashMap<>(), userDetails, refreshExpiration);
    }

    /**
     * Méthode centrale de construction du JWT.
     * Assemble le header, le payload et signe le tout.
     *
     * @param extraClaims claims supplémentaires à ajouter au payload
     * @param userDetails les détails de l'utilisateur (fournit le subject)
     * @param expiration  durée de validité en millisecondes
     * @return le JWT complet sous forme de String
     */
    private String buildToken(
            Map<String, Object> extraClaims,
            UserDetails userDetails,
            long expiration
    ) {
        return Jwts
                .builder()
                // setClaims() définit les claims personnalisés.
                // IMPORTANT : doit être appelé AVANT setSubject car setClaims() efface tout.
                .setClaims(extraClaims)
                // setSubject() définit le claim "sub" = l'identifiant de l'utilisateur
                .setSubject(userDetails.getUsername())
                // setIssuedAt() définit le claim "iat" = moment de création du token
                .setIssuedAt(new Date(System.currentTimeMillis()))
                // setExpiration() définit le claim "exp" = moment d'expiration
                .setExpiration(new Date(System.currentTimeMillis() + expiration))
                // signWith() signe le token avec notre clé secrète en HMAC-SHA256
                .signWith(getSignInKey(), SignatureAlgorithm.HS256)
                // compact() assemble tout et retourne la String finale
                // format : Base64(header).Base64(payload).signature
                .compact();
    }

    // =========================================================
    //  VALIDATION DU TOKEN
    // =========================================================

    /**
     * Valide un token JWT en vérifiant :
     * 1. Que le username dans le token correspond à l'utilisateur fourni
     * 2. Que le token n'est pas expiré
     *
     * @param token       le JWT à valider
     * @param userDetails les détails de l'utilisateur attendu
     * @return true si le token est valide, false sinon
     */
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        // Le token est valide si :
        // - le username du token correspond à l'username de l'utilisateur chargé depuis la DB
        // - ET le token n'est pas expiré
        return (username.equals(userDetails.getUsername())) && !isTokenExpired(token);
    }

    /**
     * Vérifie si le token est expiré.
     *
     * @param token le JWT à vérifier
     * @return true si le token est expiré
     */
    private boolean isTokenExpired(String token) {
        // Extrait la date d'expiration et vérifie qu'elle est dans le passé
        return extractExpiration(token).before(new Date());
    }

    /**
     * Extrait la date d'expiration du token.
     *
     * @param token le JWT
     * @return la date d'expiration
     */
    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    // =========================================================
    //  UTILITAIRES
    // =========================================================

    /**
     * Décode la clé secrète depuis sa représentation hexadécimale
     * et la transforme en objet Key utilisable pour signer/vérifier.
     *
     * @return la clé HMAC-SHA256
     */
    private Key getSignInKey() {
        // Décode la clé hexadécimale en tableau d'octets
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        // Crée une clé HMAC-SHA à partir des octets
        // Keys.hmacShaKeyFor() choisit automatiquement HS256, HS384 ou HS512
        // selon la longueur de la clé
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

---

### 3.5 Classe JwtAuthenticationFilter — Analyse ligne par ligne

```java
package com.formation.security.filter;

import com.formation.security.service.JwtService;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

/**
 * Filtre d'authentification JWT.
 *
 * Hérite de OncePerRequestFilter pour garantir qu'il est exécuté
 * UNE SEULE FOIS par requête HTTP (évite les doubles exécutions
 * lors des forwards/includes Servlet).
 *
 * Ce filtre intercepte TOUTES les requêtes entrantes et :
 * 1. Lit le header "Authorization"
 * 2. Extrait et valide le token JWT
 * 3. Charge l'utilisateur depuis la base de données
 * 4. Met à jour le SecurityContext si le token est valide
 */
@Component
@RequiredArgsConstructor // Lombok génère un constructeur avec tous les champs 'final'
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    // Service pour les opérations JWT (génération, validation, extraction)
    private final JwtService jwtService;

    // Service Spring Security pour charger les détails d'un utilisateur par son username
    private final UserDetailsService userDetailsService;

    /**
     * Méthode principale du filtre, appelée pour chaque requête.
     *
     * @param request     la requête HTTP entrante
     * @param response    la réponse HTTP sortante
     * @param filterChain la chaîne de filtres (pour passer au filtre suivant)
     */
    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,    // @NonNull = ne peut pas être null
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain
    ) throws ServletException, IOException {

        // ── ÉTAPE 1 : Lire le header Authorization ──────────────────────────
        // Le header Authorization a le format : "Bearer eyJhbGci..."
        final String authHeader = request.getHeader("Authorization");

        final String jwt;
        final String userEmail;

        // ── ÉTAPE 2 : Vérifier que le header est présent et commence par "Bearer " ──
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            // Pas de token JWT → passer au filtre suivant sans rien faire.
            // La requête sera ensuite rejetée par les règles d'autorisation
            // si l'endpoint est protégé.
            filterChain.doFilter(request, response);
            return; // Important : sortir de la méthode immédiatement
        }

        // ── ÉTAPE 3 : Extraire le token JWT ──────────────────────────────────
        // "Bearer " fait 7 caractères, donc on commence à l'index 7
        jwt = authHeader.substring(7);

        // ── ÉTAPE 4 : Extraire le username depuis le token ───────────────────
        // extractUsername() parse le token et retourne le claim "sub"
        // Si le token est malformé ou expiré, une exception est lancée
        userEmail = jwtService.extractUsername(jwt);

        // ── ÉTAPE 5 : Vérifier si l'utilisateur n'est pas déjà authentifié ──
        // SecurityContextHolder.getContext().getAuthentication() retourne null
        // si l'utilisateur n'est pas encore authentifié pour cette requête.
        // Si l'utilisateur est déjà authentifié, inutile de recharger depuis la DB.
        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {

            // ── ÉTAPE 6 : Charger l'utilisateur depuis la base de données ────
            // loadUserByUsername() appelle notre UserDetailsService personnalisé
            // qui fait une requête SQL pour trouver l'utilisateur par son email
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userEmail);

            // ── ÉTAPE 7 : Valider le token ───────────────────────────────────
            // isTokenValid() vérifie :
            //   - que le username dans le token == username dans la DB
            //   - que le token n'est pas expiré
            if (jwtService.isTokenValid(jwt, userDetails)) {

                // ── ÉTAPE 8 : Créer l'objet Authentication ───────────────────
                // UsernamePasswordAuthenticationToken est l'implémentation standard
                // de l'interface Authentication pour une auth par username/password.
                //
                // Paramètres :
                //   1. principal : les détails de l'utilisateur (UserDetails)
                //   2. credentials : null (on ne stocke pas le mot de passe ici)
                //   3. authorities : les rôles/permissions de l'utilisateur
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                );

                // ── ÉTAPE 9 : Ajouter les détails de la requête ──────────────
                // setDetails() enrichit l'objet d'authentification avec des infos
                // supplémentaires comme l'adresse IP et le session ID.
                // WebAuthenticationDetailsSource crée ces détails à partir de la requête HTTP.
                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                );

                // ── ÉTAPE 10 : Mettre à jour le SecurityContext ───────────────
                // C'est l'étape CRUCIALE : en plaçant l'Authentication dans le
                // SecurityContextHolder, on indique à Spring Security que cet
                // utilisateur est authentifié pour toute la durée de traitement
                // de cette requête.
                // Spring Security utilisera ces informations pour les vérifications
                // d'autorisation ultérieures (@PreAuthorize, etc.)
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        // ── ÉTAPE 11 : Passer au filtre suivant dans la chaîne ───────────────
        // Que le token soit valide ou non, on passe toujours au filtre suivant.
        // Les endpoints protégés seront de toute façon rejetés par les filtres
        // d'autorisation si le SecurityContext est vide.
        filterChain.doFilter(request, response);
    }
}
```

---

## 4. Configuration Spring Security 6

### 4.1 Vue d'ensemble

Depuis Spring Security 6 (Spring Boot 3.x), l'ancienne approche `extends WebSecurityConfigurerAdapter` est supprimée. La nouvelle approche utilise des beans déclarés dans une classe `@Configuration`.

```java
package com.formation.security.config;

import com.formation.security.filter.JwtAuthenticationFilter;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * Classe de configuration centrale de Spring Security.
 *
 * @Configuration : indique que cette classe contient des définitions de beans Spring.
 * @EnableWebSecurity : active la prise en charge de la sécurité web par Spring Security.
 *                      Importe la configuration de base de Spring Security.
 * @EnableMethodSecurity : active la sécurité au niveau des méthodes avec
 *                         @PreAuthorize, @PostAuthorize, @Secured, etc.
 */
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    // Notre filtre JWT personnalisé (sera exécuté avant UsernamePasswordAuthenticationFilter)
    private final JwtAuthenticationFilter jwtAuthFilter;

    // Notre service pour charger les utilisateurs depuis la DB
    private final UserDetailsService userDetailsService;

    /**
     * Définit la chaîne de filtres de sécurité principale.
     *
     * C'est ici que l'on configure :
     * - Quels endpoints sont publics ou protégés
     * - La politique de session (stateless pour JWT)
     * - Les filtres personnalisés
     * - La désactivation de CSRF (nécessaire pour les API REST stateless)
     *
     * @param http le builder HttpSecurity fourni par Spring
     * @return la SecurityFilterChain configurée
     */
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // ── CSRF ─────────────────────────────────────────────────────────
            // Désactive la protection CSRF (Cross-Site Request Forgery).
            //
            // Pourquoi la désactiver pour une API REST ?
            // La protection CSRF est conçue pour les applications web avec sessions.
            // Pour une API REST stateless avec JWT, le token lui-même protège déjà
            // contre les attaques CSRF car il est envoyé dans le header Authorization,
            // pas dans un cookie (qui serait vulnérable au CSRF).
            .csrf(csrf -> csrf.disable())

            // ── CORS ──────────────────────────────────────────────────────────
            // Active la configuration CORS définie dans le bean corsConfigurationSource()
            // Nécessaire pour permettre les appels depuis Angular (domaine différent)
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))

            // ── AUTORISATION DES REQUÊTES ─────────────────────────────────────
            // Définit les règles d'accès pour chaque endpoint
            .authorizeHttpRequests(auth -> auth
                // Les endpoints d'authentification sont publics (pas besoin d'être connecté)
                .requestMatchers("/api/auth/**").permitAll()
                // Les endpoints Swagger/OpenAPI sont publics en dev (à restreindre en prod !)
                .requestMatchers(
                    "/v3/api-docs/**",
                    "/swagger-ui/**",
                    "/swagger-ui.html"
                ).permitAll()
                // Les endpoints d'actuator health sont publics
                .requestMatchers("/actuator/health").permitAll()
                // Toute autre requête nécessite une authentification
                .anyRequest().authenticated()
            )

            // ── GESTION DE SESSION ────────────────────────────────────────────
            // STATELESS : Spring Security ne crée pas et ne stocke pas de sessions HTTP.
            // Chaque requête doit contenir toutes les informations d'authentification
            // (via le token JWT dans le header Authorization).
            // C'est indispensable pour une architecture RESTful.
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )

            // ── AUTHENTICATION PROVIDER ───────────────────────────────────────
            // Enregistre notre AuthenticationProvider personnalisé.
            // Spring Security l'utilisera pour valider les credentials.
            .authenticationProvider(authenticationProvider())

            // ── FILTRE JWT ────────────────────────────────────────────────────
            // Ajoute notre filtre JWT AVANT le filtre standard
            // UsernamePasswordAuthenticationFilter.
            // L'ordre est important : notre filtre doit valider le JWT avant
            // que Spring Security essaie d'authentifier via username/password.
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    /**
     * Configure le fournisseur d'authentification.
     *
     * DaoAuthenticationProvider est l'implémentation standard qui :
     * 1. Utilise un UserDetailsService pour charger l'utilisateur depuis la DB
     * 2. Utilise un PasswordEncoder pour comparer les mots de passe hashés
     *
     * @return le DaoAuthenticationProvider configuré
     */
    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        // Définit comment charger les utilisateurs
        authProvider.setUserDetailsService(userDetailsService);
        // Définit comment comparer les mots de passe (BCrypt)
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    /**
     * Expose l'AuthenticationManager en tant que bean Spring.
     *
     * L'AuthenticationManager est l'interface principale de Spring Security
     * pour l'authentification. On en a besoin dans AuthService pour authentifier
     * les utilisateurs lors du login.
     *
     * @param config la configuration d'authentification auto-configurée par Spring
     * @return l'AuthenticationManager
     */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    /**
     * Définit l'encodeur de mots de passe.
     *
     * BCrypt est l'algorithme recommandé pour hasher les mots de passe :
     * - Il est intentionnellement lent (résistant aux attaques brute-force)
     * - Il intègre un "sel" (salt) aléatoire pour chaque hash
     * - Le "strength" (4-31) contrôle le coût du calcul. 10 est un bon défaut.
     *
     * @return le BCryptPasswordEncoder
     */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(10);
    }

    /**
     * Configuration CORS pour autoriser les requêtes depuis Angular.
     *
     * @return la source de configuration CORS
     */
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        // Origines autorisées (votre application Angular)
        configuration.setAllowedOrigins(List.of("http://localhost:4200", "https://votreapp.com"));
        // Méthodes HTTP autorisées
        configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        // Headers autorisés dans les requêtes entrantes
        configuration.setAllowedHeaders(List.of("Authorization", "Content-Type", "Accept"));
        // Autorise l'envoi de cookies/credentials cross-origin
        configuration.setAllowCredentials(true);
        // Durée de cache du pre-flight (en secondes)
        configuration.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        // Applique cette configuration à toutes les URLs
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}
```

---

## 5. UserDetails et UserDetailsService

### 5.1 L'interface UserDetails

`UserDetails` est une interface centrale de Spring Security qui encapsule les informations d'un utilisateur :

```java
public interface UserDetails extends Serializable {
    Collection<? extends GrantedAuthority> getAuthorities(); // rôles/permissions
    String getPassword();        // mot de passe (hashé)
    String getUsername();        // identifiant unique (username ou email)
    boolean isAccountNonExpired();    // compte non expiré
    boolean isAccountNonLocked();     // compte non verrouillé
    boolean isCredentialsNonExpired();// credentials non expirés
    boolean isEnabled();              // compte actif
}
```

### 5.2 Entité User implémentant UserDetails

```java
package com.formation.security.model;

import jakarta.persistence.*;
import lombok.*;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.List;

/**
 * Entité JPA représentant un utilisateur de l'application.
 *
 * Cette classe implémente UserDetails pour pouvoir être utilisée
 * directement par Spring Security sans couche de conversion.
 *
 * @Entity : indique que cette classe est une entité JPA mappée en base de données
 * @Table : spécifie le nom de la table (par défaut = nom de la classe en minuscules)
 */
@Entity
@Table(name = "users")
@Data           // Lombok : génère getters, setters, equals, hashCode, toString
@Builder        // Lombok : génère un builder pattern
@NoArgsConstructor  // Lombok : constructeur sans argument (requis par JPA)
@AllArgsConstructor // Lombok : constructeur avec tous les arguments
public class User implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    // Prénom de l'utilisateur
    private String firstName;

    // Nom de famille
    private String lastName;

    // Email unique utilisé comme identifiant de connexion
    @Column(unique = true, nullable = false)
    private String email;

    // Mot de passe HASHÉ (jamais en clair en base de données !)
    @Column(nullable = false)
    private String password;

    // Rôle de l'utilisateur dans l'application
    // @Enumerated(EnumType.STRING) : stocke le nom de l'enum (ex: "ADMIN")
    // et non son ordinal (0, 1, 2...) — plus lisible et résistant aux refactorings
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;

    // =========================================================
    //  IMPLÉMENTATION DE UserDetails
    // =========================================================

    /**
     * Retourne les autorités (rôles/permissions) accordées à cet utilisateur.
     * Spring Security utilisera ces autorités pour les vérifications d'autorisation.
     *
     * @return une collection de GrantedAuthority
     */
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // SimpleGrantedAuthority est l'implémentation la plus simple de GrantedAuthority
        // Le préfixe "ROLE_" est requis par Spring Security pour les rôles
        return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
    }

    /**
     * Retourne le mot de passe hashé.
     * Spring Security l'utilisera avec le PasswordEncoder pour vérifier
     * le mot de passe lors de la connexion.
     */
    @Override
    public String getPassword() {
        return password;
    }

    /**
     * Retourne l'identifiant unique de l'utilisateur.
     * C'est cet identifiant qui sera stocké dans le claim "sub" du JWT.
     * On utilise l'email (plus unique qu'un username).
     */
    @Override
    public String getUsername() {
        return email;
    }

    // Les quatre méthodes suivantes permettent de gérer l'état du compte.
    // Pour simplifier, elles retournent toutes true (compte toujours valide).
    // En production, vous pourriez gérer des états "compte verrouillé" ou "expiré".

    @Override
    public boolean isAccountNonExpired() {
        return true; // Le compte n'expire jamais
    }

    @Override
    public boolean isAccountNonLocked() {
        return true; // Le compte n'est jamais verrouillé automatiquement
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true; // Les credentials n'expirent jamais (le JWT gère l'expiration)
    }

    @Override
    public boolean isEnabled() {
        return true; // Le compte est toujours activé
    }
}
```

### 5.3 Enum Role

```java
package com.formation.security.model;

/**
 * Enumération des rôles disponibles dans l'application.
 * Chaque rôle définit un ensemble de permissions.
 */
public enum Role {
    USER,   // Utilisateur standard avec accès limité
    ADMIN   // Administrateur avec accès complet
}
```

### 5.4 UserRepository

```java
package com.formation.security.repository;

import com.formation.security.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

/**
 * Repository JPA pour les opérations de base de données sur les utilisateurs.
 */
@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

    /**
     * Trouve un utilisateur par son email.
     * Spring Data JPA génère automatiquement la requête SQL
     * à partir du nom de la méthode.
     *
     * @param email l'email à rechercher
     * @return un Optional contenant l'utilisateur si trouvé
     */
    Optional<User> findByEmail(String email);
}
```

### 5.5 UserDetailsService personnalisé

```java
package com.formation.security.service;

import com.formation.security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

/**
 * Implémentation personnalisée de UserDetailsService.
 *
 * Spring Security appelle loadUserByUsername() pour charger l'utilisateur
 * depuis la source de données lors de l'authentification.
 *
 * En définissant ce bean, on indique à Spring Security d'utiliser
 * notre implémentation plutôt que celle par défaut (en mémoire).
 */
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    /**
     * Charge un utilisateur par son nom d'utilisateur (ici, son email).
     *
     * Cette méthode est appelée par Spring Security lors :
     * - De la validation d'un JWT (dans JwtAuthenticationFilter)
     * - De l'authentification par username/password
     *
     * @param username l'email de l'utilisateur (le "username" est l'email ici)
     * @return les détails de l'utilisateur
     * @throws UsernameNotFoundException si aucun utilisateur n'est trouvé
     */
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepository.findByEmail(username)
                .orElseThrow(() ->
                    // UsernameNotFoundException est une exception Spring Security
                    // elle sera gérée par ExceptionTranslationFilter
                    new UsernameNotFoundException("Utilisateur non trouvé avec l'email : " + username)
                );
    }
}
```

---

## 6. Endpoints d'authentification

### 6.1 DTOs (Data Transfer Objects)

```java
// AuthRequest.java - Corps de la requête de login
package com.formation.security.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * DTO pour la requête d'authentification (login).
 * Reçu dans le corps de la requête POST /api/auth/login.
 */
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthRequest {

    @Email(message = "Format d'email invalide")
    @NotBlank(message = "L'email est obligatoire")
    private String email;

    @NotBlank(message = "Le mot de passe est obligatoire")
    private String password;
}
```

```java
// RegisterRequest.java - Corps de la requête d'inscription
package com.formation.security.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.*;

/**
 * DTO pour la requête d'inscription (register).
 * Reçu dans le corps de la requête POST /api/auth/register.
 */
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class RegisterRequest {

    @NotBlank(message = "Le prénom est obligatoire")
    private String firstName;

    @NotBlank(message = "Le nom est obligatoire")
    private String lastName;

    @Email(message = "Format d'email invalide")
    @NotBlank(message = "L'email est obligatoire")
    private String email;

    @NotBlank(message = "Le mot de passe est obligatoire")
    @Size(min = 8, message = "Le mot de passe doit contenir au moins 8 caractères")
    private String password;
}
```

```java
// AuthResponse.java - Corps de la réponse d'authentification
package com.formation.security.dto;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.*;

/**
 * DTO pour la réponse d'authentification.
 * Retourné après un login ou register réussi.
 *
 * @JsonProperty("access_token") : nom du champ dans le JSON de réponse.
 * Utilise snake_case pour la convention API (plutôt que camelCase Java).
 */
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AuthResponse {

    @JsonProperty("access_token")
    private String accessToken;

    @JsonProperty("refresh_token")
    private String refreshToken;
}
```

### 6.2 AuthService

```java
package com.formation.security.service;

import com.formation.security.dto.AuthRequest;
import com.formation.security.dto.AuthResponse;
import com.formation.security.dto.RegisterRequest;
import com.formation.security.model.Role;
import com.formation.security.model.User;
import com.formation.security.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

/**
 * Service gérant les opérations d'authentification.
 * Fait le lien entre les controllers, la base de données et le service JWT.
 */
@Service
@RequiredArgsConstructor
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    /**
     * Inscrit un nouvel utilisateur dans le système.
     *
     * Processus :
     * 1. Créer l'entité User avec le mot de passe hashé
     * 2. Sauvegarder en base de données
     * 3. Générer un token JWT
     * 4. Retourner le token dans la réponse
     *
     * @param request les informations d'inscription
     * @return AuthResponse contenant le token JWT
     */
    public AuthResponse register(RegisterRequest request) {
        // Construire l'utilisateur avec le builder Lombok
        var user = User.builder()
                .firstName(request.getFirstName())
                .lastName(request.getLastName())
                .email(request.getEmail())
                // passwordEncoder.encode() hash le mot de passe avec BCrypt
                // Le hash résultant ressemble à : $2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.
                .password(passwordEncoder.encode(request.getPassword()))
                .role(Role.USER) // Par défaut, les nouveaux utilisateurs ont le rôle USER
                .build();

        // Sauvegarder l'utilisateur en base de données
        userRepository.save(user);

        // Générer les tokens JWT
        var jwtToken = jwtService.generateToken(user);
        var refreshToken = jwtService.generateRefreshToken(user);

        // Retourner la réponse avec les tokens
        return AuthResponse.builder()
                .accessToken(jwtToken)
                .refreshToken(refreshToken)
                .build();
    }

    /**
     * Authentifie un utilisateur existant.
     *
     * Processus :
     * 1. Authentifier via AuthenticationManager (vérifie email + mot de passe)
     * 2. Si l'authentification échoue, une exception est lancée automatiquement
     * 3. Si réussi, charger l'utilisateur et générer un token JWT
     *
     * @param request les credentials (email + mot de passe)
     * @return AuthResponse contenant le token JWT
     */
    public AuthResponse authenticate(AuthRequest request) {
        // authenticationManager.authenticate() :
        // 1. Appelle notre DaoAuthenticationProvider
        // 2. Qui appelle loadUserByUsername() pour charger l'utilisateur
        // 3. Puis compare le mot de passe fourni avec le hash en DB via passwordEncoder.matches()
        // 4. Si les credentials sont incorrects, lance BadCredentialsException
        // 5. Si le compte est désactivé, lance DisabledException
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );

        // Si on arrive ici, l'authentification a réussi
        // On charge l'utilisateur pour générer son token
        var user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(); // Ne devrait jamais se produire après l'auth réussie

        var jwtToken = jwtService.generateToken(user);
        var refreshToken = jwtService.generateRefreshToken(user);

        return AuthResponse.builder()
                .accessToken(jwtToken)
                .refreshToken(refreshToken)
                .build();
    }
}
```

### 6.3 AuthController

```java
package com.formation.security.controller;

import com.formation.security.dto.AuthRequest;
import com.formation.security.dto.AuthResponse;
import com.formation.security.dto.RegisterRequest;
import com.formation.security.service.AuthService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Controller gérant les endpoints d'authentification.
 * Ces endpoints sont accessibles sans authentification (configurés dans SecurityConfig).
 */
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;

    /**
     * Endpoint d'inscription d'un nouvel utilisateur.
     *
     * POST /api/auth/register
     * Body: { "firstName": "...", "lastName": "...", "email": "...", "password": "..." }
     *
     * @Valid : active la validation des contraintes sur RegisterRequest
     *          Lance MethodArgumentNotValidException si les contraintes ne sont pas respectées
     *
     * @param request les informations d'inscription validées
     * @return 200 OK avec le token JWT
     */
    @PostMapping("/register")
    public ResponseEntity<AuthResponse> register(
            @RequestBody @Valid RegisterRequest request
    ) {
        return ResponseEntity.ok(authService.register(request));
    }

    /**
     * Endpoint de connexion d'un utilisateur existant.
     *
     * POST /api/auth/login
     * Body: { "email": "...", "password": "..." }
     *
     * @param request les credentials de connexion
     * @return 200 OK avec le token JWT, ou 403 si les credentials sont invalides
     */
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> authenticate(
            @RequestBody @Valid AuthRequest request
    ) {
        return ResponseEntity.ok(authService.authenticate(request));
    }
}
```

---

## 7. BCryptPasswordEncoder

BCrypt est l'algorithme de hashage de mots de passe recommandé pour les applications modernes. Voici pourquoi et comment il fonctionne :

### Pourquoi BCrypt ?

| Algorithme | Problème |
|-----------|---------|
| MD5 | Trop rapide → facile à brute-forcer |
| SHA-256 | Trop rapide → tables arc-en-ciel disponibles |
| BCrypt | Intentionnellement lent + sel intégré |

### Comment fonctionne BCrypt ?

```
mot_de_passe + sel_aléatoire → bcrypt(cost=10) → hash unique
```

Le hash ressemble à : `$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8.`

- `$2a$` : version de l'algorithme
- `10$` : facteur de coût (2^10 = 1024 itérations)
- `EblZqNptyYvcLm/VwDCVAu` : le sel (22 caractères base64)
- `BjzZOI7khzdyGPBr08PpIi0na624b8.` : le hash résultant

```java
// Exemple d'utilisation
PasswordEncoder encoder = new BCryptPasswordEncoder(10);

// Hasher un mot de passe (lors de l'inscription)
String hashedPassword = encoder.encode("monMotDePasse123");
// → "$2a$10$EblZqNptyYvcLm/VwDCVAuBjzZOI7khzdyGPBr08PpIi0na624b8."

// Vérifier un mot de passe (lors de la connexion)
boolean isMatch = encoder.matches("monMotDePasse123", hashedPassword);
// → true

// Deux hashes du même mot de passe sont différents (grâce au sel)
String hash1 = encoder.encode("monMotDePasse123");
String hash2 = encoder.encode("monMotDePasse123");
// hash1 != hash2 (mais les deux valident le même mot de passe)
```

---

## 8. Autorisation basée sur les rôles

### 8.1 @EnableMethodSecurity

Pour utiliser les annotations de sécurité au niveau des méthodes, activez `@EnableMethodSecurity` sur votre classe de configuration :

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(
    prePostEnabled = true,   // Active @PreAuthorize et @PostAuthorize
    securedEnabled = true,   // Active @Secured
    jsr250Enabled = true     // Active @RolesAllowed (JSR-250)
)
public class SecurityConfig { ... }
```

### 8.2 @PreAuthorize

`@PreAuthorize` évalue une expression Spring Security **avant** l'exécution de la méthode.

```java
@RestController
@RequestMapping("/api/admin")
public class AdminController {

    /**
     * Accessible uniquement aux utilisateurs avec le rôle ADMIN.
     * hasRole('ADMIN') vérifie la présence de ROLE_ADMIN dans les authorities.
     */
    @GetMapping("/users")
    @PreAuthorize("hasRole('ADMIN')")
    public List<User> getAllUsers() { ... }

    /**
     * Accessible aux utilisateurs avec le rôle ADMIN ou MANAGER.
     */
    @GetMapping("/reports")
    @PreAuthorize("hasRole('ADMIN') or hasRole('MANAGER')")
    public List<Report> getReports() { ... }

    /**
     * Accessible si l'utilisateur est ADMIN
     * OU si l'utilisateur accède à ses propres données.
     * #userId fait référence au paramètre de méthode 'userId'.
     * authentication.name est le username de l'utilisateur connecté.
     */
    @GetMapping("/users/{userId}")
    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
    public User getUser(@PathVariable Integer userId) { ... }

    /**
     * Accessible aux utilisateurs ayant l'autorité spécifique READ_PRIVILEGE.
     */
    @GetMapping("/data")
    @PreAuthorize("hasAuthority('READ_PRIVILEGE')")
    public List<Data> getData() { ... }
}
```

### 8.3 @PostAuthorize

`@PostAuthorize` évalue une expression **après** l'exécution de la méthode, avant de retourner le résultat.

```java
/**
 * La méthode s'exécute normalement, mais le résultat n'est retourné
 * que si l'utilisateur connecté est le propriétaire de la ressource retournée.
 * returnObject fait référence à la valeur de retour de la méthode.
 */
@GetMapping("/{id}")
@PostAuthorize("returnObject.email == authentication.name")
public User getUserById(@PathVariable Integer id) {
    return userRepository.findById(id).orElseThrow();
}
```

---

## 9. Stratégie de Refresh Token

### 9.1 Pourquoi un Refresh Token ?

Le token d'accès a une courte durée de vie (15-60 minutes) pour des raisons de sécurité. Mais obliger l'utilisateur à se reconnecter toutes les heures est une mauvaise expérience.

La solution : le **Refresh Token**.

```
Cycle de vie des tokens :
│
├─ Login → [Access Token (15min)] + [Refresh Token (7 jours)]
│
├─ Requête API (Access Token dans Authorization header)
│   ├─ Token valide → OK, traitement de la requête
│   └─ Token expiré → 401 Unauthorized
│       └─ Client envoie Refresh Token à /api/auth/refresh-token
│           ├─ Refresh Token valide → Nouveau Access Token + Nouveau Refresh Token
│           └─ Refresh Token invalide → 403 Forbidden (reconnexion obligatoire)
```

### 9.2 Implémentation du Refresh Token

```java
// Dans AuthService
public AuthResponse refreshToken(HttpServletRequest request) {
    final String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);

    if (authHeader == null || !authHeader.startsWith("Bearer ")) {
        throw new IllegalArgumentException("Header Authorization manquant ou invalide");
    }

    final String refreshToken = authHeader.substring(7);
    final String userEmail = jwtService.extractUsername(refreshToken);

    if (userEmail != null) {
        var user = userRepository.findByEmail(userEmail).orElseThrow();

        if (jwtService.isTokenValid(refreshToken, user)) {
            // Générer un nouveau token d'accès
            var accessToken = jwtService.generateToken(user);
            // Optionnel : rotation du refresh token (recommandé en sécurité)
            var newRefreshToken = jwtService.generateRefreshToken(user);

            return AuthResponse.builder()
                    .accessToken(accessToken)
                    .refreshToken(newRefreshToken)
                    .build();
        }
    }

    throw new IllegalStateException("Refresh token invalide");
}
```

```java
// Dans AuthController
@PostMapping("/refresh-token")
public ResponseEntity<AuthResponse> refreshToken(HttpServletRequest request) {
    return ResponseEntity.ok(authService.refreshToken(request));
}
```

---

## 10. Gestion des erreurs 401 et 403

### 10.1 AuthenticationEntryPoint (401 Unauthorized)

Appelé quand une requête non authentifiée tente d'accéder à une ressource protégée.

```java
package com.formation.security.handler;

import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

/**
 * Gestionnaire d'erreur pour les tentatives d'accès non authentifiées.
 * Retourne une réponse JSON 401 Unauthorized au lieu de la page HTML par défaut.
 */
@Component
@RequiredArgsConstructor
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper;

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException authException
    ) throws IOException {
        // Construire la réponse d'erreur JSON
        Map<String, Object> errorDetails = new HashMap<>();
        errorDetails.put("status", 401);
        errorDetails.put("error", "Unauthorized");
        errorDetails.put("message", "Authentification requise. Token manquant ou invalide.");
        errorDetails.put("path", request.getRequestURI());

        // Configurer la réponse HTTP
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        // Écrire le JSON dans la réponse
        objectMapper.writeValue(response.getOutputStream(), errorDetails);
    }
}
```

### 10.2 AccessDeniedHandler (403 Forbidden)

Appelé quand un utilisateur authentifié tente d'accéder à une ressource pour laquelle il n'a pas les droits.

```java
package com.formation.security.handler;

import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

/**
 * Gestionnaire d'erreur pour les accès refusés (droits insuffisants).
 * Retourne une réponse JSON 403 Forbidden.
 */
@Component
@RequiredArgsConstructor
public class CustomAccessDeniedHandler implements AccessDeniedHandler {

    private final ObjectMapper objectMapper;

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException accessDeniedException
    ) throws IOException {
        Map<String, Object> errorDetails = new HashMap<>();
        errorDetails.put("status", 403);
        errorDetails.put("error", "Forbidden");
        errorDetails.put("message", "Accès refusé. Vous n'avez pas les droits nécessaires.");
        errorDetails.put("path", request.getRequestURI());

        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        objectMapper.writeValue(response.getOutputStream(), errorDetails);
    }
}
```

### 10.3 Enregistrer les handlers dans SecurityConfig

```java
// Dans SecurityConfig.filterChain()
.exceptionHandling(exceptions -> exceptions
    .authenticationEntryPoint(jwtAuthenticationEntryPoint)
    .accessDeniedHandler(customAccessDeniedHandler)
)
```

---

## 11. Exemple complet : système d'auth avec rôles User/Admin

### 11.1 Structure du projet

```
src/main/java/com/formation/security/
├── config/
│   └── SecurityConfig.java
├── controller/
│   ├── AuthController.java
│   ├── UserController.java
│   └── AdminController.java
├── dto/
│   ├── AuthRequest.java
│   ├── RegisterRequest.java
│   └── AuthResponse.java
├── filter/
│   └── JwtAuthenticationFilter.java
├── handler/
│   ├── JwtAuthenticationEntryPoint.java
│   └── CustomAccessDeniedHandler.java
├── model/
│   ├── User.java
│   └── Role.java
├── repository/
│   └── UserRepository.java
└── service/
    ├── AuthService.java
    ├── CustomUserDetailsService.java
    └── JwtService.java
```

### 11.2 UserController — Endpoints accessibles aux utilisateurs connectés

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserRepository userRepository;

    /**
     * Retourne le profil de l'utilisateur connecté.
     * @AuthenticationPrincipal injecte directement le UserDetails de l'utilisateur courant
     * (extrait du SecurityContext, placé là par notre JwtAuthenticationFilter).
     */
    @GetMapping("/me")
    public ResponseEntity<User> getMyProfile(
            @AuthenticationPrincipal User currentUser
    ) {
        return ResponseEntity.ok(currentUser);
    }

    /**
     * Met à jour le profil de l'utilisateur connecté.
     * Un utilisateur ne peut modifier que son propre profil.
     */
    @PutMapping("/me")
    public ResponseEntity<User> updateMyProfile(
            @RequestBody UpdateProfileRequest request,
            @AuthenticationPrincipal User currentUser
    ) {
        // Mise à jour uniquement des champs autorisés
        currentUser.setFirstName(request.getFirstName());
        currentUser.setLastName(request.getLastName());
        userRepository.save(currentUser);
        return ResponseEntity.ok(currentUser);
    }
}
```

### 11.3 AdminController — Endpoints réservés aux administrateurs

```java
@RestController
@RequestMapping("/api/admin")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')") // Sécurise toute la classe en un seul endroit
public class AdminController {

    private final UserRepository userRepository;

    @GetMapping("/users")
    public ResponseEntity<List<User>> getAllUsers() {
        return ResponseEntity.ok(userRepository.findAll());
    }

    @DeleteMapping("/users/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Integer id) {
        userRepository.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    @PutMapping("/users/{id}/role")
    public ResponseEntity<User> changeUserRole(
            @PathVariable Integer id,
            @RequestParam Role role
    ) {
        var user = userRepository.findById(id).orElseThrow();
        user.setRole(role);
        userRepository.save(user);
        return ResponseEntity.ok(user);
    }
}
```

---

## 12. Bonnes pratiques de sécurité

### 12.1 Sécurisation de la clé secrète JWT

```yaml
# NE JAMAIS mettre la vraie clé dans application.yml en production !
# Utiliser des variables d'environnement :
application:
  security:
    jwt:
      secret-key: ${JWT_SECRET_KEY}  # Variable d'environnement
      expiration: ${JWT_EXPIRATION:86400000}  # Avec valeur par défaut

# En production, injecter via Kubernetes secrets, AWS Secrets Manager,
# HashiCorp Vault, etc.
```

### 12.2 Checklist de sécurité

- **Token JWT :**
  - Durée de vie courte pour le token d'accès (15-60 minutes)
  - Durée de vie plus longue pour le refresh token (7-30 jours)
  - Stocker le refresh token en base de données pour pouvoir le révoquer
  - Rotation des refresh tokens à chaque utilisation

- **Mots de passe :**
  - Toujours utiliser BCrypt avec un coût de 10 minimum
  - Politique de mot de passe forte (longueur, caractères spéciaux)
  - Jamais de logging des mots de passe

- **HTTPS :**
  - Toujours utiliser HTTPS en production
  - Le token JWT ne doit **jamais** transiter en HTTP clair

- **Headers de sécurité :**
  - Configurer les headers HSTS, CSP, X-Frame-Options via Spring Security

- **Rate Limiting :**
  - Limiter les tentatives de login pour éviter le brute-force
  - Utiliser un cache comme Redis pour stocker les tentatives

```java
// Exemple : ajout des headers de sécurité
http.headers(headers -> headers
    .frameOptions(frame -> frame.deny())
    .xssProtection(xss -> xss.enable())
    .contentSecurityPolicy(csp ->
        csp.policyDirectives("default-src 'self'")
    )
);
```

### 12.3 Logging des événements de sécurité

```java
@Component
@Slf4j
public class SecurityAuditListener implements ApplicationListener<AbstractAuthenticationEvent> {

    @Override
    public void onApplicationEvent(AbstractAuthenticationEvent event) {
        if (event instanceof AuthenticationSuccessEvent successEvent) {
            log.info("Connexion réussie pour l'utilisateur : {}",
                successEvent.getAuthentication().getName());
        } else if (event instanceof AbstractAuthenticationFailureEvent failureEvent) {
            log.warn("Échec de connexion pour : {}. Raison : {}",
                failureEvent.getAuthentication().getName(),
                failureEvent.getException().getMessage());
        }
    }
}
```

---

## 13. Résumé du flux d'authentification complet

```
1. Client → POST /api/auth/login { email, password }
   │
   ▼
2. AuthController.authenticate()
   │
   ▼
3. AuthService.authenticate()
   │── authenticationManager.authenticate(UsernamePasswordAuthenticationToken)
   │     ├── DaoAuthenticationProvider
   │     ├── loadUserByUsername(email) → User depuis la DB
   │     └── passwordEncoder.matches(password, hashedPassword) → OK ✓
   │
   ▼
4. jwtService.generateToken(user) → "eyJhbGci..."
   │
   ▼
5. Client reçoit { "access_token": "eyJ...", "refresh_token": "eyJ..." }

═══════════════════════════════════════════════════════════════════

6. Client → GET /api/users/me
            Header: Authorization: Bearer eyJhbGci...
   │
   ▼
7. JwtAuthenticationFilter.doFilterInternal()
   │── Extraire le token du header Authorization
   │── jwtService.extractUsername(token) → "user@example.com"
   │── userDetailsService.loadUserByUsername("user@example.com") → User
   │── jwtService.isTokenValid(token, user) → true ✓
   └── SecurityContextHolder.setAuthentication(authToken)
   │
   ▼
8. SecurityFilterChain vérifie les règles d'autorisation
   │── .anyRequest().authenticated() → l'utilisateur est authentifié ✓
   │
   ▼
9. UserController.getMyProfile(@AuthenticationPrincipal User currentUser)
   │
   ▼
10. Réponse 200 OK avec le profil de l'utilisateur
```

---

*Ce cours couvre l'essentiel de Spring Security pour une API REST professionnelle. La prochaine étape est de pratiquer avec le projet du module.*
