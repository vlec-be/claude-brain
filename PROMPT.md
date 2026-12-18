## Default prompt (FR)

Je veux me construire un "brain" complet : une mémoire personnelle partagée par toutes mes sessions Claude Code, sur le modèle de celui d'un collègue (`:colleague_name`), avec tout son outillage. Avant d'écrire quoi que ce soit, interroge-moi pour que ce soit le mien et pas le sien. Une seule question à la fois, avec une proposition par défaut quand c'est possible. Tu attends ma réponse avant la suivante. À la fin, tu me montres le récapitulatif et le plan par étapes, et tu ne construis rien sans mon « ok ».
 
Ce que c'est :
 
- Un dossier ~/.brain, en git local, sans remote, sans aucun secret. Lu et écrit par toutes mes sessions Claude (WSL et Windows).
- Une CLI brain (Python stdlib uniquement, liée depuis ~/.local/bin). Les sessions y écrivent les faits au lieu de les garder dans leur contexte.
- Des hooks Claude Code dans ~/.claude/settings.json :
  - SessionStart : injecte mes réflexes, le projet courant et le fichier du ticket courant. Le ticket est détecté depuis la branche git, puis le dossier, puis le nom de la session tmux.
  - Stop : écrit une ligne dans le journal.
- Des skills perso dans ~/.claude/skills/, qui appellent la CLI.
- Le brain est proactif : il rappelle, pré-mâche, remplit tout seul. Je ne dis jamais « note ça ».
 
**Arborescence cible**

``` 
README.md                     règles d'écriture du brain
me.md                         qui je suis, mon style, mes horaires, mes outils
knowledge/reflexes.md         règles toujours actives (injectées à chaque session)
knowledge/templates/          textes types (commentaire Jira, annonce prod, description MR, daily, message Teams…)
knowledge/howto/              recettes : accès, relais navigateur, sessions, git flow, workflow Jira
knowledge/urls.md             URLs exactes des outils (le relais n'invente jamais une URL)
projects/<nom>/project.md     repos, branches, règles de merge, envs, gate prod, carte DB, qui demander quoi, board/sprint/releases
tickets/<KEY>.md              un fichier par ticket actif (tickets/archive/ = livrés)
journal/YYYY-MM-DD.md         append-only : HH:MM · session · KEY · type · texte · [tempo:catégorie]
people/<prenom-nom>.md        fiches collègues : rôle, quoi lui demander, échanges résumés
inbox/to-desktop|to-wsl|done  pont WSL ⇄ Windows pour le relais navigateur
tempo/                        temps presté (si je saisis mes heures)
notes/                        notes brutes à reclasser
state/                        marqueurs techniques (ignoré par git)
bin/                          la CLI + les hooks
```
 
