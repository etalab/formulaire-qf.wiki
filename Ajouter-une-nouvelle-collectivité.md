# Ajouter une nouvelle collectivité

## Recevoir une demande dapatass

TODO

## Créer la commune dans Hubee

TODO

## Créer un abonnement dans Hubee

Abonnement à FormulaireQF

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