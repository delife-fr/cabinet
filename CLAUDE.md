# CLAUDE.md — Cabinet

À lire en début de session. Ce fichier résume ce qu'il faut savoir pour travailler sur Cabinet.
**Le mettre à jour dans la même PR que chaque nouvelle version** : section « Version en ligne » et historique.

## Version en ligne

- **1.5.1**, en ligne depuis le 2 novembre 2026 (PR #9, déploiement GitHub Pages réussi).
- **1.5.2** (catégories par ordre alphabétique, fenêtres en `<dialog>` natif, messages « Annuler » accessibles) : PR #11,
  en ligne une fois fusionnée.
- Adresse : https://delife-fr.github.io/cabinet/ (GitHub Pages, branche `main`, racine du dépôt).
- Vérifier la version réellement servie :

  ```bash
  curl -s https://delife-fr.github.io/cabinet/ | grep -o "VERSION_APPLI = '[^']*'"
  ```

  Sur le téléphone, le numéro est affiché en bas de Réglages.

## L'application

Appli web (PWA) de gestion pour une psychologue en libéral, pensée pour l'iPhone et installée sur l'écran d'accueil
depuis Safari. Toute l'interface et tout le code (noms, commentaires) sont **en français** ; l'interface vouvoie.

Onglets : **Aujourd'hui** (séances du jour, à pointer, rappels de sauvegarde et de charges fixes), **Planning** (jour ou
semaine, créneaux bloqués, répétition hebdo / 2 semaines / mensuelle), **Patients** (en suivi, en attente, terminés ;
fiche, notes de séance, impayés), **Finances** (encaissé, impayés, charges et catégories, dépenses par catégorie,
provision URSSAF, plafond micro-BNC, import de relevé bancaire), **Réglages** (sauvegarde, sécurité, cabinet, séances,
finances, charges fixes, messages SMS/e-mail, apparence, données).

Confidentialité (données de santé) : **aucun serveur, aucun compte, aucune donnée dans le dépôt**. Tout est chiffré
(AES-GCM 256) dans le navigateur ; la CSP interdit toute connexion vers l'extérieur. Ne jamais ajouter d'appel réseau,
de bibliothèque externe, d'analytics, ni de vraies données de patients (les exemples et les fichiers de test sont inventés).

## Fichiers

- `index.html` : **toute l'appli** (≈ 2 240 lignes) : CSS, puis un seul `<script>` principal. Aucune dépendance, aucun build.
- `sw.js` : service worker (hors ligne). La page : réseau d'abord, copie gardée si le réseau manque ; icônes et manifeste : cache d'abord.
- `manifest.webmanifest`, `icons/` : installation sur l'écran d'accueil.
- `README.md` : documentation pour l'utilisatrice et procédure de publication.

## Organisation de `index.html`

Le commentaire d'en-tête (en haut du fichier) contient l'historique des versions. Ensuite :

- **CSS** en 7 parties : 1. jetons (couleurs claires et sombres, `data-theme`), 2. cadre, 3. cartes et listes, 4. boutons
  et champs, 5. fenêtres (« feuilles » qui montent du bas), 6. rendez-vous, 7. patients, notes, finances (dont relevé).
- **Script** en sections A à K (chercher le titre en majuscules) :
  - **A. DONNÉES** : constantes (`STATUTS_*`, `MODES`, `MODES_CHARGES`, `TEINTES`, `CATEGORIES_DEFAUT`, `REGLAGES`),
    `vierge()`, l'objet global `DB` et **`normaliser()`**.
  - **B. UTILITAIRES** : dates à l'heure locale (chaînes `AAAA-MM-JJ`), formats `F.*`, `eur()`, `esc()`, `norm()`, `pluriel()`.
  - **C. COFFRE** : Web Crypto, IndexedDB, enregistrement `sauver()` (regroupé, 300 ms).
  - **D. PICTOGRAMMES** : `ICONES` (SVG en ligne), `ico(nom, taille)`.
  - **E. CALCULS** : dû, réglé, reste, impayés, `encaissements()`, charges, charges fixes, catégories
    (`categoriesTriees()` : ordre alphabétique pour les choisir, « Autre » en dernier ; l'ordre enregistré ne change pas).
  - **F. BRIQUES D'AFFICHAGE** : `btn()`, `puce()`, `carteRdv()`, `ouvrir()` / `fermer()` (feuilles : `<dialog id="voile">`
    ouvert par `showModal()`), `formulaire()`, `confirmer()`, `toast()` (avec « Annuler » ; zone `#notifs`, annonce par
    `annoncer()`), `supprimerAvecRetour()`.
  - **G. ACCUEIL ET VERROU** : création du coffre, déverrouillage, verrouillage automatique.
  - **H. ROUTEUR** : `#/aujourdhui`, `#/planning`, `#/patients`, `#/patient/<id>`, `#/finances`, `#/reglages` ; `rendre()` redessine la page.
  - **I. PAGES** : une fonction `pageXxx()` par onglet (renvoie `{titre, html, plus}`), puis formulaires, finances,
    import de relevé, réglages, sauvegarde, import de patients, exemples.
  - **J. ACTIONS** : tous les boutons portent `data-action="…"` ; un seul écouteur appelle `ACTIONS[action](el)`.
  - **K. DÉMARRAGE** : `demarrer()`.

