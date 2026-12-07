# Dojo Entreprises Agiles

Code source du site [dojoentreprisesagiles.fr](https://dojoentreprisesagiles.fr/), développé avec **Django**.

À l'image des BarCamp et des Agile Tour, le Dojo Entreprises Agiles organise en **Lozère** des rencontres gratuites entre entrepreneurs. Chaque rencontre porte sur une thématique ou un atelier, dans un lieu ouvert au public, et repose sur le bon sens et le partage d'expériences, comme dans un dojo sportif.

## Fonctionnalités

- **Accueil** : prochaine et dernière rencontre (compte rendu, ROTI, vidéo, photos)
- **Membres** : annuaire des entrepreneurs (photo, entreprise, activité, site web)
- **Solutions d'entrepreneur** : retours d'expérience issus des rencontres
- **Problématiques d'entrepreneur** : sujets proposés et soumis au vote
- **Comptes utilisateurs** : inscription, connexion, inscription aux rencontres
- **Contact** et **mentions légales**

## Prérequis

- Python 3.10 ou supérieur (adapter selon la version utilisée en production)
- `pip` et `venv`
- Git
- Optionnel en production : PostgreSQL ou MySQL, un serveur web (Nginx ou Apache) et Gunicorn ou uWSGI

## Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/<votre-compte>/<nom-du-depot>.git
cd <nom-du-depot>

# 2. Créer et activer un environnement virtuel
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Configurer les variables d'environnement
cp .env.example .env            # puis éditer .env (voir section suivante)

# 5. Créer la base de données
python manage.py migrate

# 6. Créer un compte administrateur
python manage.py createsuperuser

# 7. Lancer le serveur de développement
python manage.py runserver
```

Le site est ensuite disponible sur <http://127.0.0.1:8000/> et l'administration sur <http://127.0.0.1:8000/admin/>.

## Variables d'environnement

Les informations sensibles ne doivent **jamais** être écrites en dur dans `settings.py` ni versionnées. Créez un fichier `.env` à la racine (il est ignoré par Git) :

| Variable | Description | Exemple |
|---|---|---|
| `DJANGO_SECRET_KEY` | Clé secrète Django | `une-longue-chaine-aleatoire` |
| `DJANGO_DEBUG` | Mode debug (`True` en local, `False` en production) | `True` |
| `DJANGO_ALLOWED_HOSTS` | Hôtes autorisés, séparés par des virgules | `localhost,dojoentreprisesagiles.fr` |
| `DATABASE_URL` | Connexion à la base de données | `sqlite:///db.sqlite3` |
| `EMAIL_HOST` | Serveur SMTP | `smtp.example.com` |
| `EMAIL_HOST_USER` | Identifiant SMTP | `contact@example.com` |
| `EMAIL_HOST_PASSWORD` | Mot de passe SMTP | `********` |

Exemple de `.env.example` à committer (sans valeurs réelles) :

```env
DJANGO_SECRET_KEY=change-me
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
EMAIL_HOST=
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
```

Pour générer une clé secrète :

```bash
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"
```

> Adaptez ce tableau aux variables réellement lues par votre `settings.py`.

## Structure du projet

```
.
├── manage.py
├── requirements.txt
├── .env.example
├── <projet>/          # configuration Django (settings, urls, wsgi)
├── <apps>/            # applications (membres, rencontres, comptes, ...)
├── templates/         # gabarits HTML
├── static/            # CSS, JS, images
└── media/             # fichiers envoyés par les utilisateurs (non versionné)
```

## Tests

```bash
python manage.py test
```

## Déploiement

1. Définir `DJANGO_DEBUG=False` et renseigner `DJANGO_ALLOWED_HOSTS`.
2. Installer les dépendances et appliquer les migrations :
   ```bash
   pip install -r requirements.txt
   python manage.py migrate
   ```
3. Collecter les fichiers statiques :
   ```bash
   python manage.py collectstatic --noinput
   ```
4. Lancer l'application avec un serveur WSGI, par exemple Gunicorn :
   ```bash
   gunicorn <projet>.wsgi:application --bind 127.0.0.1:8000
   ```
5. Placer Nginx (ou Apache) devant Gunicorn pour servir `/static/` et `/media/` et activer HTTPS (Let's Encrypt).
6. Sauvegarder régulièrement la base de données et le dossier `media/`.

## Contribuer

Les contributions sont les bienvenues :

1. Forkez le dépôt
2. Créez une branche : `git checkout -b ma-fonctionnalite`
3. Committez vos changements : `git commit -m "Ajout de ma fonctionnalité"`
4. Poussez la branche : `git push origin ma-fonctionnalite`
5. Ouvrez une Pull Request

## Licence

Ce projet est distribué sous licence **MIT** (à adapter). Voir le fichier [LICENSE](LICENSE).

## Contact

- Site : <https://dojoentreprisesagiles.fr/>
- Facebook : <https://www.facebook.com/DojoEntreprisesAgiles/>
- Twitter : <https://twitter.com/DojoEtsAgiles>
- YouTube : <https://www.youtube.com/c/Dojo+Entreprises+Agiles>
