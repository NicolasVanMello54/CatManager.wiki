# Cahier des Charges — CatManager

## 1. Présentation du projet

### 1.1 Contexte et objectif
**CatManager** est une application de gestion d'un refuge félin développée en Python selon le paradigme de la **Programmation Orientée Objet (POO)**. L'objectif est de modéliser fidèlement le fonctionnement quotidien d'un refuge : accueil des chats, attribution des cages selon l'état sanitaire, suivi des soins, gestion des pièces spécialisées et enregistrement des adoptions.

### 1.2 Périmètre technique
* **Langage :** Python 3.13
* **Approche :** Architecture orientée objet pure (encapsulation, agrégation, composition, héritage, polymorphisme, gestion d'exceptions personnalisées).
* **Structure du projet :**
  ```text
  CatManager/
  ├── domaine/
  │   ├── __init__.py
  │   ├── chat.py
  │   ├── cage.py
  │   ├── piece.py
  │   ├── refuge.py
  │   ├── adoptant.py
  │   ├── adoption.py
  │   └── exceptions.py
  ├── tests/
  │   └── test_domaine.py
  ├── main.py
  └── README.md
  ```

---

## 2. Modèle du domaine (Diagramme conceptuel)

```text
Refuge
 ├── pieces : list[Piece]
 │    └── Piece (classe mère)
 │         ├── Quarantaine (sous-classe)
 │         └── SalleAdoption (sous-classe)
 │              └── cages : list[Cage]
 │                   └── chat : Chat | None
 └── adoptions : list[Adoption]
      └── Adoption ──► (Chat, Adoptant)
```

---

## 3. Spécifications détaillées des classes

### 3.1 `Chat` (`domaine/chat.py`)
Représente un pensionnaire du refuge.

* **Attributs privés (`__`) :**
  * `nom` (`str`) : nom du chat (non vide).
  * `age` (`int`) : âge en années (positif ou nul).
  * `couleur` (`str`) : couleur du pelage.
  * `sexe` (`str`) : `"Mâle"` ou `"Femelle"`.
  * `sterilise` (`bool`) : indique si le chat est stérilisé.
  * `vaccine` (`bool`) : indique si les vaccins sont à jour (`False` par défaut).
  * `etat_sante` (`str`) : statut parmi `"sain"`, `"malade"`, `"en soin"` (`"sain"` par défaut).
  * `adopte` (`bool`) : indique si le chat a déjà été adopté (`False` par défaut).
* **Propriétés (`@property`) :**
  * Accès en lecture seule à chacun des attributs.
* **Méthodes métier :**
  * `steriliser()` : passe l'attribut `sterilise` à `True`.
  * `vacciner()` : passe l'attribut `vaccine` à `True`.
  * `changer_etat_sante(nouvel_etat)` : met à jour l'état de santé après validation de la valeur.
  * `est_adoptable()` : retourne `True` uniquement si le chat est **stérilisé**, **vacciné**, dans l'état **`"sain"`** et **non encore adopté**.
  * `marquer_comme_adopte()` : passe `adopte` à `True`.
  * `__str__()` : affiche une fiche récapitulative lisible du chat.
  * `__eq__(other)` : compare deux chats sur la base de leur identité métier (ex. : nom, âge, couleur et sexe).

---

### 3.2 `Cage` (`domaine/cage.py`)
Représente un emplacement individuel pouvant héberger un seul chat à la fois.

* **Attributs privés (`__`) :**
  * `num` (`int`) : numéro identifiant de la cage (unique au sein d'une même pièce).
  * `propre` (`bool`) : état d'hygiène (`True` par défaut).
  * `chat` (`Chat | None`) : instance du chat présent, ou `None` si la cage est vide.
* **Propriétés (`@property`) :**
  * `num`, `propre`, `chat`.
* **Méthodes métier :**
  * `est_libre()` : retourne `True` si `chat` vaut `None`.
  * `placer_chat(chat)` :
    * Vérifie que `chat` est bien une instance de `Chat`.
    * Vérifie que la cage est libre (sinon lève `CageOccupeeError`).
    * Vérifie que la cage est propre (sinon lève `CageSaleError`).
    * Assigne le chat à la cage.
  * `retirer_chat()` :
    * Vérifie qu'un chat est bien présent (sinon lève `CageVideError`).
    * Libère la cage (`chat = None`), passe `propre` à `False` et retourne l'instance du `Chat` retiré.
  * `nettoyer()` :
    * Vérifie que la cage est vide avant nettoyage (sinon lève `CageOccupeeError`).
    * Passe `propre` à `True`.
  * `__str__()` : indique le numéro de la cage, son état de propreté et le nom du chat occupant (ou `"Libre"`).
  * `__eq__(other)` : deux cages sont considérées égales si elles ont le même `num`.

---

### 3.3 `Piece` et ses spécialisations (`domaine/piece.py`)
Représente une salle du refuge regroupant un ensemble limité de cages.

#### Classe mère : `Piece`
* **Attributs privés (`__`) :**
  * `nom` (`str`) : nom de la pièce.
  * `capacite_max` (`int`) : nombre maximal de cages que la pièce peut contenir.
  * `cages` (`list[Cage]`) : liste des cages installées dans la pièce.
* **Propriétés (`@property`) :**
  * `nom`, `capacite_max`.
  * `cages` : retourne une **copie** de la liste (`list(self.__cages)`) afin de préserver l'encapsulation.
* **Méthodes métier :**
  * `ajouter_cage(cage)` :
    * Vérifie que la capacité maximale n'est pas atteinte (sinon lève `CapaciteDepasseeError`).
    * Vérifie qu'une cage portant le même numéro n'existe pas déjà dans la pièce (sinon lève `DoublonCageError`).
    * Ajoute la cage à la liste.
  * `peut_accueillir_chat(chat)` : méthode destinée à être redéfinie dans les sous-classes (retourne `True` par défaut pour une pièce standard).
  * `installer_chat_dans_cage(chat, num_cage)` :
    * Vérifie que le chat respecte les règles d'admission de la pièce via `peut_accueillir_chat(chat)` (sinon lève `AdmissionRefuseeError`).
    * Recherche la cage correspondant à `num_cage` (sinon lève `CageIntrouvableError`) et y place le chat.
  * `lister_cages_libres()` : retourne la liste des cages libres et propres de la pièce.
  * `compter_chats()` : retourne le nombre total de chats actuellement hébergés dans la pièce.

#### Sous-classe 1 : `Quarantaine(Piece)`
* **Règle d'admission (`peut_accueillir_chat`) :**
  * N'accepte que les chats dont l'état de santé est `"malade"` ou `"en soin"`, **ou** qui ne sont pas encore vaccinés (`vaccine == False`).
  * Refuse tout chat sain et déjà vacciné (`AdmissionRefuseeError`).

#### Sous-classe 2 : `SalleAdoption(Piece)`
* **Règle d'admission (`peut_accueillir_chat`) :**
  * N'accepte que les chats dont l'état de santé est `"sain"` **et** qui sont vaccinés (`vaccine == True`).
  * Refuse les chats malades, en soin ou non vaccinés (`AdmissionRefuseeError`).

---

### 3.4 `Adoptant` (`domaine/adoptant.py`)
Représente un particulier souhaitant adopter un chat.

* **Attributs privés (`__`) :**
  * `nom` (`str`)
  * `prenom` (`str`)
  * `telephone` (`str`)
  * `autres_animaux` (`bool`)
  * `type_logement` (`str` : `"appartement"` ou `"maison"`)
* **Propriétés (`@property`) :**
  * Accès en lecture à tous les attributs.
* **Méthodes métier :**
  * `mettre_a_jour_contact(telephone, type_logement, autres_animaux)` : permet d'actualiser les coordonnées ou la situation du foyer.
  * `__str__()` : affiche l'identité et le profil du foyer de l'adoptant.

---

### 3.5 `Adoption` (`domaine/adoption.py`)
Classe d'association formalisant le lien entre un `Chat` et un `Adoptant`.

* **Attributs privés (`__`) :**
  * `chat` (`Chat`)
  * `adoptant` (`Adoptant`)
  * `date_adoption` (`date`)
  * `frais` (`float`)
* **Propriétés (`@property`) :**
  * Accès en lecture à `chat`, `adoptant`, `date_adoption` et `frais`.
* **Règles à l'instanciation / validation :**
  * Vérifie que `chat.est_adoptable()` est `True` (sinon lève `ChatNonAdoptableError`).
  * Vérifie que les frais d'adoption sont positifs ou nuls.
  * Marque le chat comme adopté (`chat.marquer_comme_adopte()`).

---

### 3.6 `Refuge` (`domaine/refuge.py`)
Point d'entrée principal coordonnant les pièces, les transferts et les adoptions.

* **Attributs privés (`__`) :**
  * `nom` (`str`)
  * `localisation` (`str`)
  * `pieces` (`list[Piece]`)
  * `adoptions` (`list[Adoption]`)
* **Propriétés (`@property`) :**
  * `nom`, `localisation`.
  * `pieces` et `adoptions` : retournent des copies des listes internes.
* **Méthodes métier :**
  * `ajouter_piece(piece)` : ajoute une pièce en vérifiant qu'aucune pièce ne porte déjà ce nom.
  * `rechercher_chat(nom_chat)` : parcourt l'ensemble des pièces et cages pour retrouver le chat et retourne un tuple `(piece, cage, chat)` ou `None` s'il est introuvable.
  * `transferer_chat(nom_chat, nom_piece_dest, num_cage_dest)` :
    * Localise le chat dans sa pièce et cage actuelles.
    * Vérifie que la pièce de destination accepte ce chat (`peut_accueillir_chat`) et que la cage cible est libre et propre **avant** de retirer le chat de sa cage d'origine (garantit l'intégrité des données en cas d'erreur).
    * Effectue le déplacement.
  * `enregistrer_adoption(nom_chat, adoptant, frais)` :
    * Localise le chat dans le refuge.
    * Crée l'objet `Adoption` (qui valide l'adoptabilité).
    * Retire le chat de sa cage et ajoute l'adoption à l'historique du refuge.
  * `lister_chats_adoptables()` : retourne la liste de tous les chats présents dans le refuge remplissant les conditions d'adoption.
  * `calculer_taux_occupation()` : calcule le pourcentage de cages occupées par rapport au nombre total de cages installées dans le refuge.

---

## 4. Hiérarchie des exceptions (`domaine/exceptions.py`)

Toutes les erreurs métier héritent d'une exception racine commune `RefugeError(Exception)` :

| Exception | Cas de déclenchement |
| :--- | :--- |
| `RefugeError` | Classe mère de toutes les exceptions du domaine. |
| `CageOccupeeError` | Tentative d'ajouter un chat ou de nettoyer une cage déjà occupée. |
| `CageVideError` | Tentative de retirer un chat d'une cage déjà vide. |
| `CageSaleError` | Tentative de placer un chat dans une cage qui n'a pas été nettoyée. |
| `CapaciteDepasseeError` | Tentative d'ajouter une cage au-delà de `capacite_max` de la pièce. |
| `DoublonCageError` | Tentative d'ajouter une cage avec un numéro déjà existant dans la pièce. |
| `AdmissionRefuseeError` | Le chat ne respecte pas les conditions sanitaires de la pièce (`Quarantaine` ou `SalleAdoption`). |
| `ChatNonAdoptableError` | Tentative d'adoption d'un chat non stérilisé, non vacciné, malade ou déjà adopté. |
| `ElementIntrouvableError` | Chat, cage ou pièce introuvable lors d'une recherche ou d'un transfert. |

---

## 5. Règles de conception et bonnes pratiques imposées

1. **Encapsulation :** Aucun attribut ne doit être modifié directement depuis l'extérieur des classes. Toute modification d'état passe par une méthode métier dédiée.
2. **Protection des collections :** Les getters de listes (`cages`, `pieces`, `adoptions`) doivent systématiquement renvoyer une copie (`list(...)`) pour empêcher toute modification externe via `.append()` ou `.remove()`.
3. **Validation défensive :** Les constructeurs (`__init__`) doivent valider les types et valeurs critiques (ex. : âge négatif, capacité nulle ou négative, chaîne vide) en levant des `ValueError` ou `TypeError`.
4. **Conventions PEP 8 :**
   * Noms de classes en `PascalCase` (`Chat`, `Cage`, `Piece`, `Quarantaine`, `SalleAdoption`, `Adoptant`, `Adoption`, `Refuge`).
   * Noms de méthodes, variables et fichiers en `snake_case` (`ajouter_cage`, `placer_chat`, `est_adoptable`).

---

## 6. Plan de développement par étapes

- [ ] **Étape 1 — Socle `Chat`, `Cage`, `Piece`, `Refuge` :** Mettre en place l'architecture de base, les propriétés, les méthodes `__str__` et `__eq__`, ainsi que le nettoyage et la propreté des cages.
- [ ] **Étape 2 — Gestion des exceptions :** Créer `domaine/exceptions.py` et intégrer les vérifications dans toutes les méthodes critiques.
- [ ] **Étape 3 — Héritage et polymorphisme :** Implémenter `Quarantaine` et `SalleAdoption` et tester la méthode `transferer_chat` entre ces deux pièces.
- [ ] **Étape 4 — Module d'adoption :** Créer `Adoptant` et `Adoption`, puis relier `enregistrer_adoption` dans `Refuge`.
- [ ] **Étape 5 — Tests et simulation :** Écrire des tests unitaires (`unittest` ou `pytest`) couvrant les cas nominaux et chaque exception, puis créer un scénario complet dans `main.py`.