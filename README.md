<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banniere-sombre.svg"><img src="assets/banniere-clair.svg" alt="Timothé Cagin, ingénieur Icam 2026, IA appliquée. Je fais travailler plusieurs IA ensemble, et je vérifie ce qu'elles font." width="100%"></picture>

Elles lisent, trient, codent et se relisent. Je fixe les règles, je mesure, et je garde les décisions qui comptent. Je cherche un CDI à Paris, et j'installe aussi l'IA dans des PME avec [ICARUS](https://icarus-ia.fr).

<a href="https://icarus-ia.fr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/site-sombre.svg"><img src="assets/site-clair.svg" alt="ICARUS, icarus-ia.fr" height="44"></picture></a>&nbsp;<a href="https://www.linkedin.com/in/timoth%C3%A9-cagin-61a711225/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-sombre.svg"><img src="assets/linkedin-clair.svg" alt="LinkedIn de Timothé Cagin" height="44"></picture></a>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/chiffres-sombre.svg"><img src="assets/chiffres-clair.svg" alt="1 497 liens triés en onze semaines par mon barème. 121 tickets sur 131 menés au bout par des IA qui se relisent. 584 examens de code avant d'installer un outil. 187 tests pour la chaîne livrée à un client." width="100%"></picture>

<sub>Relevé du 1er janvier 2027. Les trois premiers chiffres viennent de mon propre atelier, le quatrième d'une mission client.</sub>

## Comment je choisis un outil d'IA

Il en sort chaque jour. Chaque lien repéré passe par les mêmes six questions. Un modèle local y répond, des règles fixes rendent le verdict.

1. **Est-ce un vrai besoin ?** Sinon, je l'écarte.
2. **Y a-t-il un outil à installer ?** Sinon, je garde la méthode.
3. **Tourne-t-il sur mes machines ?**
4. **Ai-je déjà un outil qui le fait ?** Le nouveau doit alors le battre sur une mesure.
5. **Le projet est-il fiable ?** Licence, mises à jour, alertes.
6. **Y a-t-il un danger ?** Si le besoin est réel, je refais l'outil moi-même.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/liens-sombre.svg"><img src="assets/liens-clair.svg" alt="Verdicts sur 1 497 liens : 563 écartés, 248 déjà couverts, 217 à trancher, 191 à essayer, 132 à relire, 84 à refaire, 62 plus tard." width="100%"></picture>

Un outil retenu passe ensuite un examen de son code, puis un essai face à celui en place. Je vérifie qu'il sert vraiment après 7, 15 et 30 jours.

## Ce que je fais tourner

| Activité | Concrètement |
|---|---|
| **Des IA qui se relisent** | Une IA écrit la preuve de réussite, puis corrige. Une autre cherche le cas oublié. Un correctif sur deux seulement est bon du premier coup. |
| **Automatisation pour un client** | Pour un fabricant québécois : lecture d'appels d'offres de 360 pages, une saisie pour quatre applications, 1,1 % d'écart avec le chiffrage humain du dossier de référence. |
| **Sécurité des agents** | Une garde contre les suppressions, un examen des logiciels tiers. Un texte venu d'internet est une donnée, jamais un ordre. |
| **IA locale** | Tri, extraction, transcription et images sur un serveur de 128 Go, sans envoyer les données. |
| **Veille** | Pages, vidéos et dépôts lus, résumés et comparés à ce que j'ai déjà. |

## Le code à ouvrir

| Dépôt | Ce qu'il fait |
|---|---|
| [agent-delete-guard](https://github.com/TimoLeDozo/agent-delete-guard) | Refuse une suppression avant que l'agent la lance |
| [agent-supply-gate](https://github.com/TimoLeDozo/agent-supply-gate) | Lit une extension d'agent avant son installation |
| [local-llm-bench](https://github.com/TimoLeDozo/local-llm-bench) | Trouve le modèle local qui réussit chaque tâche |
| [MoltBot Hub](https://github.com/TimoLeDozo/MoltBot-Hub) | La méthode : qui écrit, qui vérifie, qui décide |
| [Infrastructure](https://github.com/TimoLeDozo/Infrastructure) | La méthode : <!-- mesure:outils -->1127<!-- /mesure --> outils indexés, <!-- mesure:sondes -->222<!-- /mesure --> sondes qui savent échouer |

**Technique** : Python, PowerShell, JavaScript, Ollama, MCP, RAG, n8n, Power Automate, SharePoint, Docker, Linux, Git.

## Mesuré récemment

- **1er janvier, relecture de code.** Onze réglages de modèles sur neuf défauts connus. GPT-6.3 Astra en trouve huit, Claude Opus trois ou quatre. Un correctif écrit par une IA est donc relu par une autre marque.
- **31 décembre, sous-titres.** TinyASR fait deux fois moins d'erreurs que Whisper small en français quand le texte n'est pas connu d'avance. Pour la dictée, il perd face à mon outil actuel, que je garde.
- **18 décembre, confiance.** Sur dix tickets, les tests écrits par l'IA étaient verts dix fois. Le travail était bon sept fois.

## Limites

Les dépôts exploités restent privés : ces vitrines publient la méthode et ses limites. Compteurs d'outils relevés le <!-- mesure:maj -->31/12/2026<!-- /mesure -->.

## In English

Icam engineer (2026) in applied AI. I run several AI agents together, each with a written role: one writes, another checks, a person decides. For a Quebec manufacturer, I built a pipeline that reads 360-page tenders and feeds four applications from a single entry. I am looking for a permanent role in Paris.
