# Kit Cerveau IA

Les skills gratuits du **Kit Cerveau IA** : donne un cerveau à ton agent. Tu les installes une fois, et Claude connaît qui tu es, range tout ton travail par projet, se branche à tes outils et apprend tes méthodes.

## En 4 étapes

Tout se passe dans l'app [Claude](https://claude.ai/download), onglet **Code**. Chaque étape dans une nouvelle session.

### 1. Crée ton brain (un seul prompt)

Crée un dossier (par exemple `BrainIA`), ouvre-le dans Claude et envoie cette phrase :

```text
Crée mon brain dans ce dossier avec ce skill : https://github.com/Hydroen/kit-cerveau-ia/tree/main/skills/setup-brain
```

Claude te pose 10 questions (qui tu es, ton niveau, comment il doit bosser, tes projets en cours), puis il crée ton brain : un seul dossier où il range tout par projet, avec un `AGENTS.md` qui lui dit qui tu es et où tout se trouve, et un `ABOUT.md` par projet. Il écrit aussi ta façon de travailler dans les règles de tous tes agents, et il installe tout le kit : `/connect-tool`, `skill-manager` et `/grill-me` pour tous tes dossiers, `/done` dans ton brain.

### 2. Branche tes outils

Dans ton brain, tape `/connect-tool` suivi du nom de l'outil, par exemple `/connect-tool notion`. Claude installe l'outil officiel de ce service pour le piloter depuis l'ordi, ou, s'il n'y en a pas, écrit un petit script avec ta clé API. Puis il vérifie que ça marche et crée un skill pour s'en servir dans tous tes dossiers.

### 3. Apprends-lui tes méthodes

Fais une tâche une première fois avec Claude (ta review de la semaine, ta newsletter…), puis tape `/skill-manager` et demande « fais-en un skill ». La fois d'après, une seule commande suffit. Avant un gros projet, tape `/grill-me` : il te pose les bonnes questions avant d'agir.

### 4. Sauvegarde avec /done

À la fin de chaque conversation dans ton brain, tape `/done` : Claude range ce qui a changé dans le bon projet (l'état, les décisions et leur raison, les tâches), écrit une ligne dans ton journal et sauvegarde tout. C'est à toi d'y penser : il ne se lance pas tout seul.

Tu veux seulement les skills, sans brain ? Envoie `Installe ces skills : https://github.com/Hydroen/kit-cerveau-ia`, ou, si tu as Node.js :

```bash
npx skills add Hydroen/kit-cerveau-ia -g -a claude-code -s '*' -y
```

## Les skills

| Skill | Ce qu'il fait | Comment l'utiliser |
| --- | --- | --- |
| [`setup-brain`](skills/setup-brain/SKILL.md) | Monte ton brain après une interview de 10 questions : un dossier par projet avec son `ABOUT.md`, un `AGENTS.md` qui dit à Claude qui tu es, et installe tout le kit. | Avec le lien de l'étape 1. |
| [`done`](brain-skills/done/SKILL.md) | Sauvegarde une conversation dans le bon projet de ton brain (installé dans ton brain par setup-brain). | `/done` |
| [`connect-tool`](skills/connect-tool/SKILL.md) | Branche n'importe quel outil à Claude (Notion, Stripe...) et crée un skill pour s'en servir partout. | `/connect-tool notion` |
| [`skill-manager`](skills/skill-manager/SKILL.md) | Installe, met à jour ou retire un skill, et crée les tiens pour que Claude refasse tout seul un travail que tu fais souvent. | "Installe ce skill : <lien>", "fais-en un skill" |
| [`grill-me`](skills/grill-me/SKILL.md) | Une interview sans pitié pour affûter un plan avant d'agir (de [Matt Pocock](https://github.com/mattpocock/skills), licence MIT). | `/grill-me` |

## Sécurité

Ces skills ne contiennent aucune clé ni donnée personnelle. Tes clés restent sur ton ordi : ne les colle jamais dans un fichier sauvegardé sur GitHub.

Ce que ce fork change par rapport au kit d'origine :

- **Réglages globaux.** `setup-brain` te demande avant de toucher ton `~/.claude/CLAUDE.md`. S'il le remplace par un lien vers `~/.agents/AGENTS.md`, il en garde une copie (`CLAUDE.md.backup-<date>`) à côté. Si tu refuses, tout reste dans le dossier du brain.
- **Mises à jour relues.** `skills.sh update` montre d'abord ce qui a changé et n'applique rien sans `--yes`. Relis les changements avant d'accepter, même pour les skills du kit.
- **Skills tiers.** Un skill venant d'un autre dépôt est d'abord mis de côté dans `~/.cache/skill-review/` pour être lu. Il n'est installé qu'après ton accord (`--yes`).
- **Autonomie.** L'interview recommande le mode « étape par étape ». Même en mode « fais tout pour moi », l'agent demande avant d'installer un logiciel, de changer des réglages hors du dossier ou de faire une action irréversible.
- **Clés API.** Ne colle jamais une clé dans le chat : elle resterait dans l'historique de la conversation. Lance la commande `login` dans un terminal, comme `/connect-tool` te le propose. Si une clé a fini dans le chat, supprime-la sur le service et crée-en une nouvelle.

## Licence

[MIT](LICENSE). Utilise, modifie et partage librement.

Fait par [Melvyn](https://codelynx.dev) ([dépôt d'origine](https://github.com/Melvynx/kit-cerveau-ia)). Ce fork ajoute les garde-fous de la section Sécurité.
