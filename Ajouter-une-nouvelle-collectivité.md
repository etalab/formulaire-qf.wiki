# Ajouter une nouvelle collectivité

## Recevoir une demande dapatass

TODO

## Créer la commune dans Hubee

Demander à l'équipe Hubee si la commune existe déjà dans leur système, et la créer si non.

Données nécessaires :
- Nom de la commune
- Siret de la commune
- Code COG de la commune (mettre 0000 en cas de communauté de communes)
- Contact
  - Nom
  - Prénom
  - Email

## Créer un abonnement dans Hubee

Ajouter un abonnement à FormulaireQF pour la commune concernée

## Créer la commune dans la base de données

```ruby
collectivity = {
  name: "Hauteluce (73)",
  siret: "21730132400018",
  code_cog: "73132",
  status: :active,
}

Collectivity.create(**collectivity)

```