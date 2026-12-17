# Maison Ferrand Serrurier — Hérault (34)

Site statique (HTML/CSS/JS, sans build) de Maison Ferrand Serrurier (SOS RENOV), entreprise de serrurerie
intervenant à Montpellier et dans tout l'Hérault (34). Même site, même charte graphique et mêmes prestations
que le site Maison Ferrand du Gard, adapté à l'Hérault.

Logo : `images/logo-clair-court.svg` (fond clair), `images/logo-sombre-court.svg` (fond sombre), icône `images/icone.svg` / `icone.png`,
favicon `favicon.svg` / `favicon.png`, image de partage `logo-partage.png` (sans mention de ville).
Palette : Noir Fonte #121212, Laiton #C9A04A, Ivoire #F4EFE4, Graphite #2A2A2A. Typographies : Archivo Black, DM Sans.

## Structure

- `index.html` : accueil (Montpellier et tout l'Hérault)
- `urgence-serrurier/`, `prestations/` et une page par prestation :
  ouverture de porte, changement de serrure, cylindre (barillet), blindage de porte, porte blindée,
  dépannage après effraction, verrous & renforts, rideau métallique, coffre-fort, contrôle d'accès & serrure connectée
- `zones-intervention/` : les 6 secteurs et la liste de toutes les communes
- Secteurs : Montpellier & métropole, Lunel, Mauguio & Pays de l'Or, Sète & bassin de Thau, Agde, Pézenas & littoral,
  Béziers & Biterrois, Gignac, Clermont & Lodève. Chaque secteur renvoie vers la page de sa ville principale.
- `serrurier/<commune>/` : une page par commune de l'Hérault (341 communes, liste officielle geo.api.gouv.fr).
  Chaque page est **une copie exacte de l'accueil**, avec le nom de la commune partout et **aucune mention de l'Hérault**
  (pratique pour les annonces Google Ads ciblées par ville). Formulaire pré-rempli avec la commune.
- `notre-entreprise/`, `faq/`, `contact/`, `merci/`, `404.html`, mentions légales et confidentialité
- `assets/app.css` et `assets/app.js` : styles et scripts communs

## À compléter avant la mise en ligne

- **Nom de domaine** : les URL canoniques, le `sitemap.xml` et `robots.txt` utilisent l'adresse provisoire
  `https://maisonferrand34.netlify.app`. À remplacer par le vrai domaine.
- **Adresse** : aucune adresse dans l'Hérault n'est indiquée (les données structurées ne donnent que la zone desservie).
  Les mentions légales gardent l'adresse du siège de SOS RENOV. Si vous avez une adresse dans l'Hérault, l'ajouter.
- **Mentions légales** (`mentions-legales/index.html`) : restent `[À COMPLÉTER]` : TVA intracommunautaire, assureur, médiateur.
- **Suivi Google** : même Google Tag Manager que le site du Gard (`GTM-53CVPFZZ`, dans `assets/app.js`).
  Pour suivre l'Hérault à part, mettre un identifiant propre à ce site.
- **Formulaires** : Netlify Forms (`demande` et `devis-service`), e-mail obligatoire. Activer les notifications par e-mail
  dans Netlify une fois le site créé.
- **Téléphone** : 07 54 86 49 39.
