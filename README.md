# 🎲 Nombre aléatoire (ou presque)

Générateur de nombre aléatoire pour mobile. Une seule page, sans dépendance, sans build.

Le tirage est **aléatoire**... ou presque. Disons qu'il est honnête tant qu'on ne lui demande pas gentiment de ne pas l'être (voir [le coup de pouce](#le-coup-de-pouce)).

**Démo :** `https://Rayan-Jennane.github.io/chiffre_aleatoire`

## Fonctionnalités

- Tirage d'un entier entre un minimum et un maximum (1 à 10 par défaut)
- Animation de tirage qui ralentit pour faire monter le suspense
- Un coup de pouce discret quand le hasard ne veut pas coopérer
- Interface sombre, adaptée aux écrans de téléphone
- Installable sur l'écran d'accueil (iOS et Android)
- Un seul fichier : HTML, CSS et JavaScript

## Utilisation

1. Ouvre la page.
2. Règle le minimum et le maximum si besoin.
3. Appuie sur **Tirer un nombre**.
4. Accepte le verdict du hasard (ou presque).

## Le coup de pouce

Parce que le hasard n'est pas toujours de bonne humeur, il est possible de lui souffler le résultat du prochain tirage :

1. Appuie **N fois** sur le titre « Nombre aléatoire » avant de lancer le tirage (N entre 1 et 10).
2. Appuie sur **Tirer un nombre**.
3. Le hasard tombe pile sur N. Quelle coïncidence.

Les règles du jeu :

- Le coup de pouce ne fonctionne que si N est compris entre le minimum et le maximum choisis. Sinon, le hasard reprend ses droits.
- Il ne vaut que pour **un seul tirage**. Le suivant est de nouveau honnête.
- Au-delà de 10 appuis, le compteur repart à zéro.
- Aucun indicateur à l'écran : c'est la discrétion qui fait le charme.

Techniquement, c'est un compteur de clics sur le titre qui remplace `Math.random()` pour un tirage. Pratique pour tester l'interface avec un résultat connu, ou pour une démonstration très convaincante.

## Lancer en local

```bash
git clone https://github.com/TON-PSEUDO/nombre.git
cd nombre
# ouvre index.html dans ton navigateur
```

Ou avec un petit serveur local :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Déploiement (GitHub Pages)

1. Push le repo sur GitHub.
2. **Settings → Pages**.
3. Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
4. Le site est en ligne après 1 à 2 minutes.

## Structure

```
.
├── index.html   # toute l'application (HTML, CSS, JS)
├── README.md
└── LICENSE
```

## Détails techniques

- Tirage avec `Math.random()` dans l'intervalle choisi (bornes incluses), sauf quand le hasard reçoit un coup de pouce
- Aucune donnée collectée, aucun cookie, aucune requête réseau
- Compatible avec les navigateurs récents (Safari, Chrome, Firefox)

## Idées pour la suite

- [ ] Historique des derniers tirages
- [ ] Thème clair
- [ ] Vibration au résultat
- [ ] Mode PWA hors ligne
- [ ] Un hasard encore plus honnête (peut-être)

## Licence

[MIT](LICENSE)
