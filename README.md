# Portfolio — fatihturhan.dev

CV en ligne de Fatih Turhan : une seule page statique (`index.html`, CSS écrit à la main, police
Archivo depuis Google Fonts), sans étape de build. Deux scripts en bas de page : le formulaire de
contact, et quatre animations :

- **Hero 3D** : champ de cubes qui suit la souris (Three.js r128 depuis cdnjs, chargé seulement
  au-delà de 820 px de large) ;
- **Cartes projet** qui s'inclinent au survol, avec un décalage orange (souris uniquement) ;
- **Sphère de compétences** qu'on fait tourner à la souris ou au doigt ;
- **Grille de points** qui s'écarte autour du curseur dans la section Contact.

Les animations s'arrêtent hors de l'écran et restent figées si le système demande de réduire
les animations (`prefers-reduced-motion`). Sans JavaScript, la page reste complète.

Logos :

- `logos/` : logos des projets (SVG) et des entreprises et écoles (PNG recadrés sur fond blanc,
  en gris jusqu'au survol de la ligne). Le logo de l'IUT reste à la racine (`iut_logo.png`). Les
  entreprises sans logo ont un monogramme (`<span class="logo mono">`) ; pour le remplacer,
  déposer le fichier dans `logos/` et mettre une balise `<img>` à la place des initiales.
- `assets/tech/` : icônes de technos tirées de [Simple Icons](https://simpleicons.org) (CC0), en
  noir par défaut et dans la couleur de la marque au survol. La table libellé → icône est en haut
  du script (`TECH`) : un libellé absent de la table s'affiche sans icône.

Sections : projets en cours, expérience, compétences, formation, langues, contact.

## Formulaire de contact

La page n'affiche ni e-mail ni téléphone. Les boutons « Me contacter » ouvrent un formulaire qui
envoie le message à **Brainfolio** (`https://brainfolio.fatihturhan.dev/contact`, l'attribut
`action` du formulaire) : il arrive dans la boîte de tri de Brainfolio, et par e-mail si Brainfolio
a un SMTP configuré. Brainfolio n'accepte ces messages que depuis l'adresse enregistrée sur sa page
**Portfolio** (`https://fatihturhan.dev`) : en local, le formulaire est refusé, sauf à pointer
l'`action` vers un Brainfolio local dont le portfolio est `http://localhost:8765`.

## Voir le site en local

```bash
python3 -m http.server 8765
```

Puis ouvrir http://localhost:8765.

## Déploiement

**fatihturhan.dev** pointe vers le serveur (`77.216.137.180`), où une application statique
Coolify publie la branche `main` de `fturhan/portfolio` à chaque push : **tous les fichiers du
dépôt** sont servis. Rien de privé ne doit donc y entrer (le CV en PDF, qui contenait l'e-mail et
le téléphone, en a été retiré).

GitHub Pages publie aussi `main`, par le workflow `.github/workflows/pages.yml` (`index.html` et
le logo seulement), sur https://fturhan.github.io/portfolio/.

(`.gitlab-ci.yml` sert à l'ancien déploiement GitLab Pages, sur le remote `gitlab`.)

### Brancher le domaine fatihturhan.dev (une fois)

1. **OVH** (Web Cloud → Noms de domaine → fatihturhan.dev) :
   - Onglet **Redirection** : supprimer la redirection de `fatihturhan.dev` vers
     `www.fatihturhan.dev`. Elle crée l'enregistrement `A 213.186.33.5` et le TXT
     `"1|www.fatihturhan.dev"`, qui doivent disparaître.
   - Onglet **Zone DNS** :

     | Sous-domaine | Type | Cible |
     |---|---|---|
     | *(vide)* | A | `185.199.108.153` |
     | *(vide)* | A | `185.199.109.153` |
     | *(vide)* | A | `185.199.110.153` |
     | *(vide)* | A | `185.199.111.153` |
     | *(vide)* | AAAA | `2606:50c0:8000::153` |
     | *(vide)* | AAAA | `2606:50c0:8001::153` |
     | *(vide)* | AAAA | `2606:50c0:8002::153` |
     | *(vide)* | AAAA | `2606:50c0:8003::153` |
     | `www` | CNAME | `fturhan.github.io.` |

     Supprimer l'ancien `A` de `www` (`57.128.25.21`). Ne pas toucher aux enregistrements MX
     et SPF (messagerie OVH) ni à `ecoroulez`.
2. **GitHub**, une fois le DNS propagé : **Settings → Pages → Custom domain** :
   `fatihturhan.dev`, puis cocher **Enforce HTTPS** quand le certificat est prêt. Ou en
   ligne de commande :

   ```bash
   gh api -X PUT repos/fturhan/portfolio/pages -f cname=fatihturhan.dev
   ```

3. Recommandé : **Settings (du compte) → Pages → Add a domain** pour vérifier
   `fatihturhan.dev` (un TXT `_github-pages-challenge-fturhan` à ajouter chez OVH), ce qui
   empêche un autre compte GitHub de s'en servir.

Le domaine `.dev` impose le HTTPS dans tous les navigateurs : le site n'est joignable qu'une
fois le certificat émis par GitHub.

### Vérifier

```bash
dig +short fatihturhan.dev
curl -I https://fatihturhan.dev
```
