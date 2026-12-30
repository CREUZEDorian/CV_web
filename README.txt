PAGE WEB PERSONNELLE — Dorian CREUZE
==================================================

Contenu de ce dossier
---------------------
- index.html : la page web complète, autonome (styles et images intégrés).
- README.txt : ce fichier d'aide.
- wordpress-iframe.txt : code à coller dans WordPress (voir plus bas).

Ouvrir la page sans l'application
---------------------------------
Double-cliquez sur index.html : elle s'ouvre directement dans votre navigateur, même hors connexion
et sans lancer Atelier CV. Vous pouvez aussi l'envoyer par email ou la copier sur une clé USB.

Mettre en ligne gratuitement avec GitHub Pages
----------------------------------------------
1. Créez un dépôt public sur https://github.com (New repository), par exemple « page-perso ».
2. Sur la page du dépôt : « Add file > Upload files », puis déposez index.html (et ce README si vous voulez).
3. Cliquez sur « Commit changes ».
4. Dans « Settings > Pages » : Source = « Deploy from a branch », Branch = « main », dossier « / (root) », puis Save.
5. Après une minute ou deux, votre page est disponible à l'adresse :
   https://VOTRE-PSEUDO.github.io/NOM-DU-DEPOT/
   Ouvrez cette adresse directement : elle fonctionne sans l'application.

Autres hébergements gratuits
----------------------------
- Netlify Drop (https://app.netlify.com/drop) : glissez-déposez ce dossier, la page est en ligne.
- Cloudflare Pages, Vercel, ou l'espace web de votre hébergeur : déposez index.html à la racine.

WordPress
---------
WordPress n'accepte pas directement une page HTML complète dans un article. Méthode simple :
1. Déposez index.html sur votre hébergement (FTP ou gestionnaire de fichiers de l'hébergeur),
   par exemple dans /wp-content/uploads/cv/index.html.
2. Dans WordPress, créez une page et ajoutez un bloc « HTML personnalisé ».
3. Collez le code de wordpress-iframe.txt (adaptez l'URL si besoin), puis publiez.
   Si vous hébergez index.html ailleurs, remplacez l'URL de l'iframe par l'adresse complète.

Mettre à jour la page
---------------------
Modifiez votre CV dans Atelier CV, cliquez sur « Exporter la page web » puis « Régénérer »,
et re-téléversez index.html sur votre hébergement.
