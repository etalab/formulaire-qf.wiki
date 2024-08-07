# Ajouter une nouvelle collectivité

## Recevoir une demande dapatass

Quand une collectivité nous envoie une demande datapass pour accéder au QF :
- Si elle nous précise vouloir utiliser Formulaire QF ou https//quotient-familial.numerique.gouv.fr
- Si elle nous précise vouloir recevoir le QF sur Hubee.
- Si elle nous précise travailler avec un éditeur qu'on sait utiliser Formulaire QF
  - 3DOuest :heavy_check_mark: (intégration terminée)
  - Agedi :x: (pas terminé)

## Créer la commune dans Hubee

Demander à l'équipe Hubee si la collectivité existe déjà dans leur système, et la créer si non.

Données nécessaires :
- Nom de la collectivité
- Siret de la collectivité
- Code COG de la collectivité (mettre `0000` en cas de communauté de communes)
- Contact
  - Email
  - Nom
  - Prénom

## Créer un abonnement dans Hubee

Ajouter un abonnement à **FormulaireQF** pour la collectivité concernée.

Si la collectivité travaille avec un éditeur, ou a ses propres devs, créer l'abonnement en *mode API*.

## Créer la commune dans la base de données

Sur le serveur de production, run :

```ruby
collectivity = {
  name: "Hauteluce (73)",
  siret: "21730132400018",
  code_cog: "73132",
  status: :active,
}

Collectivity.create(**collectivity)
```