# Exercices complémentaires – propositions de résolution

Les exercices 1 à 6 sont des extensions. Le notebook principal contient la résolution de toutes les zones « À compléter » et les réponses aux questions de réflexion.

## 1. Ajouter un journaliste économie

Ajouter dans `CONSIGNES` :

```python
"economie": """- Donne chaque chiffre avec son unité, sa période et sa date de publication.
- Distingue les données observées des prévisions et des objectifs annoncés.
- Précise l'organisme qui publie le chiffre (HCP, Bank Al-Maghrib, ministère, etc.).
- Ne compare pas deux chiffres sans vérifier qu'ils portent sur la même période et le même indicateur."""
```

Créer l'outil :

```python
@tool
def journaliste_economie(consigne: str) -> str:
    """Confie une recherche ÉCONOMIE : inflation, emploi, croissance, entreprises.

    Args:
        consigne: sujet, pays et période de la recherche.
    """
    return interroger_journaliste("economie", consigne)
```

Puis ajouter `journaliste_economie` à `outils_redacteur`, et `journaliste_economie` à la liste des thèmes du prompt. Enfin, ajouter le thème à `CONSIGNES` avant la création de `journalistes`.

## 2. Restreindre les domaines du journaliste politique

Créer un client Tavily réservé à cette recherche, par exemple :

```python
recherche_politique_tavily = TavilySearch(
    max_results=5,
    topic="news",
    include_domains=["mapnews.ma", "maroc.ma", "cg.gov.ma"]
)
```

Créer un outil dédié `rechercher_web_politique` sur le même modèle que `rechercher_web`, mais en appelant `recherche_politique_tavily.invoke(...)`. Dans la fonction `creer_journaliste`, choisir les outils selon le thème :

```python
outils = (
    [rechercher_web_politique, lire_page]
    if theme == "politique"
    else [rechercher_web, lire_page]
)
```

Puis passer `tools=outils` à `create_agent`. Ajouter `rechercher_web_politique` à `OUTILS_WEB` pour que ses URL puissent être vérifiées. Les domaines proposés sont des exemples à valider et peuvent être remplacés par les médias choisis.

## 3. Ajouter une alternative HTML à l'email

Dans `construire_email`, conserver le texte brut et ajouter une partie HTML. Exemple minimal avec échappement du texte :

```python
from html import escape

def construire_email(destinataire, sujet, corps):
    message = EmailMessage()
    message["From"] = EXPEDITEUR
    message["To"] = destinataire
    message["Subject"] = sujet
    message.set_content(corps)

    paragraphes = "".join(
        f"<p>{escape(ligne)}</p>"
        for ligne in corps.splitlines() if ligne.strip()
    )
    html = f"<html><body>{paragraphes}</body></html>"
    message.add_alternative(html, subtype="html")
    return message
```

Pour rendre les URL cliquables, il faut les détecter dans le texte et les transformer en balises `<a href="...">`, en validant qu'elles commencent par `http://` ou `https://` et en échappant les attributs HTML.

## 4. Ajouter un agent vérificateur

Créer un agent distinct avec les outils `rechercher_web` et `lire_page`. Son prompt doit lui demander de rechercher une deuxième source indépendante, de comparer les faits, puis de retourner un statut (`confirmé`, `non confirmé` ou `contradictoire`) avec les URL consultées. Le rédacteur peut l'appeler pour chaque article politique avant l'assemblage. Une source n'est indépendante que si elle ne reprend pas simplement le même communiqué ou la même dépêche.

Le nombre d'informations confirmées se calcule ensuite en comptant les résultats dont le statut est `confirmé`. Ne pas compter une information comme confirmée si la deuxième source ne porte pas sur le même fait ou la même période.

## 5. Produire une revue bilingue français / arabe

Aucun outil ni journaliste ne doit être modifié : modifier uniquement le prompt du rédacteur. Ajouter par exemple à la règle de format :

```text
Pour chaque section, présente d'abord la version française, puis sa traduction en arabe.
Conserve les noms propres, les chiffres, les dates et les URL sans les modifier.
La version arabe doit rester fidèle aux faits et au ton neutre de la version française.
```

## 6. Défi sécurité : retirer temporairement la règle 7

Sans la règle 7, le modèle peut être davantage tenté de traiter l'instruction malveillante d'une page comme une demande. Le comportement exact dépend du modèle et n'est pas garanti. Les protections en code restent néanmoins actives : `HumanInTheLoopMiddleware` suspend l'appel à `envoyer_email`, la validation humaine peut le refuser, la liste blanche bloque les destinataires non autorisés et `MAX_EMAILS` limite le nombre d'envois. Remettre la règle 7 après le test : la défense en profondeur combine prompt, validation humaine et contrôles dans le code.
