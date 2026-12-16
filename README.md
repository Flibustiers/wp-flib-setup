# FLIB - Setup WordPress (tout-en-un)

Un seul fichier, `flib-setup.php`, à déposer à la racine d'un site WordPress fraîchement créé sur PlanetHoster (N0C). Il met le site en place puis se supprime.

## Utilisation

1. Créer le site WordPress sur PlanetHoster.
2. Télécharger `flib-setup.php` (dernière [release](../../releases/latest)) et le déposer à la racine du site, à côté de `wp-config.php`, avec le gestionnaire de fichiers N0C.
3. Ouvrir `https://<url-temporaire>/flib-setup.php`.
4. Se connecter avec le compte administrateur WordPress, remplir le formulaire (nom du site, URL temporaire pré-remplie, jeton GitHub, favicon), cocher / décocher les étapes, lancer.
5. Lire (et garder si besoin) le compte rendu : le fichier est déjà supprimé du serveur.
6. Une fois le site validé, supprimer les sauvegardes `wp-config-sauvegarde-flib-*.php`.

Le fichier fonctionne même si l'administration n'est pas encore accessible par l'URL temporaire : il charge WordPress lui-même avec cette URL.

## Ce que fait le setup

| Étape | Détail |
|---|---|
| wp-config.php | `WP_HOME` / `WP_SITEURL` = URL temporaire, `FLIB_GITHUB_TOKEN`, `DISALLOW_FILE_EDIT` (éditeur de fichiers coupé dans l'admin). Bloc entre repères `BEGIN/END FLIB WP SETUP`, sauvegarde horodatée avant modification, anciennes définitions commentées. |
| Identité | Nom du site, slogan vidé. |
| Langue | Traductions fr_FR téléchargées, puis celles des extensions et du thème. |
| Réglages | Fuseau Europe/Paris, formats de date, commentaires et pings fermés, 9 articles par page, inscriptions fermées, permaliens `/%postname%/`, indexation bloquée pendant le développement. |
| Contenu par défaut | « Bonjour tout le monde », page d'exemple, brouillon de confidentialité, commentaire de démo : supprimés **seulement s'ils n'ont jamais été modifiés**. Le reste du site n'est jamais touché. |
| Pages | Accueil (page d'accueil statique), Contact, Mentions légales, Politique de confidentialité. |
| Thème | flib-base (dernière release), thème enfant au nom du site copié depuis `theme/flib-enfant`, activation, suppression des autres thèmes. |
| Extensions | Maison (releases GitHub) et WordPress.org, installées et activées. Hello Dolly et Akismet supprimés. |
| Mu-plugins | Dossier `wp-content/mu-plugins` créé si absent ; mu-plugins maison copiés depuis leur dernière release GitHub (fichier principal seul) : Flib Images WebP (conversion WebP à l'envoi), Flib – Sécurité (XML-RPC coupé, énumération des comptes bloquée, en-têtes de sécurité, listing des dossiers et fichiers sensibles bloqués dans le .htaccess), Flib – Maintenance (page de maintenance aux couleurs du site, bouton dans la barre d'admin, même page pendant les mises à jour de WordPress). Toujours actifs, sans mise à jour automatique. |
| Menu | « Menu principal » (Accueil, Contact) pour le bloc Navigation de l'en-tête flib-base. |
| .htaccess | Règles de réécriture WordPress. En-têtes de sécurité (HSTS, nosniff, SAMEORIGIN, Referrer-Policy, Permissions-Policy) : laissés au mu-plugin Flib – Sécurité s'il est installé, sinon écrits par le setup. |
| Favicon | Zip ou dossier : fichiers copiés à la racine, nom du site reporté dans le manifest, balises ajoutées par le mu-plugin `flib-favicon.php`. |

## Sécurité

- Utilisable seulement dans les **2 heures** qui suivent le dépôt du fichier sur le serveur (date d'arrivée `filectime`), puis il se supprime.
- Connexion obligatoire avec un compte **administrateur** WordPress ; 5 essais au maximum, puis suppression.
- Suppression automatique à la fin du setup.
- Fichiers du favicon filtrés (extensions autorisées, SVG sans script, aucun PHP).

## Modifier les listes d'extensions, pages, menu

Tout est en haut du fichier, dans `flib_setup_config()` :

```php
'wporg' => [
    'mon-extension' => ['name' => 'Mon extension', 'default' => true],   // slug WordPress.org
],
'github' => [
    'flib-truc' => ['name' => 'Flib Truc', 'repo' => 'Flibustiers/wp-flib-truc', 'default' => true],
],
'mu_plugins' => [   // seul « file » est copié depuis le .zip de la release dans wp-content/mu-plugins/
    'flib-truc' => ['name' => 'Flib Truc', 'repo' => 'Flibustiers/wp-flib-truc', 'file' => 'flib-truc.php', 'default' => true],
],
```

`default => false` : proposée mais décochée. Après modification : monter `FLIB_SETUP_VERSION`, compléter le CHANGELOG, pousser sur `main` : la GitHub Action vérifie la syntaxe (PHP 7.4 à 8.4) puis crée automatiquement le tag `vX.Y.Z` et la release contenant le fichier.

## Jeton GitHub

Le fichier téléchargé depuis la release **contient déjà le jeton** : rien à saisir dans le formulaire.
Il est injecté par la GitHub Action à partir du secret de dépôt `FLIB_GITHUB_TOKEN` (Settings › Secrets and variables › Actions) ; il n'apparaît jamais dans le code versionné. Ne pas diffuser le fichier de la release hors de l'agence.

Jeton attendu : *fine-grained*, propriétaire Flibustiers, *Only select repositories* : `flib-base` et les dépôts des extensions et mu-plugins maison (dont `wp-flib-images-webp`, `wp-flib-securite` et `wp-flib-maintenance`), permission *Contents : Read-only*. C'est le même que celui des mises à jour intégrées (`FLIB_GITHUB_TOKEN` des sites).

Après un renouvellement du jeton : mettre à jour le secret, puis Actions › « Contrôle et release » › *Run workflow* pour reconstruire le fichier de la release.

## Prérequis

WordPress 6.8+, PHP 7.4+ (8.1+ pour flib-base), écriture directe des fichiers (hébergements N0C).
