# 🎓 Guide Complet de Préparation aux Entretiens
## Niveau Intermédiaire à Senior/Architecte

**Dernière mise à jour:** 9 avril 2026  
**Format:** Approche théorique profonde avec exemples minimaux de code  
**Audience:** Développeur Intermédiaire, Senior, et Candidats Architecte

---

## TABLE DES MATIÈRES

1. [JAVA CORE & JVM](#java-core--jvm)
2. [STRUCTURES DE DONNÉES & BIG O](#structures-de-données--big-o)
2.5. [GUIDE DÉCISIONNEL: STRUCTURES DE DONNÉES & STREAMS](#guide-décisionnel-structures-de-données--streams)
3. [PROGRAMMATION ORIENTÉE OBJET](#programmation-orientée-objet)
4. [PRINCIPES SPRING FRAMEWORK](#principes-spring-framework)
5. [SPRING BOOT & ÉCOSYSTÈME](#spring-boot--écosystème)
6. [MODÈLES DE CONCEPTION DANS SPRING](#modèles-de-conception-dans-spring)
7. [PLONGÉE PROFONDE: PATTERN PROXY](#plongée-profonde-pattern-proxy)
8. [PRINCIPES SOLID](#principes-solid)
9. [TRANSACTIONS: ACID & SAGA](#transactions-acid--saga)
10. [FILES DE MESSAGE: KAFKA & RABBITMQ](#files-de-message-kafka--rabbitmq)
11. [STRATÉGIES DE TEST](#stratégies-de-test)
12. [MODÈLES DE CONCEPTION SYSTÈME](#modèles-de-conception-système)
13. [NODE.JS & EVENT LOOP](#nodejs--event-loop)
14. [MICROSERVICES: THÉORIE ET MIGRATION](#microservices-théorie-et-migration)
15. [DOMAIN-DRIVEN DESIGN (DDD)](#domain-driven-design-ddd)
16. [CQRS & EVENT SOURCING](#cqrs--event-sourcing)
17. [BASES DE DONNÉES: SQL VS NOSQL](#bases-de-données-sql-vs-nosql)
18. [MIGRATION DE BASES DE DONNÉES](#migration-de-bases-de-données)

---

## JAVA CORE & JVM

### Comprendre le Modèle d'Exécution JVM

La Machine Virtuelle Java est une **couche d'abstraction** entre votre application et le système d'exploitation. Elle fournit un environnement d'exécution cohérent sur différentes plateformes, réalisant le concept "écrire une fois, exécuter partout". Cependant, cette abstraction comporte des compromis que vous devez comprendre pour les systèmes de production.

#### Séquence de Démarrage JVM

Quand vous exécutez un programme Java, la JVM traverse une séquence bien définie:

1. **Création du Processus JVM**: Le système d'exploitation alloue la mémoire au processus, initialise les descripteurs de fichiers et configure l'infrastructure de base
2. **Phase de Chargement des Classes**: Le Bootstrap ClassLoader charge les classes Java essentielles depuis `$JAVA_HOME/lib/modules` (Java 9+) ou `rt.jar` (Java 8). Le Extension ClassLoader charge depuis `$JAVA_HOME/lib/ext`. Le Application ClassLoader charge depuis votre classpath
3. **Allocation Mémoire**: La mémoire heap est allouée selon les paramètres `-Xms` (initiale) et `-Xmx` (maximum). Metaspace est alloué pour les métadonnées de classes
4. **Initialisation du GC**: Les threads garbage collector sont démarrés selon votre choix d'algorithme GC
5. **Création du Thread Principal**: La JVM crée le thread principal et commence l'exécution de votre méthode `public static void main(String[] args)`
6. **Initialisation Statique**: Tous les initialiseurs statiques s'exécutent avant main()
7. **Exécution de l'Application**: Votre code d'application s'exécute

**Point Clé:** Le thread principal n'est qu'un autre thread - il n'est pas spécial d'un point de vue exécution, mais il a une signification sémantique: quand tous les threads non-daemon se terminent, la JVM se termine.

#### Modèle Mémoire: Stack vs Heap

Le modèle mémoire JVM est fondamentalement différent des langages natifs. Comprendre cette distinction est essentiel pour la performance et le débogage:

**Stack (Par-Thread, Taille Fixe):**
- Stocke les valeurs primitives et les références d'objets (pas les objets eux-mêmes)
- Structure LIFO - libérée automatiquement quand la méthode revient
- Taille fixe, typiquement 1MB par thread sur la plupart des plateformes
- Thread-safe par conception car chaque thread a son propre stack
- StackOverflow se produit quand la récursion dépasse la taille du stack
- Pas de garbage collection nécessaire - nettoyage automatique

**Heap (Partagé, Dynamique):**
- Stocke les instances d'objets réels
- Partagé sur tous les threads - nécessite la synchronisation pour la thread-safety
- Taille dynamique, gérée par GC - peut croître jusqu'à `-Xmx`
- Garbage collection requis - les objets morts doivent être identifiés et collectés
- OutOfMemoryError se produit quand le heap s'épuise
- Critique pour la performance: l'allocation et le GC impactent directement la latence de l'application

**Concept Critique:** Quand vous avez une variable référence sur le stack pointant vers un objet sur le heap, la référence elle-même (typiquement 8-16 bytes) est sur le stack, mais les données réelles de l'objet sont sur le heap. C'est pourquoi passer de grands objets par référence est efficace (seule la référence est copiée), mais modifier les objets affecte tout le code qui détient les références à ces objets.

#### Chargement et Initialisation des Classes

Le chargement des classes est lazy par défaut - une classe n'est chargée que quand elle est d'abord accédée. Cela a des implications importantes:

- Les initialiseurs statiques s'exécutent pendant l'initialisation de la classe, pas au démarrage de la JVM
- Les primitives statiques finales sont initialisées avec égeté
- Les collections statiques qui détiennent l'état de l'application peuvent causer des memory leaks si elles ne sont pas bornées
- La même classe chargée par différents ClassLoaders est considérée comme une classe différente (important pour la modularité et la sécurité)

### Gestion Mémoire: Metaspace

En Java 8+, Metaspace a remplacé PermGen:

- **Localisation Metaspace**: Mémoire native (pas heap)
- **Taille**: Non bornée par défaut, peut consommer toute la RAM du système
- **Risque**: Les class loader leaks causent l'épuisement de Metaspace
- **Bonne pratique**: Toujours configurez `-XX:MetaspaceSize` et `-XX:MaxMetaspaceSize` en production

Un problème courant: les classes générées dynamiquement (via bytecode generation ou reflection) peuvent fuir si les ClassLoaders sont maintenus en mémoire, remplissant Metaspace jusqu'au crash du système.

---

## STRUCTURES DE DONNÉES & BIG O

### Analyse de Complexité Temporelle: Framework Big O

La notation Big O représente la limite supérieure de comment le temps d'exécution d'un algorithme croît avec la taille d'entrée. Comprendre Big O est essentiel pour la conception de systèmes car elle prédit la scalabilité:

- **O(1)**: Temps constant - indépendant de la taille d'entrée (recherche dans un dictionnaire, accès au tableau par index)
- **O(log n)**: Logarithmique - divise par deux l'espace du problème chaque étape (recherche binaire, opérations sur arbre équilibré)
- **O(n)**: Linéaire - proportionnel à la taille d'entrée (balayage de tableau, traversée de liste)
- **O(n log n)**: Linéarithmique - n opérations chacune prenant log n travail (tri efficace comme merge/quick sort)
- **O(n²)**: Quadratique - boucles imbriquées, significatif pour petit n mais catastrophique pour grand n
- **O(2^n)**: Exponentiel - typiquement intraitable pour grand n (solution récursive sans memoization)

**Compréhension Critique:** Ce n'est pas seulement le temps absolu, c'est comment ça scale. Un algorithme O(n²) sur 1M éléments est 10^12 opérations - des secondes à des minutes. Le même algorithme sur 1B éléments devient impratique.

### Comparaison des Structures de Données Principales

#### ArrayList (Tableau Dynamique)

**Concept Underlying:** Maintient un tableau interne avec redimensionnement dynamique. Quand la capacité est dépassée, un nouveau tableau (typiquement 1.5x plus grand) est créé et les éléments sont copiés.

- **Recherche (par index)**: O(1) - accès direct au tableau
- **Recherche (par valeur)**: O(n) - doit scanner le tableau entier
- **Insertion à la fin**: O(1) amorti - O(n) occasionnellement lors du redimensionnement
- **Insertion au début**: O(n) - doit décaler tous les éléments
- **Suppression**: O(n) - doit décaler les éléments pour combler le vide
- **Espace**: O(n)

**Cas d'Usage:** Quand vous avez besoin d'accès aléatoire fréquent (basé sur index), peu de modifications structurelles. Optimal pour la localité du cache car les éléments sont contigus en mémoire.

**Attention:** Appeler `.contains()` dans une boucle est O(n²) - un bug de performance courant.

#### LinkedList (Structure Nœud Doublement-Chaîné)

**Concept Underlying:** Chaque nœud détient une valeur et des pointeurs vers les nœuds précédent/suivant. Aucune exigence de mémoire contiguë.

- **Recherche (par index)**: O(n) - doit traverser depuis la tête/queue
- **Recherche (par valeur)**: O(n) - scan linéaire
- **Insertion à position connue**: O(1) + O(n) pour trouver position = O(n) typiquement
- **Insertion au début/fin**: O(1) - si vous avez référence directe à la tête/queue
- **Suppression**: O(1) + O(n) pour trouver position = O(n) typiquement
- **Espace**: O(n) + surcharge (pointeurs extra par nœud)

**Cas d'Usage:** Insertions/suppressions fréquentes à des positions connues, ou quand vous devez itérer bidirectionnellement. **Rarement optimal en pratique** - ArrayList est habituellement meilleur grâce à la localité du cache.

#### HashMap (Table de Hash avec Chaînage/Adressage Ouvert)

**Concept Underlying:** Mappe les clés aux indices de tableau en utilisant une fonction de hash. Les collisions sont résolues via chaînage ou adressage ouvert. Le choix de la fonction de hash affecte critiquement la performance.

- **Recherche**: O(1) moyenne, O(n) pire cas (toutes collisions de hash)
- **Insertion**: O(1) moyenne, O(n) pire cas
- **Suppression**: O(1) moyenne, O(n) pire cas
- **Espace**: O(n)
- **Déclencheur Load Factor**: Quand la map atteint ~75% pleine, rehashing se produit (opération O(n))

**Implications Critiques:**
- Le pire cas O(n) est théorique mais possible (entrées adversariales avec collisions de hash)
- En pratique, avec de bonnes fonctions de hash et gestion appropriée du load factor, opère à O(1)
- Rehashing est cher - évitez de créer de grandes HashMaps dans des boucles

#### TreeMap (Arbre Binaire de Recherche Équilibré - Red-Black Tree)

**Concept Underlying:** Maintient un arbre binaire de recherche auto-balançant. Chaque opération implique une traversée d'arbre maintenant l'invariant O(log n).

- **Recherche**: O(log n) - garanti
- **Insertion**: O(log n) - trouve la position et rééquilibre
- **Suppression**: O(log n) - trouve et supprime, rééquilibre
- **Itération en ordre trié**: O(n)
- **Espace**: O(n)

**Cas d'Usage:** Quand vous avez besoin d'ordre trié ou de requêtes de plage, ou quand vous avez besoin de performance garantie O(log n) (évitant le pire cas O(n) de HashMap).

#### HashSet (Table de Hash sans Valeurs)

**Concept Underlying:** Supporté par HashMap, stocke seulement les clés (et les valeurs "dummy").

- Mêmes caractéristiques de performance que HashMap
- Utilisez quand vous avez besoin de test d'appartenance et l'ordre ne compte pas
- CopyOnWriteArraySet est rarement utile malgré son existence

#### ConcurrentHashMap (Map Thread-Safe)

**Concept Underlying:** Au lieu de synchroniser la map entière, divise en segments (buckets). Chaque segment a son propre verrou, permettant les lectures et écritures concurrentes à différents segments.

- **Recherche**: O(1) moyenne, pas de verrouillage requis pour les lectures
- **Insertion/Suppression**: O(1) moyenne avec verrouillage au niveau du segment
- **Thread-safety**: Plusieurs threads peuvent modifier différents segments simultanément
- **Performance**: Significativement meilleure que `Collections.synchronizedMap()` pour les charges de travail concurrentes

**Différence Critique de HashMap Synchronisé:**
- Ne supporte pas l'itération atomique - les itérateurs peuvent refléter les mises à jour partielles
- Pas de moyen d'atomiquement get-and-set sur la map entière en toute sécurité
- Mais les opérations individuelles sont atomiques et la contention de verrous est minimale

**Ne jamais utiliser:** `Collections.synchronizedMap()` - verrouille la map entière pour chaque opération.

---

## GUIDE DÉCISIONNEL: STRUCTURES DE DONNÉES & STREAMS

### Quand Utiliser Quelle Structure de Données: Arbre de Décision Pratique

#### Tableau de Décision Rapide

| Besoin | Structure | Raison | Pire Cas à Éviter |
|--------|-----------|--------|-------------------|
| Accès aléatoire fréquent | ArrayList | O(1) par index | Insertion fréquente au début |
| Insertion/suppression fréquente aux extrémités | ArrayDeque | O(1) aux deux bouts | Accès par index au milieu |
| Clés → Valeurs, ordre non important | HashMap | O(1) moyenne rapide | Itération garantie ordre try (utiliser LinkedHashMap) |
| Clés → Valeurs, ordre d'insertion garanti | LinkedHashMap | Preserve insertion order | Espace (surcharge pour doubly-linked entries) |
| Clés → Valeurs, ordre trié garanti | TreeMap | O(log n) + ordre trié | Performance vs HashMap si ordre pas critique |
| Ordre trié, pas de doublons | TreeSet | O(log n) + ordre trié | HashSet est plus rapide si ordre non-critique |
| Pas de doublons, ordre non important | HashSet | O(1) test d'adhésion | Si vous avez besoin d'ordre |
| Test d'adhésion rapide, multi-threading | ConcurrentHashMap | O(1) moyenne, thread-safe | Si modification rare (CopyOnWriteArrayList plus simple) |
| Modification rare, lecture massive | CopyOnWriteArrayList | Copie lors modif, sinon O(1) | Modifications fréquentes (coûteux, crée copie) |
| File FIFO, thread-safe | ConcurrentLinkedQueue | O(1) enqueue/dequeue | Capacité fixe nécessaire (BlockingQueue) |
| File FIFO, capacité fixe avec blocking | BlockingQueue/LinkedBlockingQueue | Bloque si plein/vide | Capacité illimitée (ConcurrentLinkedQueue) |

#### Heuristiques de Sélection Détaillées

**Début: Allez-vous accéder par index?**
- OUI → ArrayList. Cas avancés: ArrayDeque si surtout additions aux extrémités
- NON → Allez à l'étape suivante

**Avez-vous besoin de paires clé-valeur?**
- OUI → Map. Allez à l'étape suivante
- NON → Besoin de Collection simple. Allez à Collection

**Pour Maps: Avez-vous besoin d'ordre?**
- NON → HashMap (performance maximale)
- OUI, insertion-order → LinkedHashMap (Cas d'usage: caches LRU, préserver insertion order)
- OUI, trié → TreeMap (Cas d'usage: range queries, sorted reports, leaderboards)
- Multi-thread fréquent → ConcurrentHashMap (mais souvent HashMap suffit avec synchronisation externe wisely)

**Pour Collections simples: Avez-vous besoin de l'ordre?**
- NON → HashSet (performance, pas qu'une liste est lente à itérer)
- OUI, insertion-order → LinkedHashSet
- OUI, trié → TreeSet (rares en pratique)

**Pour Files: Avez-vous besoin d'un pool de threads?**
- OUI, capacité fixe → BlockingQueue/LinkedBlockingQueue
- NON, pas de limite → ConcurrentLinkedQueue

### Pièges Courants de Sélection de Structures

#### Piège 1: LinkedList "Optimisée pour les Insertions"

**Mythe:** LinkedList est optimal pour insertion/suppression.

**Réalité:** Dans moderne Java (après JIT warmup), ArrayList surpasse souvent LinkedList:
- La localité du cache de ArrayList est meilleure
- CPU prefetching marche bien avec tableaux contigus
- Insertions au début? Utilisez `ArrayDeque` (implémentation array interne)

**Benchmark indicatif:**
```java
// Insertion x1000 au début
// ArrayList: ~500μs
// LinkedList: ~1200μs (cache misses + allocation overhead)
// ArrayDeque au début: ~50μs (optimisé pour "deque" operations)
```

**Résultat Réel:** LinkedList est rarement la meilleure solution. ArrayDeque en general meilleur.

#### Piège 2: HashMap Synchronisé à la Main

**Piège:**
```java
Map<String, Integer> map = new HashMap<>();
// Mauvais - verrous la map entière
map.synchronized();
```

**Meilleure Pratique:**
- Si multi-threaded lourd: Utilisez `ConcurrentHashMap` (fine-grained locking)
- Si lectures massives: HashMap + ReadWriteLock externe
- Si modification rare: Créez HashMap, copyOf() quand ready, remplacez référence atomiquement

#### Piège 3: Ajouter à HashSet/HashMap dans Boucle PENDANT Itération

**Erreur courante:**
```java
Set<String> set = new HashSet<>();
for (String item : set) {
    if (condition(item)) set.add(newItem);  // ConcurrentModificationException!
}
```

**Solution:**
```java
// Collect modifs, apply après
Set<String> toAdd = new HashSet<>();
for (String item : set) {
    if (condition(item)) toAdd.add(newItem);
}
set.addAll(toAdd);
```

Ou utiliser `ConcurrentHashMap` si vraiment besoin concurrent modification.

#### Piège 4: Taille Collection Pré-allocation Oubliée

**Bad Performance:**
```java
List<String> list = new ArrayList<>();  // DEFAULT SIZE ~10
for (int i = 0; i < 1_000_000; i++) {
    list.add("Item " + i);  // Redimensionne ~20 fois!
}
```

**Optimisé:**
```java
List<String> list = new ArrayList<>(1_000_000);  // Pré-allocate
```

Cet optimization est particulièrement important en production où data sizes peuvent être large.

### Quand Utiliser Streams vs Boucles Traditionnelles

#### Guide Décisionnel: Streams vs for/forEach

| Critère | Utiliser | Raison |
|---------|---------|--------|
| **Lisibilité Prioritaire** | Streams | `.filter().map().collect()` plus expressif |
| **Parallelisation Possible** | Streams | `.parallelStream()` automatique |
| **Performance Critique** | Dépend du Data Size | Voir détails ci-dessous |
| **Modification de Collection** | Boucles for | Éviter ConcurrentModificationException |
| **Itération Bidirectionnelle** | Boucles for inverse | Streams unidirectionnel |
| **Side Effects Complexes** | Boucles for | Streams destiné à transformation, pas side effects |
| **Débogage** | Boucles for | Streams harder à debug (black box) |
| **Je Dois Rompre Tôt** | Boucles for | Streams difficile d'arrêter au milieu |

#### Performance: Streams vs Boucles

**Mythe:** "Streams sont toujours plus lents que les boucles."

**Réalité Nuancée:**

**Cas 1: Petites Collections (<1000 éléments)**
```java
List<Integer> nums = Arrays.asList(1,2,3,...,999);

// Boucles: ~0.1μs (meilleur)
int sum = 0;
for (int n : nums) sum += n;

// Streams: ~0.3μs (overhead functional)
int sum = nums.stream().mapToInt(x -> x).sum();
```
Les boucles gagnent, mais différence vraiment négligeable en application réelle.

**Cas 2: Moyennes Collections (1M éléments)**
```java
// Les deux similaire performance
// Streams peut être légèrement meilleur (compiler optimizations)
```

**Cas 3: Parallelisation**
```java
List<Data> bigData = loadMillionItems();

// Boucles: sequentiel, utilise 1 core
for (Data d : bigData) processItem(d);

// Streams Parallèles: utilise tous les cores
bigData.parallelStream().forEach(d -> processItem(d));
```
Streams BEAUCOUP plus rapide (4-8x sur 8 cores).

#### Performance Reality Check

**À moins que vous optimisez hotspot inner loop, la différence est négligeable.**

En vraie application:
- Latence database query: ~5-100ms
- Network I/O: ~10-1000ms
- Traitement object allocation overhead: microseconds

Optimizer le traitement vs database est meilleur ROI.

#### Guide Pratique: Utiliser Streams Quand

**✅ Utilisez Streams:**
1. **Transformations Déclaratives:**
   - Filtrer puis mapper: `list.stream().filter(...).map(...).collect(...)`
   - Plus lisible que boucle for

2. **Parallélisation Nécessaire:**
   - Millions d'éléments
   - Operation expensive par élément
   - Single-threaded bottleneck
   ```java
   largeList.parallelStream()
       .map(this::expensiveOperation)
       .collect(toList());
   ```

3. **Réductions/Agrégations:**
   - Sum, count, average, grouping
   - Collectors sont optimisés
   ```java
   Map<String, Long> counts = data.stream()
       .collect(groupingBy(Data::category, counting()));
   ```

4. **Lazy Evaluation Avantage:**
   - Pipeline où intermédiaire collections seraient coûteux
   - Seulement calcule needed elements
   ```java
   // Lazy: s'arrête après 10
   list.stream()
       .filter(expensive())
       .limit(10)
       .collect(toList());
   ```

**❌ Évitez Streams Quand:**
1. **Modification During Iteration:**
   ```java
   // NON - impossible avec streams
   list.stream().filter(...).forEach(item -> list.remove(...));
   
   // OUI - avec boucle for
   for (Iterator it = list.iterator(); it.hasNext(); ) {
       if (condition((item = it.next()))) it.remove();
   }
   ```

2. **Side Effects Principaux:**
   ```java
   // Streams utilisé pour side effects seulement
   // Anti-pattern
   list.stream().forEach(item -> System.out.println(item));
   
   // Better
   list.forEach(item -> System.out.println(item));
   ```

3. **Débogage Critique:**
   ```java
   // Streams black box - pas breakpoint facile
   list.stream()
       .filter(x -> x > 5)      // Can't easily print here
       .map(this::transform)     // Can't inspect intermediate
       .collect(toList());
   
   // vs For loop - facile à debug
   for (Integer x : list) {
       if (x > 5) {
           System.out.println("Value: " + x);  // breakpoint ici
           result.add(transform(x));
       }
   }
   ```

4. **Itération Complexe Avec État:**
   ```java
   // Streams difficile
   // Besoin tracking index?
   IntStream.range(0, list.size())
       .forEach(i -> process(i, list.get(i)));
   
   // For loop plus naturel
   for (int i = 0; i < list.size(); i++) {
       process(i, list.get(i));
   }
   ```

#### Interview Questions: Data Structures & Streams

**Q: Pourquoi LinkedList est mauvais dans Java moderne?**
A: Cache locality. CPU prefetch marche mal avec linked nodes. ArrayList contiguous memory surpasse LinkedList malgré O(n) insertions au début. Sauf: utiliser ArrayDeque pour deque operations.

**Q: HashMap vs TreeMap - quand choisir?**
A: HashMap si ordre non-important (faster O(1)). TreeMap si besoin ordre trié ou range queries (O(log n) mais sorted). Reddit/Discord: HashMap. Leaderboard/SortedMap: TreeMap.

**Q: ConcurrentHashMap vs synchronized HashMap?**
A: ConcurrentHashMap segmente locks (fine-grain), HashMap + sync verrouille whole map. Pour heavy concurrent: ConcurrentHashMap 10x+ plus rapide.

**Q: Streams serial vs parallel - quand parallel?**
A: En général, data > 100K elements et operation coûteux. MAIS: split/merge overhead peut dominer petites collections. Test empirique recommandé. Rule of thumb: millions d'éléments, utilise parallelStream().

**Q: Pourquoi pas juste toujours utiliser Streams?**
A: Modifiation pendant itération impossible. Side effects anti-pattern. Debugging harder. Performance identique pour small data. Pour vieille code legacy, boucles plus lisible pour ceux pas-habitué streams.

---

## PROGRAMMATION ORIENTÉE OBJET

### Les Quatre Piliers de la POO

La POO fournit un paradigme pour organiser le code à travers des objets qui encapsulent à la fois les données et le comportement. Les quatre concepts centraux impactent directement la qualité du design:

#### 1. Encapsulation

**Principe:** Cacher les détails de l'implémentation interne, exposer seulement l'interface nécessaire.

**Implications:**
- Les données doivent être privées; accès via getters/setters publics
- Les méthodes internes doivent être privées; seulement les méthodes publiques forment le contrat
- Cacher l'implémentation permet la refactorisation sans casser les consommateurs
- Permet l'application d'invariants - le setter peut valider avant assignation

**Processus Exemple:** Une classe `BankAccount` ne devrait pas permettre de définir le solde directement à négatif. L'encapsulation nous permet d'appliquer: `if (newBalance < 0) throw new IllegalArgumentException()` dans un setter validé.

#### 2. Héritage

**Principe:** Dériver de nouvelles classes depuis des classes existantes, établissant des relations "est-un".

**Mécanisme:**
- La sous-classe hérite de tous les membres non-privés de la superclasse
- Le surcharge de méthode permet aux sous-classes de fournir des implémentations spécialisées
- Le chaînage de constructeur via `super()` assure l'initialisation appropriée

**Mise en Garde:** L'héritage crée un couplage serré et les hiérarchies profondes sont fragiles. La pratique moderne favorise la composition sur l'héritage.

**Concept Critique:** La dispatch virtuelle signifie que la méthode réelle appelée est déterminée à l'exécution basée sur le type d'objet, pas le type de référence. Comprendre ceci est essentiel pour le polymorphisme.

#### 3. Polymorphisme

**Principe:** Les objets de différents types peuvent être utilisés via une interface commune.

**Deux formes:**
- **Compile-time (Surcharge de Méthode)**: Même nom de méthode, paramètres différents. Résolu à compile time.
- **Runtime (Surcharge de Méthode)**: La sous-classe fournit une implémentation différente. Résolu à l'exécution via table de méthodes virtuelles.

**Importance Architecturale:** Permet de concevoir pour les interfaces, pas les implémentations. Le code dépend de l'abstraction, permettant la flexibilité et la testabilité.

**Exemple:** Un `PaymentProcessor` dépend de l'interface `PaymentGateway`, pas de la classe concrète `StripeGateway`. Cela permet de basculer les fournisseurs de paiement sans changes de code.

#### 4. Abstraction

**Principe:** Définir des classes abstraites et des interfaces pour établir des contrats sans spécifier l'implémentation.

**Classe Abstraite vs Interface:**
- **Classe Abstraite**: Peut avoir un état, des constructeurs, des méthodes protégées. Représente les relations hiérarchiques "est-un".
- **Interface**: Contrat pur, pas d'état. Représente la capacité "peut faire". L'héritage multiple est supporté.

**Java Moderne:** Avec les méthodes par défaut (Java 8+), les interfaces peuvent avoir des implémentations. La distinction devient plus subtile, mais la différence conceptuelle reste: l'interface est un contrat, la classe abstraite est une fondation partagée.

---

## PRINCIPES SPRING FRAMEWORK

### Conteneur Inversion de Contrôle (IoC)

Le conteneur Spring IoC est le **cœur de Spring**. Il gère le cycle de vie complet des objets d'application (beans) et leurs dépendances.

#### Le Problème que Spring Résout

Le code traditionnel crée et gère les dépendances manuellement:
```
UserService service = new UserService(new PostgresUserRepository());
```

**Problèmes:**
- Les dépendances hard-codées créent un couplage serré
- Les tests nécessitent d'instancier le graphe entier des dépendances
- Basculer les implémentations (ex: vers MongoDB) nécessite changes de code
- Les dépendances sont disséminées dans la base de code

#### Solution de Spring: Conteneur IoC

Spring assume la responsabilité pour:
1. **Créer les objets (beans)** selon la configuration
2. **Câbler les dépendances** (injection de dépendance)
3. **Gérer le cycle de vie** (initialisation, destruction)
4. **Résoudre les dépendances circulaires** (via initialisation lazy ou injection de setter)

**Conteneur comme Autorité:** Au lieu de votre code créant les objets, le conteneur les crée et les injecte dans vos classes. Cette inversion de contrôle simplifie le code et améliore la testabilité.

#### Cycle de Vie du Bean (6 Phases)

Comprendre la séquence exacte est critique pour le débogage des problèmes d'initialisation:

1. **Instantiation**: Le constructeur est appelé. L'instance bean est créée mais pas encore configurée.

2. **Populate Properties**: Spring définit les propriétés marquées avec `@Value` ou `@Autowired`. Ceci inclut l'injection de champ.

3. **Aware Callbacks**: Si le bean implémente `BeanNameAware`, `ApplicationContextAware`, etc., Spring appelle ces méthodes setter pour que le bean puisse référencer le conteneur ou son nom.

4. **@PostConstruct Method**: Toute méthode annotée avec `@PostConstruct` est invoquée. Courante pour la logique d'initialisation (ouverture de connexions, chargement de caches).

5. **afterPropertiesSet()**: Si le bean implémente l'interface `InitializingBean`, `afterPropertiesSet()` est appelé. Approche legacy, `@PostConstruct` préféré.

6. **Proxy Creation**: Si le bean a des aspects (comme `@Transactional`), Spring l'enveloppe avec un proxy. CECI EST CRITIQUE - le bean réel retourné peut être différent de l'objet créé à la phase 1.

**Implications Critiques:**
- Les méthodes ne peuvent pas être `private` avec `@PostConstruct` ou elles ne seront pas appelées
- Si vous stockez une référence à `this` dans `@PostConstruct`, vous pourriez avoir l'objet original, pas le proxy
- Les dépendances circulaires peuvent se produire si vous n'êtes pas prudent avec l'injection de constructeur

---

## MODÈLES DE CONCEPTION SYSTÈME

### Caching Avancé et Stratégies

Le caching est fondamental pour la performance à l'échelle. Mais la complexité augmente avec les mauvais usages.

#### Pattern Cache-Aside (Chargement Lazy)

**Flux:**
1. L'application vérifie le cache pour les données
2. Si touche: retourne du cache (rapide)
3. Si manque: charge depuis la base de données, stocke en cache
4. Retourne à l'application

**Avantages:**
- Seulement les données demandées sont mises en cache
- Simple à implémenter
- L'échec du cache ne casse pas l'application (retour à la base de données)

**Désavantages:**
- Cache stampede: L'expiration du TTL d'un élément populaire, des milliers de requêtes frappent la base de données simultanément
- Données stales possibles (TTL doit être choisi soigneusement)

#### Pattern Write-Through

**Flux:**
1. L'application écrit au cache
2. Le cache met à jour la base de données synchroniquement
3. Retourne à l'application

**Avantages:**
- Cohérence des données: le cache est toujours cohérent avec la base de données
- Pas de données stales

**Désavantages:**
- Écritures plus lentes (attendre la base de données)
- L'échec du cache bloque les écritures (l'application ne peut pas écrire à la base de données via le cache)

**Cas d'Usage:** Quand la cohérence est critique (systèmes financiers).

#### Pattern Write-Behind (Write-Back)

**Flux:**
1. L'application écrit au cache
2. Retourne immédiatement à l'application
3. Le cache met asynchroniquement à jour la base de données

**Avantages:**
- Écritures rapides (ne pas attendre la base de données)
- Haut débit

**Désavantages:**
- Perte de données potentielle (si le cache plante avant de flusher à la base de données)
- Complexité: doit gérer les échecs de flush, les retries

---

## NODE.JS & EVENT LOOP

### Modèle d'Exécution JavaScript

JavaScript est un langage **single-threaded** avec un modèle d'exécution asynchrone. Contrairement à Java avec ses threads, JavaScript utilise une Event Loop pour gérer l'asynchronicité.

#### Architecture Fondamentale

**Call Stack (Pile d'Exécution):**
- Dort les contextes d'exécution des fonctions
- Quand une fonction s'exécute, elle est pushée au stack
- Quand elle revient, elle est poppée du stack
- LIFO (Last In, First Out)
- JavaScript ne peut exécuter qu'une chose à la fois (single-threaded)

**Web APIs / Node.js APIs:**
- Timer (setTimeout, setInterval)
- I/O (fichiers, réseau)
- Événements (click, fetch)
- These run outside the call stack, en parallèle

**Callback Queue (Queue des Callbacks):**
- Quand une API Web/Node.js se termine, son callback est mis en queue
- Les callbacks attendent que le call stack soit vide

**Event Loop:**
- Observe continuellement: call stack vide? Microtask queue vide?
- Si oui, prend le premier callback de la callback queue et l'exécute

**Microtask Queue:**
- Priorité plus haute que la Callback Queue
- Contient: Promises, MutationObserver, queueMicrotask()
- S'exécute TOUJOURS avant la Callback Queue

#### Exemple de Flux d'Exécution

```javascript
console.log('1');  // Exécution immédiate: stack

setTimeout(() => {
    console.log('2');  // Callback - va dans la callback queue
}, 0);

Promise.resolve().then(() => {
    console.log('3');  // Microtask - va dans la microtask queue
});

console.log('4');  // Exécution immédiate: stack

// Flux d'exécution:
// 1. Print '1' (stack)
// 4. Print '4' (stack)
// Stack est maintenant vide
// 3. Print '3' (microtask queue exécutée d'abord)
// 2. Print '2' (callback queue)
```

**Résultat:** 1, 4, 3, 2

#### Performance Impact de l'Event Loop

**Blocking Code:**
```javascript
// Ceci BLOQUE l'event loop pendant 5 secondes
let result = 0;
for (let i = 0; i < 5_000_000_000; i++) {
    result += i;
}
// L'application est gelée - pas de réponse aux utilisateurs
```

**Non-Blocking (Async):**
```javascript
// Ceci libère l'event loop
await processLargeData();  // Via worker ou service
// Pendant ce temps, l'event loop peut servir d'autres requêtes
```

**Implication Architecturale:** Dans Node.js, vous devez penser "événement-driven". Les opérations longues comme les appels BD doivent être asynchrones, sinon vous bloquez tous les utilisateurs.

#### Microtasks vs Macrotasks

**Microtasks (Priorité Haute):**
- Promises
- async/await (qui est du sucre syntaxe pour Promises)
- MutationObserver
- queueMicrotask()
- Exécutés APRÈS le code synchrone mais AVANT les macrotasks

**Macrotasks (Priorité Basse):**
- setTimeout/setInterval
- setImmediate (Node.js)
- I/O
- UI rendering
- Exécutés après que toute la microtask queue soit vide

**Ordre d'Exécution Complet:**
```
1. Exécute tout le code synchrone
2. Exécute toute la microtask queue
3. Rend l'UI
4. Exécute UNE macrotask
5. Revient à l'étape 2
```

---

## MICROSERVICES: THÉORIE ET MIGRATION

### Qu'est-ce qu'une Architecture Microservices?

Une architecture microservices divise une application GRANDE en services PETITS et INDÉPENDANTS, chacun:
- Possédant sa propre base de données
- Communicant via APIs (REST, gRPC, Message Queues)
- Déployable indépendamment
- Développable par des équipes séparées

#### Monolith vs Microservices

**Architecture Monolithique:**
```
┌─────────────────────────────────┐
│   Application Monolithique      │
├─────────────────────────────────┤
│ UserModule | OrderModule        │
│ PaymentModule | ShippingModule  │
├─────────────────────────────────┤
│      Base de Données Unique     │
│   (users, orders, payments)     │
└─────────────────────────────────┘
```

**Caractéristiques:**
- Code unique, déploient ensemble
- Une base de données partagée
- Facile à déboguer (tout dans un processus)
- Difficile à scaler (doit scaler toute l'app)
- Une défaillance = tout en panne

**Architecture Microservices:**
```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ UserService  │  │OrderService  │  │PaymentSrvc   │
├──────────────┤  ├──────────────┤  ├──────────────┤
│  BD: users   │  │ BD: orders   │  │BD: payments  │
└──────────────┘  └──────────────┘  └──────────────┘
      ↓                  ↓                  ↓
    API Gateway (Router)
      ↑
   Client requests
```

**Caractéristiques:**
- Services indépendants, déploient séparément
- Chaque service sa propre base de données
- Équipes multiples, parallélisation
- Peut scaler services indépendamment
- Service A baisse != tout en panne
- Complexité accrue (distributed systems)

### Quand Migrer vers Microservices?

**UTILISER Microservices quand:**
- Équipe > 20 développeurs (Loi de Conway)
- Multiple domaines métier indépendants
- Besoin de scaler différents services indépendamment
- Déploiement rapide requis
- Organisations décentralisées

**NE PAS UTILISER Microservices quand:**
- Équipe < 10 développeurs (trop complexe)
- Single business domain
- Latence performance - bottleneck réseau
- MVP early-stage (complexité prématurée)

### Stratégie de Migration: Monolith → Microservices

#### Phase 1: Preparation (Months 1-2)

**Étape 1a - Analyser le Monolithe:**
- Mapper les dépendances: quels modules parlent à quels modules?
- Identifier les domaines: User, Order, Payment, Shipping
- Comprendre les flux de données entre domaines

**Étape 1b - Identifier les Candidats de Migration:**
- Chercher les modules FAIBLEMENT couplés
- Les modules avec peu de dépendances croisées sont les meilleurs candidats

**Stratégie:** Ne pas essayer de migrer tout d'un coup. Choisir UN petit service d'abord.

#### Phase 2: Extraire le Premier Service (Months 3-4)

**Supposons: Extraire PaymentService**

**Avant:**
```java
class OrderService {
    public void createOrder(Order order) {
        // Logique order
        paymentService.charge(order.getTotal());  // Direct method call
    }
}
```

**Après - Étape 1 (API Strangler):**
```
OrderService (dans le monolithe) appelle PaymentService (nouveau microservice) via HTTP

OrderService:
  @PostMapping("/orders")
  public void createOrder() {
      // Logique order
      restTemplate.postForObject("http://payment-service/charge", chargeRequest);
  }

PaymentService (nouveau):
  @PostMapping("/charge")
  public ChargeResponse charge(@RequestBody ChargeRequest req) {
      // Logique payment
  }
```

**Base de Données Migration:**
- Auparavant: OrderService et PaymentService partagent une table "payments"
- Maintenant: PaymentService a sa propre table "payments"
- Migration: Copier les données historiques vers la nouvelle table

**Zéro Downtime Strategy:**
1. Déployer PaymentService (nouveau)
2. Garder le monolithe écrivant aussi à l'ancienne table
3. Dupliquer les ecritures: écrire à ANCIEN ET NOUVEAU
4. Valider que les deux sont consistents
5. Basculer les lectures vers le nouveau
6. Nettoyer les vieilles données

#### Phase 3: Services Multiples (Months 5+)

**Replier pour chaque nouveau service:**
- UserService
- OrderService
- ShippingService

**Problème: Dépendances Croisées**

```
OrderService veut lire User data (exists UserService)
ShippingService veut lire Order data (exists OrderService)

Solution: Appels API ou Message Queue
```

**API Pattern:**
```
OrderService → (HTTP) → UserService pour user info
```

**Message Queue Pattern:**
```
OrderService publie "OrderCreated" event
ShippingService subscribe, reçoit l'événement, crée shipment
```

#### Phase 4: Consolider le Monolithe Restant (Months 6+)

Finalement, le monolithe ne contient que les services qui ne peuvent pas être extraits facilement. Peut rester petit ou être éliminé complètement.

### Patterns de Communication: Synchrone vs Asynchrone

#### Communication Synchrone (REST/gRPC)

**OrderService appelle PaymentService:**
```
OrderService: "Peux-tu charger la carte?"
PaymentService: "Oui/Non" (attend 200ms)
OrderService: Continue ou échoue basé sur la réponse
```

**Avantages:**
- Simple - request/response direct
- Erreurs immédiates connues
- Pas de queue, pas de complexité

**Désavantages:**
- Si PaymentService est baisse, OrderService attend et timeout
- Couplage fort
- Latence réseau s'ajoute

#### Communication Asynchrone (Message Queue)

**OrderService publie sur Kafka:**
```
OrderService: Publie "OrderCreated" event
(Revient immédiatement - pas d'attente)

PaymentService: Subscribes à "OrderCreated"
Processe quand prêt
```

**Avantages:**
- Découplage: services ne connaissent pas l'un l'autre
- Résilience: si PaymentService baisse, messages s'accumulent
- Scalabilité: PaymentService peut prendre son temps
- Peut traiter par batch

**Désavantages:**
- Complexité: gérer la failure compensation
- Ordre de traitement: événements peuvent se mélanger
- Latency: prise en charge n'est pas immédiate

### Architecture Saga pour les Transactions Distribuées

Voir section TRANSACTIONS pour SAGA détails. Brièvement:
- Service A crée order
- Publie "OrderCreated"
- Service B (Payment) écoute, charge
- Si charge échoue, Service C (Inventory) compense

---

## DOMAIN-DRIVEN DESIGN (DDD)

### Concept Fondamental: Les Domaines Métier Dirigent l'Architecture

Le Domain-Driven Design repose sur l'idée que **l'architecture de code devrait refléter la structure du domaine métier**, pas la technologie.

#### Désalignement Technologique vs Métier

**Mauvais (Technologie-Driven):**
```
Architecture code:
├─ UserController
├─ OrderController
├─ PaymentController
├─ UserRepository
├─ OrderRepository
├─ PaymentRepository
└─ GenericService

Structure métier:
- Billing (Facturation)
- Order Processing (Traitement Commandes)
- Notification (Notifications)

Désalignement: Code ne reflète pas comment l'entreprise pense
```

**Bien (Domain-Driven):**
```
Architecture code:
├─ billing/
│  ├─ Invoice
│  ├─ BillingService
│  └─ InvoiceRepository
├─ order-processing/
│  ├─ Order
│  ├─ OrderProcessingService
│  └─ OrderRepository
└─ notification/
   ├─ Notification
   └─ NotificationService

Structure métier:
- Billing (Facturation)
- Order Processing (Traitement Commandes)
- Notification (Notifications)

Alignement: Code reflète ses domaines métier
```

#### Concepts Clés de DDD

**Bounded Context (Contexte Borné):**
- Une limite claire autour d'un domaine
- A son propre modèle (terminologie, entités, règles)
- "Order" dans Order Context != "Order" dans Billing Context
- "Order" = client + items + shipping address = "Commande"
- "Order" = invoice + payment terms + due date = "Facture"

**Aggregate (Agrégat):**
- Groupe d'objets domain qui fonctionnent ensemble
- Order agrégat = Root(Order) + OrderLineItem + ShippingAddress
- Invariant ACIDE: total must equal sum of items
- La racine d'agrégat est la seule qu'on peut référencer de l'extérieur
- Ne pas référencer OrderLineItem directement, seulement via Order

**Value Object (Objet Valeur):**
- Immutable, pas d'identité
- Money(currency="EUR", amount=150.00) identifié par sa valeur
- Address(street="...", city="...", zip="...") identifié par ses attributs
- Si deux Money == Money, ils sont les mêmes

**Domain Event (Événement Domaine):**
- Quelque chose d'important qui s'est produit
- UserCreated → autres services sont alertés
- OrderPlaced → Inventory doit réserver, Shipping doit préparer
- Découplage via événements

**Repository (Dépôt):**
- Abstraction pour récupérer/sauvegarder des agrégats
- Pas pour les objets individuels - pour les agrégats entiers
- Interface domaine (nous ne parlons pas de DB)

**Service Domaine:**
- Logique qui n'appartient à aucune entité
- Ex: TransferMoney involves deux accounts
- Service: transferMoney(from, to, amount) qui prend les deux

### Modèle Riche vs Anémique

**Model Anémique (MAUVAIS):**
```java
class Order {
    private List<OrderItem> items;
    private BigDecimal total;
    // Getters/setters seulement - pas de logique
}

class OrderService {
    public void addItem(Order order, OrderItem item) {
        order.getItems().add(item);
        // Recalcule le total
        BigDecimal newTotal = calculateTotal(order.getItems());
        order.setTotal(newTotal);
    }
}
```

Problème: La logique métier est disséminée dans les services, pas dans les entités.

**Model Riche (BON):**
```java
class Order {
    private List<OrderItem> items;
    private BigDecimal total;
    
    public void addItem(OrderItem item) {
        // Logique d'ordre dans l'ordre
        if (items.size() >= MAX_ITEMS) {
            throw new OrderFullException();
        }
        items.add(item);
        this.total = calculateTotal();
    }
    
    private BigDecimal calculateTotal() {
        return items.stream()
            .map(OrderItem::getTotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

Avantage: Logique métier encapsulée. Les règles métier sont dans l'entité.

---

## CQRS & EVENT SOURCING

### CQRS: Séparation Commande/Requête

**CQRS** = Command Query Responsibility Segregation

**Idée Centrale:** Les modèles d'écriture et de lecture sont différents.

#### Approche Traditionnelle

```
Utilisateur → Application
              ├─ Ajouter Product à Cart (WRITE)
              └─ Lire Cart (READ)

Single table:
cart_items: item_id | user_id | quantity | price | added_at | ...

Problème: Optimiser pour writes (normalisé, peu d'updates)
         Mais pessimal pour reads (complexe JOINs pour afficher)
```

#### Approche CQRS

**Modèle d'Écriture (Write Model / Command Side):**
```
Table: commands_log
├─ id
├─ user_id
├─ action: "ADD_TO_CART"
├─ product_id
├─ quantity
└─ timestamp

Normalisé pour consistency garantie
```

**Modèle de Lecture (Read Model / Query Side):**
```
Table: user_cart_view (Dénormalisé)
├─ user_id
├─ total_items
├─ total_price
├─ products: [
      {id, name, price, quantity, image, description}
   ]
└─ updated_at

Dénormalisé pour accès rapide
```

**Synchronisation:**
```
Command: "Ajouter Product à Cart"
  ↓
Write Model: Enregistre la commande
  ↓
Event: "ProductAddedToCart"
  ↓
Read Model Updater: Lit l'événement
  ↓
Read Model: Mis à jour avec nouveaux données
```

**Benefités:**
- Les reads N'ATTENDENT pas au database - lire simplement une projection
- Performance des reads indépendante des writes
- Peut reconstruire le Read Model anytime sans affecter operations

**Trade-offs:**
- Consistency: Le Read Model lag quelques secondes derrière le Write Model (eventually consistent)
- Complexité: Besoin de gérer l'event stream, projections

### Event Sourcing: Stocker les Événements, Pas l'État

**Idée Centrale:** Au lieu de stocker l'état ACTUEL (ex: solde = 1000), stocker tous les ÉVÉNEMENTS qui ont mené à cet état.

#### Approche Traditionnelle

```
Table: accounts
├─ account_id: 123
├─ balance: 1000     ← État actuel
├─ updated_at: 2026-04-09

Problem:
- Comment savez-vous comment le solde est devenu 1000?
- Aucun audit trail
- Si erreur, difficile à investiguer
```

#### Event Sourcing

```
Table: account_events
├─ event_id: 1, account_id: 123, type: "AccountCreated", amount: 1000, timestamp: ...
├─ event_id: 2, account_id: 123, type: "MoneyDeposited", amount: 500, timestamp: ...
├─ event_id: 3, account_id: 123, type: "MoneyWithdrawn", amount: 200, timestamp: ...
├─ event_id: 4, account_id: 123, type: "InterestApplied", amount: 25, timestamp: ...

État Courant (Calculé):
balance = 1000 + 500 - 200 + 25 = 1325
```

**Reconstruction de l'État:**
```
Replay tous les événements:
1. Start: balance = 0
2. AccountCreated (1000): balance = 1000
3. MoneyDeposited (500): balance = 1500
4. MoneyWithdrawn (200): balance = 1300
5. InterestApplied (25): balance = 1325

État reconstructed: 1325 ✓
```

**Avantages:**
- Audit Complet: Vous savez exactement ce qui s'est produit et quand
- Temporal Queries: "Quel était le solde il y a 3 mois?"
- Debugging: Tracer chaque changement
- Reprise: Si bug trouvé, replay et fix

**Désavantages:**
- Stockage: Tous les événements accumulent (mitigation: snapshots)
- Complexité: Gestion de l'event stream
- Eventual Consistency: État reconstruit lag derrière les événements

### CQRS + Event Sourcing Ensemble

**Architecture Combinée:**
```
Command: "TransferMoney"
  ↓
Validate (Business Rules)
  ↓
Generate Events:
  - MoneyDebited (from account)
  - MoneyCredited (to account)
  ↓
Events Stored (Event Store / Database)
  ↓
Events Published
  ↓
Read Model Updater reçoit events
  ↓
Read Models Updated (cache users views)
  ↓
Users query Read Models (ultra-fast)
```

**Résultat:**
- Ultra-fast reads (projections pré-calculées)
- Complete audit trail (tous les événements)
- Can recalculate state anytime
- Scalable: Read models independently scaled

---

## BASES DE DONNÉES: SQL VS NOSQL

### Modèle Relationnel (SQL)

**Concept:** Données organisées en TABLES avec ROWS et COLUMNS. Relations définies par des clés étrangères.

#### Caractéristiques Fondamentales

**Structure Rigide (Schema):**
```
Table: users
├─ id (INT, PRIMARY KEY)
├─ name (VARCHAR(255))
├─ email (VARCHAR(255), UNIQUE)
└─ created_at (TIMESTAMP)

Avant d'insérer des données, la structure doit être définie.
```

**ACID Transactions:**
- Atomicity, Consistency, Isolation, Durability
- Garantit que multi-step operations sont sûrs
- Ex: Transfer = debit account + credit account (atomique)

**Relations Normalisées:**
```
Table: users
├─ id
├─ name
└─ address_id (FK)

Table: addresses
├─ id
├─ street
├─ city
└─ zip

Users et Addresses séparées
- Moins de duplication
- Maintient la consistency
```

**Queries avec SQL:**
```sql
SELECT u.name, a.city
FROM users u
JOIN addresses a ON u.address_id = a.id
WHERE a.country = 'France'
```

**Avantages:**
- Schema clair, type-safe
- ACID garanties
- Queries complexes (JOINs, aggregations)
- Mature, bien compris

**Désavantages:**
- Scalabilité horizontale difficile (dépend de la clé de partitioning)
- Modifications de schema coûteuses (migrations)
- Q/A: "N+1" problem avec ORMs
- Pas flexible pour diverses structures de données

### Modèle NoSQL

NoSQL regroupe plusieurs approches: Document, Key-Value, Graph, Time-Series

#### Document Store (MongoDB, Firestore)

**Concept:** Données stockées comme des DOCUMENTS (JSON-like), sans schema fixe.

```
Collection: users
├─ Document 1
│  {
│    "_id": ObjectId(...),
│    "name": "Alice",
│    "email": "alice@...",
│    "address": {
│      "street": "...",
│      "city": "Paris"
│    },
│    "tags": ["VIP", "purchaser"],
│    "created_at": ISODate(...)
│  }
├─ Document 2
│  {
│    "_id": ObjectId(...),
│    "name": "Bob",
│    "email": "bob@...",
│    "phone": "+33...",  // Différent structure!
│  }
```

**Flexibilité de Schema:**
- Chaque document peut avoir différentes champs
- Ajouter un nouveau champ = pas de migration
- Imbrication naturelle (address dans user, pas table séparée)

**Queries:**
```javascript
db.users.find({ "address.city": "Paris" })
db.users.find({ "tags": "VIP" })
```

**Avantages:**
- Flexible, evolve avec le temps
- Naturellement scalable horizontalement
- Pas de JOINs coûteux (données imbriquées)
- Rien de schema migrations

**Désavantages:**
- Pas d'ACID par défaut (amélioration récente avec MongoDB 4.0+)
- Dénormalization possible = duplication de données
- Requêtes complexes moins puissantes qu'SQL
- Pas de validations de schema

#### Key-Value Store (Redis, Memcached)

**Concept:** Simple key → value mapping. Ultra-rapide.

```
SET user:123 {"name":"Alice","email":"alice@..."}
GET user:123 → {"name":"Alice","email":"alice@..."}
```

**Avantages:**
- Ultra-rapide (en mémoire)
- Simple
- Bon pour caching

**Désavantages:**
- Pas de queries complexes
- Pas de schema validation
- Typiquement pas persistant par défaut

#### Graph Database (Neo4j)

**Concept:** Données comme NODES et RELATIONSHIPS entre eux.

```
User Node: Alice
  ↓ FOLLOWS
User Node: Bob
  ↓ FRIENDS_WITH
User Node: Charlie

WROTE
  ↓
Post Node: "Great Post"
  ↓ COMMENTED_BY
Comment Node: "Nice!"
```

**Queries:**
```
MATCH (alice:User)-[:FOLLOWS]->(bob:User)-[:FRIENDS_WITH]->(charlie:User)
RETURN charlie
```

**Avantages:**
- Perfect pour relationships (social networks, recommendations)
- Fast traversals

**Désavantages:**
- Specialized (not general-purpose)
- Pas de ACID par défaut

### Comparaison: SQL vs NoSQL

| Aspect | SQL | NoSQL |
|--------|-----|-------|
| Schema | Rigide | Flexible |
| Transactions | ACID garanti | Eventual Consistency |
| Scalabilité | Difficile | Naturelle |
| Queries | Puissants (JOINs) | Limités |
| Dénormalization | Rare | Courant |
| Joins | Facile | Difficile (combiner après) |
| Use Case | Structured data | Flexible, scalable data |

### Quand Utiliser Quoi?

**SQL (PostgreSQL, MySQL):**
- Données structurées, schema stable
- Relations complexes
- Besoin d'ACID
- Queries complexes
- Ex: E-commerce (users, orders, products - tout lié)

**NoSQL Document (MongoDB):**
- Données flexibles, schema change fréquemment
- Pas besoin de complex JOINs
- Scalabilité horizontale importante
- Imbrication naturelle de données
- Ex: Content management (articles, comments - pas besoin de rigid relations)

**Key-Value (Redis):**
- Caching
- Sessions
- Real-time data
- Queues

**Graph (Neo4j):**
- Social networks
- Recommendations
- Knowledge graphs

---

## MIGRATION DE BASES DE DONNÉES

### Migration MySQL → PostgreSQL

**Contexte:** Vous avez une grosse application MySQL en production avec des millions d'utilisateurs. Besoin de migrer vers PostgreSQL sans downtime.

#### Phase 1: Préparation (Week 1)

**Étape 1a - Analyse et Planning:**
- Auditer le schéma MySQL (tables, indices, triggers)
- Identifier les différences MySQL vs PostgreSQL
- Plannifier la stratégie de failover

**Étapes 1b - Infratsructure Setup:**
- Provisionner serveur PostgreSQL
- Configurer la réplication (si possible)
- Setup monitoring

#### Phase 2: Migration Initiale (Week 2-3)

**Approche: Dual-Write Pattern**

**Jour 1 - Setup Replication:**
```
MySQL (Current)
  ↓ Replication (one-way)
PostgreSQL (New, read-only)

Application STILL writes to MySQL
```

**Outils:**
- `mysqldump` + `psql` pour la copie initiale
- Logical replication ou WAL replication si disponible
- Outils comme: `AWS DMS`, `Maxwell`, `Debezium`

**Validation:**
```
Comparer chaque table:
SELECT COUNT(*) FROM table_mysql = SELECT COUNT(*) FROM table_postgres
Comparer checksums pour valider la data integrity
```

#### Phase 3: Dual-Write Pattern (Week 4-5)

**Créer une couche d'abstraction:**
```java
interface DatabaseWriter {
    void insertUser(User user);
    void updateUser(User user);
}

class DualDatabaseWriter implements DatabaseWriter {
    private MySQLConnection primary;
    private PostgreSQLConnection secondary;
    
    public void insertUser(User user) {
        // Écrire aux DEUX
        primary.insertUser(user);          // Garantie succès
        try {
            secondary.insertUser(user);    // Si échoue, log seulement
        } catch (Exception e) {
            logger.warn("PostgreSQL write failed, will retry", e);
        }
    }
}
```

**Avantages:**
- Les deux DBs en sync en cas d'erreur
- Facile à rollback (lancer MySQL seulement)

**Inconvénients:**
- Légère latency (écrit deux fois)
- Code application change

#### Phase 4: Cutover (Week 6)

**Jour du Cutover (dimanche minuit, traffic bas):**

**Pré-Cutover:**
1. Arrêter les écritures à MySQL (read-only mode)
2. Laisser la réplication catch up complètement
3. Vérifier final checksums (MySQL data == PostgreSQL data)

**Cutover:**
```
1. DNS/Application Config Change:
   database.host = "postgresql-server" (was "mysql-server")

2. Application redémarrage
   ↓
   Erreur potentielle: Connection strings
   Checker le pool de connexion

3. Monitor:
   - Error logs
   - Response time
   - Database connections

4. Résultats:
   - Si OK: Garder PostgreSQL
   - Si Problème: Rollback (revenir à MySQL)
```

**Rollback Strategy (si nécessaire):**
```
1. Arrêter application
2. Change DNS back to MySQL
3. Restart application
4. Investiguer la cause
5. Fix et retry
```

#### Phase 5: Post-Migration (Week 7+)

**Validation Extensive:**
- Audit tous les data types (MySQL INT(11) vs PostgreSQL INT)
- Tester tous les queries and procedures
- Performance testing
- Débrief et documentation

**Cleanup (après 1 semaine de stabilité):**
- Supprimer dual-write code
- Arrêter MySQL replication
- Garder MySQL comme backup pendant quelques jours
- Puis shutdownMySQL

### Migration MongoDB → PostgreSQL (Denormalized → Normalized)

**Contexte:** MongoDB: document store avec données dénormalisées. PostgreSQL: schema relationnel. Besoin de restructurer et normaliser.

#### Complexité Supplémentaire

**MongoDB Structure:**
```
Collection: orders
{
  _id: ObjectId(...),
  customer: {
    name: "Alice",
    email: "alice@...",
    address: {
      street: "...",
      city: "Paris"
    }
  },
  items: [
    { product_id: "prod1", name: "Laptop", price: 1000 },
    { product_id: "prod2", name: "Mouse", price: 25 }
  ],
  total: 1025
}
```

**PostgreSQL Structure (Normalized):**
```
Table: orders
├─ id (PK)
├─ customer_id (FK)
├─ total
└─ created_at

Table: customers
├─ id (PK)
├─ name
├─ email
├─ address_id (FK)

Table: addresses
├─ id (PK)
├─ street
├─ city

Table: order_items
├─ id (PK)
├─ order_id (FK)
├─ product_id (FK)
├─ name
├─ price
```

#### Migration Strategy

**Phase 1: ETL (Extract, Transform, Load)**
```
MongoDB → Normalize → PostgreSQL

ETL Steps:
1. Extract Order document
2. Extract customer → insert customers table
3. Extract address → insert addresses table
4. Insert order → orders table
5. Insert items → order_items table
6. Validate foreign keys
```

**Code Example:**
```python
from pymongo import MongoClient
import psycopg2

mongo_client = MongoClient('mongodb://...')
pg_conn = psycopg2.connect('postgresql://...')

for order in mongo_client.orders.find():
    # Extract and normalize
    customer_id = pg_insert_customer(order['customer'])
    address_id = pg_insert_address(order['customer']['address'])
    
    update_customer_address(customer_id, address_id)
    
    order_id = pg_insert_order(customer_id, order['total'])
    
    for item in order['items']:
        pg_insert_order_item(order_id, item)
```

**Phase 2: Dual-Read Pattern**

Pendant la migration, code qui reads:
- Try PostgreSQL first (new)
- If not found, fallback to MongoDB (old)
- Cache the result

```java
public Order findOrder(String orderId) {
    // Try new DB first
    Order order = postgresDB.findOrder(orderId);
    if (order != null) return order;
    
    // Fallback to old DB
    Order mongoOrder = mongoDBfindOrder(orderId);
    if (mongoOrder != null) {
        // Cache in PostgreSQL for next time
        postgresDB.insert(mongoOrder);
    }
    return mongoOrder;
}
```

**Phase 3: Validation et Cutover**

- Comparer results: MongoDB queries vs PostgreSQL queries
- Performance benchmarking
- Cutover: Point code to PostgreSQL exclusively
- Cleanup: Archive MongoDB

### Migration avec Zero-Downtime: Stratégies Avancées

#### Blue-Green Deployment

```
Blue (Current Production):
├─ Application instances
├─ MySQL Instance
└─ Load Balancer pointing here

Green (New Production):
├─ Application instances (ready)
├─ PostgreSQL Instance (ready)
└─ Load Balancer NOT pointing (yet)

Cutover: Flipping load balancer from Blue → Green
```

**Avantages:**
- Instant switchover
- Easy rollback (flip back to Blue)

**Désavantages:**
- Besoin de doublé infrastructure
- Coûteux

#### Shadow Traffic Pattern

```
Real Users:
├─ Request → MySQL (Results used)
└─ Request also forwarded to PostgreSQL (Results discarded)

PostgreSQL serves shadow traffic, validating it can handle load BEFORE cutover
```

**Avantages:**
- Test réel sous la vraie charge
- Pas de downtime pendant testing
- Déceler performance issues early

#### Canary Deployment

```
10% of traffic → PostgreSQL
90% of traffic → MySQL

Monitor for:
- Errors
- Latency differences
- Data inconsistencies

If OK after 1 hour:
15% → PostgreSQL
...continuing until 100%
```

**Avantages:**
- Graduellement move traffic
- Easy rollback if issues
- Low risk

---

## CHECKLIST DE PRÉPARATION À L'ENTRETIEN

### Avant l'Entretien

- [ ] Comprendre Big O et quand utiliser chaque structure de données
- [ ] Pratiquer l'explication du cycle de vie Spring IoC (6 phases)
- [ ] Pouvoir dessiner l'architecture du broker Kafka
- [ ] Comprendre le mécanisme proxy @Transactional et limitations
- [ ] Préparer 2-3 exemples SOLID avec code
- [ ] Connaître les trade-offs ACID vs SAGA
- [ ] Comprendre le problème N+1 query et les fixes
- [ ] Être à l'aise avec les stratégies de cache
- [ ] Comprendre les algorithmes de load balancing
- [ ] Expliquer Event Loop Node.js simplement
- [ ] Décrire la migration Monolith → Microservices
- [ ] Comparer SQL vs NoSQL avec exemples
- [ ] Discuter de DDD et bounded contexts
- [ ] Expliquer CQRS et Event Sourcing

### Points Clés de Conversation

1. **Trade-offs:** Toujours mentionner les trade-offs. "X est plus rapide mais utilise plus de mémoire, Y est plus lent mais sûr."
2. **Scalabilité:** "Si nous avions 1M requests/s, notre approche changerait-elle?"
3. **Production:** Connecter théorie aux scénarios de production réels
4. **Diagrammes:** Dessiner les systèmes, pas seulement en parler
5. **Questions:** Observer les questions clarificatrices à l'intervieweur - montre la profondeur

### Erreurs Courantes à Éviter

- [ ] Prétendre ArrayList et LinkedList ont la même performance
- [ ] Penser ArrayList.contains() est O(1)
- [ ] Ne pas comprendre que @Transactional ne fonctionne pas sur les méthodes privées
- [ ] Confondre Kafka et RabbitMQ (architectures différentes)
- [ ] Ne pas savoir que CGLIB proxy existe
- [ ] Penser que ACID est toujours nécessaire (les systèmes eventually consistent existent)
- [ ] Oversimplifier le caching (ignorer l'invalidation du cache)
- [ ] Ne pas comprendre les hotspots de sharding
- [ ] Confondre synchrone et asynchrone dans les microservices
- [ ] Penser que la migration DB est simple sans complexité

---

## PENSÉES FINALES

Ce guide couvre l'étendue des connaissances attendues aux entretiens mid-level à senior/architect. La clé est:

1. **Profondeur plutôt que largeur:** Comprendre chaque sujet profondément, pas seulement la terminologie
2. **Trade-offs:** Chaque design a des coûts et des bénéfices
3. **Pensée d'Échelle:** Concevoir pour des millions d'utilisateurs, pas seulement un utilisateur
4. **Mentalité Production:** Penser aux défaillances, récupération, débogage
5. **Théorie d'abord:** Comprendre pourquoi, pas seulement comment

**Bonne chance à l'entretien!**

