# AND-MailCenter

Centre de courrier pour Gmail et Google Agenda, en un seul fichier HTML (CSS et JavaScript natifs, aucune étape de construction).

- **Publicités** : mises à la corbeille Gmail, récupérables 30 jours et restaurables depuis la page.
- **Tri par urgence** : cadran des échéances, quatre niveaux, un résumé par thème.
- **Pièces jointes** : texte des PDF, invitations `.ics`, fichiers Word et images.
- **Agenda** : dates ajoutées à Google Agenda sans doublon, avec les chevauchements signalés.
- **Tâches, brouillons, rapport hebdomadaire** et historique de chaque opération.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | La page : interface, règles de tri, connecteurs |
| `embleme.webp` | L'icône, sur fond transparent |

## Fonctionnement

La page passe par `window.claude.use()`, fourni quand elle est ouverte comme artefact dans Claude :

| Capacité | Usage |
| --- | --- |
| `mcp` | Gmail : `search_threads`, `get_thread`, `download_gmail_attachment`, `create_draft`, `trash_thread`, `untrash_thread`, `label_thread`. Google Calendar : `list_events`, `create_event` |
| `db` | Données de la page : `etat`, `suivi`, `corbeille`, `rapports`, `journal`, `reglages` |
| `sample` | Analyse des messages par Claude (`images: true` pour les pièces numérisées) |

Ouverte ailleurs, sur GitHub Pages par exemple, elle affiche seulement « Ouvre cette page dans Claude ».

Le dépôt ne contient aucune donnée personnelle : messages, dates et réglages restent dans la base privée de l'artefact.

Bibliothèques chargées à la demande : police Encode Sans (Google Fonts), pdf.js 4.10.38 (cdnjs) à la lecture d'un PDF.
