# Relais EulerStream pour Story Douane

Ce petit service (Cloudflare Worker, offre gratuite) remplace TikFinity : il se connecte à EulerStream
à ta place, garde ta clé API secrète et envoie au jeu les commentaires et les cadeaux de ton live.
Rien ne tourne sur ton ordinateur : ça marche depuis ton iPhone, PC éteint.

## Ce qu'il te faut
- Un compte gratuit Cloudflare : https://dash.cloudflare.com
- Ton compte GitHub (celui du jeu)
- Ta clé API EulerStream (à ne jamais coller dans une discussion, ni dans un fichier du dépôt)
- Ton pseudo TikTok (sans le @)

## Étape 1 — Envoyer le code sur GitHub
1. Sur github.com, crée un dépôt **privé** nommé `story-douane-relay`.
2. **Add file → Upload files** : envoie `worker.js` et `wrangler.toml` (seuls ces deux fichiers sont nécessaires).
3. **Commit changes**.

Aucun secret n'est dans ces fichiers.

## Étape 2 — Relier le dépôt à Cloudflare
1. Cloudflare → **Workers & Pages** → **Create** → importer un dépôt **GitHub**, et autorise Cloudflare.
2. Choisis `story-douane-relay`.
3. Le nom du Worker doit rester **`story-douane-relay`** (il doit être identique au `name` de `wrangler.toml`, sinon le déploiement échoue).
4. Garde la commande de déploiement par défaut (`npx wrangler deploy`), puis **Deploy**.

## Étape 3 — Entrer tes secrets
Dans ton Worker : **Settings → Variables and Secrets → Add**. Choisis le type **Secret** (pas « Text », et pas les « Build variables ») et crée ces 3 entrées :

| Nom | Valeur |
|---|---|
| `EULER_API_KEY` | ta clé API EulerStream |
| `TIKTOK_USER` | ton pseudo TikTok, sans @ |
| `ACCESS_TOKEN` | un mot de passe de ton choix, lettres et chiffres uniquement, 24 caractères ou plus |

Puis enregistre et déploie.

## Étape 4 — Vérifier
Ouvre dans Safari (remplace par ton adresse `workers.dev` et ton `ACCESS_TOKEN`) :
- `https://story-douane-relay.TON-SOUS-DOMAINE.workers.dev/` : doit afficher « en ligne ».
- `https://story-douane-relay.TON-SOUS-DOMAINE.workers.dev/TON_ACCESS_TOKEN/status` : affiche un diagnostic. Dans `secrets`, les trois valeurs doivent être `true`. Ta clé n'y apparaît jamais.

## Étape 5 — Ouvrir le jeu avec le relais
`https://TON-PSEUDO.github.io/story-douane/?ws=wss://story-douane-relay.TON-SOUS-DOMAINE.workers.dev/TON_ACCESS_TOKEN`

Sur iPhone : **Partager → Sur l'écran d'accueil** pour garder ce lien (il contient ton mot de passe : ne le publie pas).
Lance ensuite ton live TikTok.

## Comprendre le diagnostic (`/status`)
| `state` | Signification |
|---|---|
| `connected` | Connecté à EulerStream, les messages arrivent |
| `offline` | Ton compte n'est pas en live (le relais réessaie toutes les 20 s) |
| `error` | Clé, pseudo ou autorisation refusés : vérifie `lastClose` et les secrets |
| `waiting` | Trop de connexions ou réseau : nouvel essai automatique |

Si `connected` mais qu'aucun commentaire n'apparaît, regarde `eventTypesSeen` : il liste les types de messages reçus d'Euler.

## Limites gratuites
- Cloudflare Workers gratuit : 100 000 requêtes par jour et 10 ms de CPU par requête. Le relais utilise un Durable Object (offre gratuite : 100 000 requêtes et 13 000 Go-s de durée par jour), qui ne tourne que tant qu'un écran est connecté.
- La limite de connexions de ton plan EulerStream s'applique : plusieurs écrans connectés partagent une seule connexion Euler.

## Sécurité
- La clé EulerStream n'est que dans les secrets Cloudflare. Ni le jeu, ni GitHub, ni l'URL ne la contiennent.
- L'`ACCESS_TOKEN` protège ton relais. Pour le changer, modifie le secret puis mets à jour ton lien.
- Option : `ALLOWED_ORIGINS` (secret ou variable), par exemple `https://TON-PSEUDO.github.io`, n'autorise que ton site.
- Option : à la place de `EULER_API_KEY`, un secret `EULER_JWT` (jeton Euler limité à ton pseudo) réduit les dégâts en cas de fuite.

## Alternative avec un ordinateur (une seule fois)
`npx wrangler deploy`, puis `npx wrangler secret put EULER_API_KEY` (idem pour `TIKTOK_USER` et `ACCESS_TOKEN`).
