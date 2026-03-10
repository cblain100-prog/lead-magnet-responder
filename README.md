# Lead Magnet Responder — Skill Claude Code

Un skill pour [Claude Code](https://docs.anthropic.com/en/docs/claude-code) qui automatise la distribution de lead magnets sur LinkedIn.

Tu publies un post, les gens commentent pour recevoir ta ressource, et Claude Code fait le reste : il repond aux commentaires, envoie les DMs, et gere les personnes pas encore connectees.

## Ce que fait le skill

1. **Accepte** les demandes de connexion LinkedIn en attente
2. **Repond** a chaque commentaire de ton post
3. **Envoie un DM** avec ta ressource aux personnes connectees
4. **Gere les non-connectes** : leur demande de se connecter, puis envoie le DM au tour suivant
5. **Boucle** toutes les 2 minutes pour traiter les nouveaux commentaires
6. **Deduplique** : ne repond jamais deux fois au meme commentaire, n'envoie jamais deux DMs a la meme personne

## Prerequis

- **Claude Code** installe ([VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) ou terminal)
- **Un compte Unipile** avec ton LinkedIn connecte (https://unipile.com) — 7 jours d'essai gratuit avec DMs illimites

## Installation

### 1. Telecharger le skill

```bash
# Clone le repo
git clone https://github.com/cblain100-prog/lead-magnet-responder.git

# Copie le skill dans ton dossier Claude Code
mkdir -p ~/.claude/skills/lead-magnet-responder
cp lead-magnet-responder/SKILL.md ~/.claude/skills/lead-magnet-responder/
```

### 2. Configurer le fichier .env

```bash
# Copie le template de configuration
cp lead-magnet-responder/.env.example ~/.env
```

> Si tu as deja un fichier `~/.env`, ajoute les variables a la suite au lieu de le remplacer.

Ouvre `~/.env` et remplis **toutes** les valeurs :

```env
# --- API Unipile ---
UNIPILE_API_KEY=ta_cle_api
UNIPILE_BASE_URL=https://apiXX.unipile.com:XXXXX
UNIPILE_ACCOUNT_ID=ton_account_id

# --- LinkedIn ---
LINKEDIN_PROFILE_ID=ton_profile_id

# --- Identite ---
YOUR_NAME=TonPrenom
COMMUNITY_LINK=https://ton-lien-communaute.com  # optionnel

# --- Messages (OBLIGATOIRE — ecris tes propres messages) ---
MSG_REPLY_CONNECTED=ton message quand la personne est connectee
MSG_REPLY_NOT_CONNECTED=ton message quand elle n'est pas connectee
MSG_DM=ton message DM avec la ressource
```

### 3. Ou trouver les infos Unipile

| Info | Ou la trouver |
|------|---------------|
| API Key | Dashboard Unipile > Settings |
| Base URL | Dashboard Unipile (format : `https://apiXX.unipile.com:XXXXX`) |
| Account ID | Dashboard > Accounts, ou `GET /api/v1/accounts` |
| LinkedIn Profile ID | `GET /api/v1/accounts` > champ `provider_id` |

## Configuration des messages

Tu **dois** ecrire tes propres messages. Il n'y a pas de message par defaut — c'est voulu pour que chaque message corresponde a ton ton et a ton audience.

### Variables disponibles

| Variable | Description |
|----------|-------------|
| `{prenom}` | Prenom du commenteur (depuis son profil LinkedIn) |
| `{ressource}` | Le lien de ta ressource (fourni au lancement) |
| `{name}` | Ton prenom (depuis `YOUR_NAME`) |
| `{community}` | Ton lien communaute (depuis `COMMUNITY_LINK`, si defini) |

Utilise `\n` pour les sauts de ligne dans les messages.

### Exemple de configuration

```env
MSG_REPLY_CONNECTED=Merci {prenom} ! Je t'envoie ca en DM
MSG_REPLY_NOT_CONNECTED=Merci ! Connecte-toi a mon profil et je t'envoie ca en DM
MSG_DM=Hello {prenom} !\n\nVoici la ressource :\n{ressource}\n\nA bientot !\n{name}
```

## Utilisation

Dans Claude Code, dis simplement :

```
Reponds aux commentaires du lead magnet
URL du post : https://linkedin.com/feed/update/urn:li:activity:XXXXXXXXXX
Ressource : https://ton-lien.com/guide
```

Claude Code va :
1. Charger ta config depuis `~/.env`
2. Verifier que tout est en ordre
3. Tester sur 1 commentaire
4. Lancer la boucle
5. Afficher un rapport apres chaque tour

Pour relancer : "refais un tour" ou "continue"
Pour arreter : "stop" ou "arrete"

## Rapport de progression

Apres chaque tour :

```
Tour 1 termine :
- Invitations acceptees : 12
- Commentaires traites : 47
- DMs envoyes : 38
- En attente de connexion : 9
- Erreurs : 0
```

## Securite

- Ne partage **jamais** ton fichier `~/.env` — il contient ta cle API
- Le skill attend 20 secondes entre chaque action pour respecter les limites LinkedIn
- La deduplication empeche les doubles envois

## Depannage

| Probleme | Solution |
|----------|----------|
| Claude Code ne trouve pas le skill | Verifie que `~/.claude/skills/lead-magnet-responder/SKILL.md` existe |
| "variable not found" | Verifie que toutes les variables obligatoires sont dans `~/.env` |
| Les DMs ne s'envoient pas | Verifie que ton LinkedIn est connecte dans Unipile (Dashboard > Accounts) |
| Erreur 429 (rate limit) | Attends 1h avant de relancer. LinkedIn a detecte trop d'activite |

## Licence

MIT — Utilise, modifie, partage librement.

---

Cree par [Colin Blain](https://www.linkedin.com/in/colin-blain-124a091a1/) — Communaute Claude FR : [Rejoindre](https://www.skool.com/colin-lab-1969/about)
