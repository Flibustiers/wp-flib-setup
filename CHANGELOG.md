# Changelog

## 2.5.0 — 16/12/2026

- Nouveau mu-plugin installé d'office : Flib – Maintenance (`Flibustiers/wp-flib-maintenance`) — page de maintenance aux couleurs du site (nom, logo, fond, message, lien vers l'agence), bouton « Maintenance » dans la barre d'admin, même page pendant les mises à jour de WordPress. Réglages dans Réglages › Maintenance. **Le jeton GitHub doit avoir accès à `wp-flib-maintenance`.**

## 2.4.0 — 15/12/2026

- Nouveau mu-plugin installé d'office : Flib – Sécurité (`Flibustiers/wp-flib-securite`) — XML-RPC coupé, énumération des comptes bloquée, version masquée, en-têtes de sécurité et bloc `.htaccess` (listing des dossiers, `readme.html`, sauvegardes `.sql` / `.bak` oubliées…). **Le jeton GitHub doit avoir accès à `wp-flib-securite`.**
- Étape .htaccess : quand Flib – Sécurité est en place, le setup n'écrit plus son propre bloc d'en-têtes (le mu-plugin l'écrit au premier passage dans l'admin) et retire l'ancien s'il existe.
- wp-config.php : `DISALLOW_FILE_EDIT` à `true` (case cochée par défaut). Le bloc FLIB WP SETUP accepte désormais les constantes booléennes.

## 2.3.0 — 04/12/2026

- Flib'Consent installé d'office (`Flibustiers/wp-flib-consent`) : bandeau cookies maison conforme CNIL + Google Consent Mode v2.
- tarteaucitron.io retiré de la liste des extensions (remplacé par Flib'Consent).
- FLIB - Mondial Relay (`Flibustiers/wp-flib-mondial-relay`) proposé, décoché par défaut (sites WooCommerce uniquement).
- Reprend l'étape « Mu-plugins » de la 2.2.0 (Flib Images WebP), jamais publiée seule.

## 2.2.0 — 25/11/2026

- Nouvelle étape « Mu-plugins » : création du dossier `wp-content/mu-plugins` s'il n'existe pas et installation des mu-plugins maison depuis leur dernière release GitHub (seul le fichier principal est copié).
- Premier mu-plugin installé d'office : Flib Images WebP (`Flibustiers/wp-flib-images-webp`) — réduction à 2000 px et conversion WebP des JPEG / PNG à l'envoi dans la médiathèque.
- Liste `mu_plugins` ajoutée dans `flib_setup_config()`, case à cocher dans le formulaire.

## 2.1.3 — 23/11/2026

- Flib'SEO installé d'office (`Flibustiers/wp-flib-seo`, release 1.0.0) : référencement maison en remplacement de Yoast.

## 2.1.2 — 23/11/2026

- Flib'Up installé depuis son dépôt dans l'organisation : `Flibustiers/wp-flib-up` (release 1.2.0).

## 2.1.1 — 23/11/2026

- Flib'Up : dépôt corrigé (`ClementFlib/flibup_plugin`, public), l'installation ne renvoie plus « introuvable ».

## 2.1.0 — 23/11/2026

- Jeton GitHub intégré au fichier de la release (secret de dépôt `FLIB_GITHUB_TOKEN`, injecté par la GitHub Action) : plus aucune saisie dans le formulaire. Le code versionné ne contient jamais le jeton.
- Le champ reste disponible (« Utiliser un autre jeton ») pour forcer un autre jeton.
- Le jeton utilisé est enregistré dans wp-config.php seulement s'il diffère de celui déjà présent.

## 2.0.0 — 23/11/2026

Passage d'une extension à un **fichier unique** (`flib-setup.php`) à déposer à la racine du site depuis le gestionnaire de fichiers N0C.

Nouveautés
- Connexion administrateur WordPress dans le fichier lui-même (fonctionne même si l'administration n'est pas encore accessible par l'URL temporaire).
- URL temporaire : `WP_HOME` / `WP_SITEURL` écrits dans wp-config.php (bloc à repères, sauvegarde avant modification).
- Champ « Nom du site ».
- Import du favicon et du manifest (zip ou dossier) + mu-plugin `flib-favicon.php`.
- Installation de flib-base depuis GitHub, thème enfant au nom du site, suppression des autres thèmes.
- Installation des extensions maison (GitHub) et WordPress.org ; listes modifiables en haut du fichier.
- Enregistrement de `FLIB_GITHUB_TOKEN` dans wp-config.php.
- Choix des étapes par cases à cocher, compte rendu détaillé.
- Sécurité : validité de 2 heures après dépôt, 5 essais de connexion, suppression automatique.

Corrections par rapport à la 1.0
- La suppression du contenu ne touche plus que le contenu de démonstration non modifié (la 1.0 supprimait toutes les pages, articles, commentaires et médias).
- Indexation bloquée par défaut pendant le développement (la 1.0 l'ouvrait).
- Traductions françaises réellement téléchargées (la 1.0 changeait seulement l'option de langue).
- Règles de réécriture écrites dans .htaccess ; fichier créé si absent.
- Page « Politique de confidentialité » distincte des mentions légales.
- Menu rempli et utilisable par flib-base (menu de navigation en blocs).
- En-têtes de sécurité : HSTS sans `includeSubDomains`, `X-XSS-Protection` (obsolète) retiré.
- Suppression de Hello Dolly et Akismet.

## 1.0.0

Extension « FLIB - WP Setup » (Clément GUEZOU) : réglages de base, création des pages, suppression du contenu, en-têtes de sécurité.
