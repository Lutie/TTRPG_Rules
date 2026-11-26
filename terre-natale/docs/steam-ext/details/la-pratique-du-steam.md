## La Pratique du Steam

Un opérateur steam interagit à distance avec les circuits aethériques grâce à ses **lunettes steam**. Ces appareils lui permettent de percevoir, analyser et agir sur les systèmes technologiques environnants.

### Prérequis

L'usage du steam en confrontation requiert :

- Des **lunettes steam** équipées (voir la section équipement).
- La compétence **Steam** (au moins un domaine), accessible uniquement avec une formation en sciences technologiques.

La catégorie des lunettes équipées détermine la puissance maximale des actions réalisables.

### Portée d'opération

Un opérateur peut interagir avec tout système steam situé à une distance maximale de **10 + modificateur de PER** mètres. Les lunettes équipées de l'amélioration *Portée étendue* augmentent cette portée de 5 mètres par niveau.

### Séquence d'intervention

L'interaction steam suit généralement cette séquence :

1. **Percevoir** — détecter la présence de systèmes steam à portée.
2. **Analyser** — obtenir des informations détaillées sur le système ciblé.
3. **Agir** — interagir activement : désactiver, lancer un programme, etc.

Les étapes 1 et 2 peuvent être omises si le système est déjà connu de l'opérateur.

### Actions Steam

Toutes les actions steam partagent les caractéristiques suivantes :

- **Coût** : 2 PS
- **Attribut principal** : Logique (LOG)

#### Percevoir ◆◇

Détecte la présence de systèmes steam dans la zone de portée de l'opérateur.

**Action :** ACTS + ACTL

**Test :** Dés + Steam (G) + Percevoir (C) + modificateur de LOG (A) contre une évaluation (difficulté 10 par défaut, plus élevée pour les systèmes camouflés ou protégés).

**Effet :** En cas de réussite, l'opérateur identifie la présence et la localisation approximative de tout système steam à portée. Le DR peut révéler des informations supplémentaires : nombre de systèmes, type général, niveau de charge.

**Règle spéciale :** Habitude (Steam).

#### Analyser ◆◇

Analyse en détail un système steam identifié : fonctionnement, programmes actifs, améliorations embarquées, niveau de sécurité, failles éventuelles.

**Action :** ACTS + ACTL

**Test :** Dés + Steam (G) + Analyser (C) + modificateur de LOG (A) contre une évaluation (difficulté 10 par défaut).

**Effet :** En cas de réussite, l'opérateur obtient des informations précises sur le système ciblé. Le DR détermine la profondeur de l'analyse : programmes actifs, améliorations, failles exploitables, paramètres modifiables. Sur un automate ou un travailleur, peut également fournir des données tactiques.

**Règle spéciale :** Habitude (Steam).

#### Désactiver ◆

Neutralise tout ou partie des fonctionnalités d'un système technologique.

**Test :** Dés + Steam (G) + Agir (C) + modificateur de LOG (A) contre la difficulté passive de la cible :

| Type de cible | Difficulté |
|---|---|
| Appareil équipé (opérateur actif) | 10 + 5 (si le circuit n'est pas choqué) + mLOG de l'opérateur |
| Créature à circuit fixe | Difficulté statique de la créature |
| Automate mobile | Difficulté de l'automate |

**Effet :** En cas de réussite, le système subit une dégradation par paliers, identique au système de destruction en confrontation. Cette action est limitée à la catégorie des lunettes équipées, **au maximum catégorie 2**.

#### Défense Steam ◆ *(interruption)*

Réduit l'effet d'une action steam adverse.

**Test :** Dés + Steam (G) + Fuir (C) + modificateur de LOG (A) — pour une évaluation.

**Effet :** Le résultat réduit l'effet de l'action adverse comme un blocage physique. L'action n'est pas annulée mais diminuée à hauteur du résultat.

**Règle spéciale :** Cette action est une interruption et suit les règles générales des interruptions (désavantage si non préparé, etc.).

#### Manœuvres Steam

Les manœuvres standards des confrontations s'appliquent au combat steam. Des manœuvres propres au steam s'y ajoutent.

*(Voir le compendium des manœuvres pour la liste complète.)*

### Programmes

Les programmes sont des capacités spécialisées du steam. Ils fonctionnent comme des manœuvres associées à l'action **Agir** : leur coût en action et en PS est celui de cette action. Chaque programme connu occupe un **emplacement de mémoire**.

Le test est toujours réalisé contre une **évaluation** (seuil fixe indiqué ci-dessous). DR désigne le degré de réussite obtenu (1 par tranche de 5 au-dessus du seuil).

| Programme | Éval. | Effet |
|---|---|---|
| **Hacker** | 10 | Pénètre le circuit de la cible et supprime DR programmes ou améliorations « techno ». |
| **Réécrire** | 10 | Modifie DR paramètres logiquement alterables d'un programme ciblé (conditions d'accès, autorisations, comportement, etc). La cible doit avoir été préalablement analysée. |
| **Booster** | 10 | Octroie DR boosts temporaires à la cible : double les effets de ses AML techno, appliqués un par un. Se dissipent en fin de scène. |
| **Overclock** | 10 | Octroie DR surboosts temporaires à la cible : triple les effets de ses AML techno. Se dissipent en fin de scène. Chaque usage déclenche un test de solidité. |
| **EMP** | 10 | Réduit les charges steam de la cible de DR. |
| **Implosion** | 15 | Fait exploser DR charges de la cible : inflige des dégâts physiques en bonus (catégorie DR). |
| **Piège** | 10 | Piège le circuit de la cible : si elle est hackée, le hackeur subit des dégâts mentaux (catégorie DR). |
| **Recharge** | 10 | L'objet ciblé récupère DR charges temporaires. |
