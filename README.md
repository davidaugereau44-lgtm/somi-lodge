# Sòmi Lodge

Site vitrine statique en français pour une cabane de 55 m² à Puycelsi, avec pages éditables HTML/CSS et JavaScript sans dépendance de compilation.

## Pages
- `index.html` — accueil et accès rapide à la réservation
- `presentation.html` — la cabane, son cadre et ses équipements
- `tarifs.html` — tarifs indicatifs haute et basse saison
- `faq.html` — réponses pratiques
- `contact.html` — coordonnées à compléter
- `mentions-legales.html`, `cgv.html`, `politique-annulation.html` — modèles à compléter et faire valider avant publication

## Prévisualiser
Ouvrir `index.html` dans un navigateur ou lancer un serveur statique local, par exemple :

```sh
python3 -m http.server 8000
```
Puis ouvrir `http://localhost:8000`.

## Intégration du moteur de réservation Smoobu
1. Configurer le moteur, les tarifs, les disponibilités et les modalités de paiement dans Smoobu.
2. Dans Smoobu, ouvrir **Configuration > Moteur de réservation > Intégrer dans un site** (libellé susceptible d’évoluer), sélectionner l’hébergement souhaité et copier exactement le code HTML/iFrame personnel fourni.
3. Remplacer le bloc `<!-- À remplacer par le code iframe personnel fourni par Smoobu -->` dans `contact.html` ou ajouter le code à l’emplacement choisi. Ne pas fabriquer ni modifier manuellement le code Smoobu.
4. En variante, renseigner le lien de la page de réservation Smoobu sur le bouton « Réserver » de `index.html` et `tarifs.html`.
5. Vérifier en préproduction que le formulaire charge le bon logement, les tarifs, disponibilités et totaux, puis publier en HTTPS.

Les codes Smoobu sont propres au compte : ne pas les committer dans un dépôt public ni les inclure dans `.env.example`. Aucune clé, URL privée, ou référence de compte n’est présente dans ce dépôt initial.

## Personnalisation avant mise en ligne
- Compléter `contact.html` (téléphone, courriel) et les liens de réservation.
- Confirmer les prestations, capacité d’accueil, saisonnalités, conditions et taxes.
- Compléter les mentions légales, CGV et politique d’annulation avec les informations exactes de l’exploitant et faire vérifier le contenu juridique.
- Remplacer les visuels d’illustration si des photos autorisées du lodge sont disponibles.

Guide Smoobu : [Intégrer le moteur de réservation à un site externe](https://support.smoobu.com/hc/fr/articles/360010836700-Comment-int%C3%A9grer-le-moteur-de-r%C3%A9servation-Smoobu-sur-mon-site-externe).
