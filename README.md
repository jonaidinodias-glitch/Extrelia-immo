# Extrélia Immo — Agent immobilier IA (`extrelia-immo`)

> *Le juste prix, sans hésiter.* — Fait par Saïd

Plateforme immobilière IA sur le modèle des comparateurs : **100 % gratuite pour les particuliers**, payante pour les professionnels (clics, leads qualifiés, abonnement + enchères de zone). Aucune commission sur les ventes.

Site 100 % statique (HTML + Tailwind CSS via CDN + JavaScript), prêt pour **GitHub Pages**, installable comme une application (**PWA**) sur iPhone et Android.

---

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet : accueil, simulateur IA, formulaire de capture, Espace Pros, FAQ |
| `manifest.json` | Configuration de l'application installable (nom, couleurs, icônes) |
| `sw.js` | Service worker : cache hors ligne et installation PWA |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes de l'application (obligatoires pour l'installation) |
| `mentions-legales.html`, `confidentialite.html` | Pages légales (compléter les champs surlignés en jaune : adresse, SIRET, e-mail, date) |
| `README.md` | Ce guide |

---

## Grille tarifaire pros (interne — NON affichée sur le site)

Le site n'affiche pas les prix pros : le pro demande ses tarifs via le formulaire (offre d'appel : **3 leads offerts**), puis vous le rappelez pour lui proposer un prix adapté à sa zone.

| Formule | Fourchette de négociation |
|---|---|
| Clic | 2 € – 4 € |
| Lead qualifié | 50 € – 180 € (selon vente, achat, location) |
| Abonnement + enchères de zone | 149 € – 399 €/mois |

---

## 1. Configurer Formspree (obligatoire pour recevoir les demandes)

L'adresse `https://formspree.io` seule ne reçoit rien : chaque formulaire a besoin de **son identifiant**.

1. Créez un compte gratuit sur https://formspree.io
2. Cliquez sur **New Form**, nommez-le « Extrélia Immo — Leads particuliers ».
3. Copiez l'adresse fournie, du type `https://formspree.io/f/abcdwxyz`.
4. Créez un second formulaire « Extrélia Immo — Partenaires » (conseillé, pour séparer les flux).
5. Dans `index.html`, remplacez les **2 occurrences** de `https://formspree.io/f/VOTRE_ID_FORMSPREE` :
   - formulaire `id="leadForm"` → identifiant « Leads particuliers »
   - formulaire `id="proForm"` → identifiant « Partenaires »

Tant que l'identifiant n'est pas remplacé, le site affiche un message d'avertissement au lieu d'envoyer.

Chaque lead particulier contient automatiquement le champ `analyse_ia` (ville, surface, budget, estimation, score), prêt à être revendu à l'agence.

> Plan gratuit Formspree : 50 envois/mois. Passez à une offre payante dès que le volume augmente.

---

## 2. Mettre en ligne sur GitHub Pages

1. Sur https://github.com, cliquez sur **+** → **New repository**.
2. Nom : `extrelia-immo` · Visibilité : **Public** · cliquez sur **Create repository**.
3. Cliquez sur **uploading an existing file**, puis déposez **tous les fichiers** (y compris les 3 icônes PNG).
4. Cliquez sur **Commit changes**.
5. Allez dans **Settings** → **Pages**.
6. Dans **Branch**, choisissez `main` et le dossier `/ (root)`, puis **Save**.
7. Après 1 à 2 minutes, le site est en ligne sur : `https://VOTRE-PSEUDO.github.io/extrelia-immo/`

Tous les chemins sont relatifs (`./`), le site fonctionne donc directement dans un sous-dossier GitHub Pages.

---

## 3. Installer l'application

- **Android (Chrome)** : ouvrez le site → bouton **📲 Installer** (ou menu ⋮ → « Installer l'application »).
- **iPhone (Safari obligatoire)** : ouvrez le site → bouton **Partager** → **Sur l'écran d'accueil**. Une bulle d'aide s'affiche automatiquement.

L'application s'ouvre ensuite en plein écran, avec son icône, et la page reste consultable hors ligne.

---

## 4. Mettre à jour le site

1. Modifiez les fichiers sur GitHub (icône crayon ✏️ → **Commit changes**).
2. Dans `sw.js`, augmentez la version : `extrelia-immo-v1.0.0` → `extrelia-immo-v1.0.1`.
   Sans cela, les téléphones ayant installé l'appli peuvent garder l'ancienne version en cache.

---

## 5. Personnaliser

- **Prix au m²** : objet `CITY_PRICES` dans le script de `index.html`. Les valeurs fournies sont **indicatives (démonstration)**. Pour un service réel, utilisez les données publiques **DVF** (Demandes de valeurs foncières, data.gouv.fr).
- **Textes Espace Pros / offre d'appel** : section `id="pros"` de `index.html`.
- **Couleurs** : classes `btn-grad`, `grad-text` dans la balise `<style>`.
- **Icônes** : remplacez les 3 fichiers PNG en gardant les mêmes noms et tailles (192×192, 512×512, 180×180).

---

## 6. Points à vérifier avant le lancement commercial

Ce ne sont pas des conseils juridiques : faites valider par un juriste ou un avocat.

- **Mentions légales et confidentialité** : pages fournies, à compléter (adresse, SIRET, e-mail, date). **CGV pros** : à rédiger avant la première facturation.
- **RGPD** : la case de consentement est en place ; tenez un registre des traitements et indiquez la durée de conservation des leads.
- **Transparence des plateformes** (Code de la consommation, art. L111-7) : les critères de classement et les positions payantes (enchères de zone) doivent être clairement indiqués. Le site affiche déjà la mention « Sponsorisé ».
- **Pas de commission au succès** : percevoir une rémunération liée à la réalisation d'une vente relève de la **loi Hoguet** (carte professionnelle T). Option volontairement retirée ; ne pas l'ajouter sans carte T et avis juridique.
- **Estimations** : elles restent indicatives et non contractuelles (déjà indiqué sur le site).

---

## 7. Évolutions possibles

- Brancher une vraie IA (API) via une fonction serverless (Cloudflare Workers, Netlify Functions) pour ne jamais exposer de clé dans le code.
- Remplacer les prix de démonstration par les données DVF.
- Tableau de bord pro (suivi des clics et des leads, facturation).

---

Fait par Saïd
