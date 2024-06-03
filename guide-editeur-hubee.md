# Récupérer les nouveaux télédossiers sur HubEE

## Prérequis

- Vos identifiants API HubEE à récupérer via le portail

Il est conseillé d'avoir le [swagger](https://github.com/dinum-HubEE/Documentations/tree/main/Documentations%20Techniques/Swagger) à portée de main pour mieux comprendre les étapes de ce guide.

```shell
export HUBEE_CLIENT_ID=votre_token_à_récupérer_via_le_portail
export HUBEE_CLIENT_SECRET=votre_token_à_récupérer_via_le_portail
```

## Cinématique

### Récupération d'un jeton d'authentification

En premier il faut récupérer un jeton d'authentification.

```shell
export HUBEE_RESPONSE=$(curl -X POST https://auth.bas.hubee.numerique.gouv.fr/oauth2/token \
-H 'Content-Type: application/x-www-form-urlencoded' \
--user $HUBEE_CLIENT_ID:$HUBEE_CLIENT_SECRET \
-d 'scope=SI' \
-d 'grant_type=client_credentials')

echo $HUBEE_RESPONSE
```

Cette réponse JSON contient le jeton d'authentification à utiliser pour les requêtes suivantes.

```shell
export HUBEE_ACCESS_TOKEN=$(echo $HUBEE_RESPONSE | jq -r '.access_token')
```

### Récupérer les notifications des nouveaux télédossiers

```shell
export HUBEE_RESPONSE=$(curl -X GET https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/notifications \
-d 'maxResults=1000' \
-d 'processCode=FormulaireQF' \
-H "Authorization: Bearer $HUBEE_ACCESS_TOKEN")

echo $HUBEE_RESPONSE
```

Vous devrez récupérer plusieurs fois par jour les notifications pour traiter les nouveaux télédossiers.
Vous devez récupérer les notifications jusqu'à ce que le tableau soit vide.
Cette requête renvoie un tableau de `notification` qui pointent vers des `case`, celles qui nous intéressent ici sont celles dont `eventId` est `null` (c'est à dire qu'il s'agit des télédossiers nouvellement créés).

Pour chacune de ces `notification` vous devrez :

1. récupérer le `case`
2. télécharger les pièces jointes (`attachments`)
3. mettre à jour le `case` pour indiquer son changement de statut
4. créer un évènement sur le `case` pour notifier que le télédossier a bien été récupéré par votre SI
5. supprimer la `notification`.

Ici nous allons nous concentrer sur le traitement du premier `case` du tableau dont `eventId` est `null`.

```shell
export HUBEE_CASE_ID=$(echo $HUBEE_RESPONSE | jq -r '[.[] | select(.eventId == null) | .caseId][0]')
export HUBEE_NOTIFICATION_ID=$(echo $HUBEE_RESPONSE | jq -r '[.[] | select(.eventId == null) | .id][0]')
```

#### 1. Récupérer le `case`

```shell
export HUBEE_RESPONSE=$(curl -X GET https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/cases/$HUBEE_CASE_ID \
-H "Authorization: Bearer $HUBEE_ACCESS_TOKEN")

echo $HUBEE_RESPONSE
```

Le `case` contient un tableau d'`attachments` qui pointent vers les pièces jointes du télédossier.

#### 2. Télécharger les pièces jointes

```shell
export HUBEE_ATTACHMENTS=$(echo $HUBEE_RESPONSE | jq -r '[.attachments[] | {id: .id, file_name: .fileName}]')

jq -c '.[]' <<< $HUBEE_ATTACHMENTS | while read HUBEE_ATTACHMENT; do
    export HUBEE_ATTACHMENT_ID=$(echo $HUBEE_ATTACHMENT | jq -r '.id')
    export HUBEE_ATTACHMENT_FILE_NAME=$(echo $HUBEE_ATTACHMENT | jq -r '.file_name')

    curl -o $HUBEE_ATTACHMENT_FILE_NAME -X GET https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/cases/$HUBEE_CASE_ID/attachments/$HUBEE_ATTACHMENT_ID \
    -H "Authorization: Bearer $HUBEE_ACCESS_TOKEN"
done
```

#### 3. Mettre à jour le `case`

```shell
export HUBEE_BODY='{
 "status": "IN_PROGRESS"
}'

export HUBEE_RESPONSE=$(curl -X PATCH https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/cases/$HUBEE_CASE_ID \
-H "Authorization: Bearer $HUBEE_ACCESS_TOKEN" \
-H 'Content-Type: application/json' \
-d "$HUBEE_BODY")

echo $HUBEE_RESPONSE
```

#### 4. Créer un évènement sur le `case`

```shell
export HUBEE_BODY='{
 "actionType": "STATUS_UPDATE",
  "notification": true,
  "caseNewStatus": "IN_PROGRESS"
}'

export HUBEE_RESPONSE=$(curl -X POST https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/cases/$HUBEE_CASE_ID/events \
-H "Authorization: Bearer $HUBEE_ACCESS_TOKEN" \
-H 'Content-Type: application/json' \
-d "$HUBEE_BODY")

echo $HUBEE_RESPONSE
```

#### 5. Supprimer la `notification`

```shell
export HUBEE_RESPONSE=$(curl -X DELETE https://api.bas.hubee.numerique.gouv.fr/teledossiers/v1/notifications/$HUBEE_NOTIFICATION_ID \
-H "Authorization: Bearer $HUBEE_ACCESS_TOKEN")

echo $HUBEE_RESPONSE
```
