# Site nivan.app

Site statique (HTML + CSS, sans build ni traceur) :

- `/` : page d'accueil
- `/confidentialite/` : politique de confidentialité (URL déclarée dans l'appli et la Play Console)
- `/mentions-legales/` : mentions légales (obligatoires pour un site professionnel)

## Avant la mise en ligne

Remplacer les champs surlignés `[...]` (nom, adresse, SIRET, TVA, durée de conservation)
dans `confidentialite/index.html` et `mentions-legales/index.html`.

La politique de confidentialité est une copie du document de référence : la mettre à jour ici
à chaque modification de celui-ci.

## Hébergement : GitHub Pages

Le workflow `.github/workflows/pages.yml` publie le dépôt à chaque push sur `main`
(ou à la main depuis l'onglet Actions). Ce dépôt doit rester **public** : GitHub Pages est gratuit uniquement pour les dépôts publics. Le fichier `CNAME` fixe le domaine `nivan.app`.

Réglages GitHub (une seule fois) : Settings > Pages > Source = « GitHub Actions »,
Custom domain = `nivan.app`, puis cocher « Enforce HTTPS » dès que le certificat est prêt.

DNS chez OVH (zone de nivan.app) :

| Type | Sous-domaine | Cible |
|------|--------------|-------|
| A | (vide) | 185.199.108.153 |
| A | (vide) | 185.199.109.153 |
| A | (vide) | 185.199.110.153 |
| A | (vide) | 185.199.111.153 |
| AAAA | (vide) | 2606:50c0:8000::153 |
| AAAA | (vide) | 2606:50c0:8001::153 |
| AAAA | (vide) | 2606:50c0:8002::153 |
| AAAA | (vide) | 2606:50c0:8003::153 |
| CNAME | www | skeeter-aavanas.github.io. |

Ne pas toucher aux enregistrements MX, SPF (TXT) ni autoconfig/autodiscover de la messagerie.

## Tester en local

    cd site && python3 -m http.server 8000
