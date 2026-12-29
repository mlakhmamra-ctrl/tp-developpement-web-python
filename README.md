# TP Développement Web Python (Django)

Manal Lakhmamra, cycle ingénieur IABD, EIGSI Casablanca.

| Atelier | Sujet |
|---|---|
| Atelier 1 | Projet Django, application `products`, URLs et vues |
| Atelier 2 | Modèles, ORM, administration, catégories et pages produit |

Les deux ateliers forment une même application, dans [atelier-django](atelier-django/). Les comptes rendus sont dans [rapports](rapports/).

## Exécution

```bash
cd atelier-django
pip install -r requirements.txt
cd ecommerce
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

La base de données n'est pas incluse. Remplacez `SECRET_KEY` dans `settings.py`.