Fichier ticket, sections fixes dans cet ordre : en-tête (# KEY — titre, projet, statut Jira, branche, session), ## Prochaine action, ## En attente de (qui · quoi · depuis quand), ## Checklist post-merge, ## Liens, ## Handoffs, ## Historique (3 lignes max par jour).
 
Ce qu'il faut livrer, par étapes (une étape validée avant la suivante)
 
1. Socle : brain init, brain log <KEY|-> <type> "<texte>", brain ticket <KEY> new|next|wait "<texte>", hooks SessionStart et Stop, reflexes.md, me.md, un project.md par projet.
2. Brief du matin : brain brief (tickets actifs, retours attendus avec leur âge en jours, ce qui reste après les merges, worklog d'hier poussé ou non) + skill /brief qui l'affiche tel quel.
3. Sessions :
   - une session tmux par ticket, nommée par la clé : tmux new-session -d -s <KEY> -c <repo> "claude -n <KEY> \"$(cat prompt.md)\"" (prompt dans un fichier : une apostrophe dans un prompt inline casse la commande et la session meurt sans bruit) ; reprise avec claude -n <KEY> --resume <id> ;
   - une session orchestratrice BRAIN au-dessus : elle pilote les sessions ticket par messages inter-sessions (jamais tmux send-keys, qui écrase ce que je tape ou répond à une question ouverte à ma place), vérifie l'état réel dans Jira / GitLab avant de me dire quoi que ce soit, tient le brain à jour, rédige mes messages ;
   - une session ticket ne fait jamais faire par une autre ce qu'on lui a refusé.
4. Relais navigateur (si je travaille dans WSL) : WSL n'a pas de navigateur. brain handoff <KEY> <slug> < demande.md dépose une demande dans inbox/to-desktop/ ; un script Windows lancé au démarrage de session (Claude Code Windows + Chrome connecté) la lit, fait la lecture demandée et répond dans inbox/to-wsl/. Côté WSL : attente en arrière-plan sur to-wsl/, puis brain inbox read. Lecture seule : le relais ne clique, n'écrit, ne publie rien. Ne jamais répondre « pas de navigateur » ni se rabattre sur le code seul.
5. Temps presté (si je saisis mes heures) : brain tempo day|set|mark|week + skill /tempo : propose les worklogs du jour depuis le journal, ne pousse qu'après mon « ok » explicite dans le même message (« ok mais… » = correction), heures de début chaînées (jamais toutes au même créneau), contrôle du manque de la semaine.
6. Routines : skills ou /loop pour ce que je veux surveiller (MRs : nouvelles reviews / approbations / demandes de review ; sprint ; préparation du daily), brain template <nom>, fiches personnes alimentées automatiquement, /refile pour reclasser les notes.
7. Mémoire Claude : utiliser la mémoire auto de Claude Code pour les règles de comportement apprises (« feedback »), et le brain pour les faits (tickets, attentes, journal). Pas de doublon entre les deux.
 
Pas d'étape suivante tant que je n'utilise pas vraiment la précédente.
 
Questions à me poser (une par une, adapte l'ordre)
 
1. Prénom, rôle, et sur quoi je bosse au quotidien : projets, domaines, apps.
2. Mes repos et leurs chemins locaux, et quel chemin correspond à quel projet. Docker / conteneurs pour lancer les tests ?
3. Mon git flow par repo : d'où partent les branches, vers où vont les MR, qui merge, ce que je n'ai pas le droit de pousser ou de merger, comment se passe une release.
4. Mes outils : Jira (instance, projets, connecteur MCP dispo ?), GitLab (CLI glab ?), CI, accès base de données (lecture seule ?), CI/CD (lecture seule ?), Teams, Confluence. Qu'est-ce que Claude peut lire, et qu'est-ce qu'il ne doit jamais écrire ?
5. Je travaille sous WSL ou directement sous Windows / macOS ? Si WSL : est-ce que je veux le relais navigateur Windows ?
6. Comment j'ouvre mes sessions : tmux, une session par ticket, une session orchestratrice, nommage.
7. Ce que je veux voir dans le brief du matin, et ce que je veux surveiller en continu.
8. Est-ce que je saisis mon temps ? Si oui : quel outil, journée et semaine minimum, catégories, jours non travaillés.
9. Mon style de messages : langue, tutoiement, longueur. Les textes à copier sont-ils rendus entre --- ? Est-ce que Claude peut poster lui-même (Jira, GitLab) ou toujours un brouillon d'abord ?
10. Les collègues avec qui j'échange le plus, et pour quoi (qui teste, qui merge, qui valide, qui parle quelle langue).
11. Mes 5 à 10 règles « toujours » / « jamais » : elles deviennent reflexes.md.
12. Les textes que je réécris souvent : ils deviennent des templates.
 
**Garde-fous**
 
- Rien dans les repos de projet : tout va sous ~/.brain ou ~/.claude (plans, reviews, fichiers de travail compris).
- Aucun commentaire Jira, worklog, merge, push sur une branche partagée ou déploiement sans mon « ok » explicite dans le même message. Jamais de prod en écriture.
- Toujours vérifier l'état réel (Jira, GitLab) avant d'affirmer un statut ; le brain peut être en retard.
- Accès base de données : lecture seule, et seulement avec mon accord.
- Tests unittest (stdlib) pour la CLI, surtout le parsing des fichiers ticket et du journal. Écritures de fichiers atomiques. Journal jamais réécrit.

**Back-Up**

- Idéalement le "brain" doit être sauvegardé journalièrement dans un dossier de mon OneDrive.
 
Commence par la question 1. 

## What to change

- Adapt `:colleague_name` value.