## Données

Un seul objet `DB`, chiffré en entier à chaque enregistrement :

- `reglages` : praticien, coordonnées, ADELI, SIRET, tarif, durée, horaires, jours, provision (%), seuil micro-BNC,
  rappel de sauvegarde, délai de verrouillage, mode discret, modèles de messages.
- `patients` : nom, prénom, coordonnées, motif, `statut` (`actif` | `attente` | `termine`), tarif ou durée propres, `import` (lot d'import CSV).
- `rdv` : `patient` (vide = créneau bloqué), date, heure, durée, lieu, `statut` (`prevu` | `honore` | `absent` | `annule`),
  `facturer`, `montant`, `regle` (`{date, mode, montant}` ou `null`), `serie` (répétition).
- `notes` : notes de séance (`patient`, `rdv`, `date`, `texte`).
- `categories` : catégories de charges (`id`, `nom`, `couleur` parmi `TEINTES`).
- `charges` : date, libellé, `categorie`, montant positif, `mode` (`MODES_CHARGES`), `fixe` (id de la charge fixe),
  `note`, `releve` (empreinte de l'opération bancaire importée).
- `fixes` : charges qui reviennent chaque mois (`jour` 1 à 28).
- `recettes` : « autres recettes » (hors séances), avec `releve` si importées.

Les objets d'exemple portent `demo: true` (retirés d'un geste dans Réglages → Données).

**Règle d'or : toute donnée lue (déchiffrée, restaurée, saisie) repasse par `normaliser()`.** Un nouveau champ qui n'y
est pas ajouté **disparaît** au prochain enregistrement.

Stockage :

- IndexedDB, base `cabinet`, magasin `kv` :
  - clé `coffre` : `{app, v, iter, sel, cle:{code, secours, appareil?}, donnees:{iv, ct}, maj}` ;
  - clé `appareil` : clé propre à l'appareil, pour l'option « Ne plus demander le code ».
- localStorage, préférences seulement : `cabinet.theme`, `cabinet.planning`, `cabinet.essais` (essais de code ratés).
- Au verrouillage, `verrouiller()` vide `DB` et les états en mémoire (par exemple `releve`, l'import en cours). Tout
  nouvel état sensible gardé en mémoire doit y être vidé aussi.

## Import d'un relevé bancaire (Finances, en bas)

- Fichier CSV des opérations de la Société Générale. Colonnes du fichier réel : Date transaction, Date comptabilisation,
  Num Compte, Libellé Compte, Libellé opération, Libellé complet, Catégorie, Sous-Catégorie, Montant, Pointée
  (les titres peuvent être abrégés : « Date transac », « Libellé opéra », « Libellé comp »). Exemple de ligne :
  `30/10/2026 ; … ; CARTE X6932 … ; Vie quotidienne ; Alimentation ; -18,24 ; Non`.
- **Choix voulus par l'utilisatrice** :
  - catégorie, sous-catégorie et pointage de la banque ne sont jamais repris ;
  - rien n'est coché d'avance ;
  - elle choisit la catégorie de chaque dépense ;
  - pas de catégorie devinée ni mémorisée.
- Dépenses → `charges`, crédits → `recettes`. Empreinte `releve` = date | montant | libellé normalisé | rang : un relevé
  qui chevauche le précédent ne recrée pas de doublon.
- Code : `COLONNES_RELEVE`, `colonnesReleve()`, `opsReleve()`, `feuilleReleve()`, `importerReleve()`.
- Les anciens exports CSV pour le comptable ont été retirés en 1.5, à la demande. Leur code est dans l'historique
  (`exporterRecettes`, `exporterDepenses`, avant le commit `d876740`).

## Publier une nouvelle version

1. Changer le numéro aux **quatre endroits** :
   - commentaire d'en-tête de `index.html` (ajouter une ligne d'historique `vX.Y : …`) ;
   - `VERSION_APPLI` dans `index.html` ;
   - commentaire d'en-tête de `sw.js` ;
   - `CACHE = 'cabinet-vX.Y'` dans `sw.js`.

   Une correction prend un 3e chiffre (1.5.1).
2. **Recalculer les empreintes CSP** après toute modification d'un `<script>` en ligne, sinon **la page reste blanche**.
   La balise `Content-Security-Policy` liste le SHA-256 (base64) de chaque `<script>` ; ce script les remplace :

   ```bash
   python3 - <<'EOF'
   import re, hashlib, base64
   p = 'index.html'; s = open(p, encoding='utf-8').read()
   h = ["'sha256-" + base64.b64encode(hashlib.sha256(x.encode()).digest()).decode() + "'" for x in re.findall(r'<script>(.*?)</script>', s, re.S)]
   s = re.sub(r"(script-src 'self' )[^;]*;", lambda m: m.group(1) + ' '.join(h) + ';', s, count=1)
   open(p, 'w', encoding='utf-8').write(s); print(' '.join(h))
   EOF
   ```

3. Tester (voir plus bas), mettre à jour `README.md` et **ce fichier** (version en ligne, historique).
4. PR vers `main`, fusionnée par **commit de fusion** (pas de squash) quand l'utilisateur le demande. GitHub Pages publie
   seul. Vérifier :
   - le run « pages build and deployment » dans l'onglet Actions ;
   - la version servie, avec la commande `curl` ci-dessus.

## Tester

Il n'y a pas de tests dans le dépôt. On sert le dossier en local :

```bash
python3 -m http.server 8000
```

Puis on pilote l'appli avec Playwright (Chromium), au format iPhone (390 × 844), en clair et en sombre. Créer un coffre
dans un test :

- `text=Commencer` ;
- `[name=code]` et `[name=code2]` (6 caractères au moins), puis `button[type=submit]` ;
- `#note-ok`, puis `#btn-secours` ;
- facultatif : `[name=exemples]` pour avoir des données d'exemple ;
- `#btn-creer`, puis aller sur `#/finances`, etc.

Dans `page.evaluate`, `DB`, `releve` et `VERSION_APPLI` sont accessibles. Pour un fichier à importer : `page.waitForEvent('filechooser')`.
Vérifier l'absence d'erreurs dans la console : une erreur CSP veut dire que l'empreinte n'a pas été recalculée.

## Pièges connus

- iPhone :
  - un écouteur `touchmove` empêche la page de défiler derrière une feuille ouverte ;
  - les fichiers s'enregistrent par la feuille de partage (`partagerFichier`) ;
  - Safari efface les données d'un site non installé au bout de 7 jours.
- Les textes affichés passent par `esc()`. Les noms de patients passent par `nomAff()` (mode discret : initiales).
- Typographie française : apostrophe `’`, guillemets « … », `pluriel()` pour les accords.
- Une feuille rouverte après une autre (par exemple « + Nouvelle catégorie… ») passe par un rappel `puis(id)` qui la
  rouvre telle qu'elle était.
- Les feuilles sont des `<dialog>` natifs (`showModal()`) : pendant qu'une feuille est ouverte, tout le reste de la page
  est inactif (ni toucher, ni focus, ni lecteur d'écran). Donc :
  - un message pendant une feuille s'affiche dans son en-tête (`messageFeuille()`), et la zone `#notifs` est retenue
    jusqu'à la fermeture ;
  - pas de `role="dialog"`, d'`aria-modal`, de piège à focus ni d'écouteur Échap : le navigateur s'en charge ;
  - ne jamais remettre `overflow:hidden` sur `body` pour bloquer le défilement ; garder l'écouteur `touchmove`, car
    Safari ne respecte pas `overscroll-behavior` sur le voile ;
  - focus à l'ouverture : le champ `autofocus` (retiré sur iPhone pour que le clavier ne surgisse pas), sinon
    « Fermer » ; dans `confirmer()`, « Annuler ».
- « Annuler » garde une copie de `DB` en clair : `sauver()` retire le message (rétablir effacerait la modification
  suivante) ; `verrouiller()` et `ouvrirAppli()` appellent `viderMessages()`.
- GitHub Pages passe les fichiers `.md` par Jekyll : ne pas écrire de doubles accolades ni d'accolade suivie de `%`
  dans un `.md`, cela casserait le déploiement.

## Historique

| Version | Contenu |
|---|---|
| 1.0 | Patients, planning, notes, paiements et impayés, charges, tableau de bord, données chiffrées sur l'appareil |
| 1.1 | Import de patients en CSV (export « Clients » de facture.net) |
| 1.1.1 | Exports protégés contre les formules, sauvegardes, verrouillage |
| 1.2 | Tri par prénom, répétition mensuelle, page figée derrière une fiche |
| 1.3 | Option « Ne plus demander le code » |
| 1.4 | Catégories de charges modifiables, mode de paiement des charges, carte « Dépenses par catégorie » |
| 1.5 | Import de relevé bancaire Société Générale, à la place des exports pour le comptable |
| 1.5.1 | En-têtes de relevé abrégés reconnus |
| 1.5.2 | Catégories de charges par ordre alphabétique dans tous les choix (« Autre » en dernier) ; fenêtres en `<dialog>` natif ; messages accessibles, « Annuler » qui n'expire plus |
