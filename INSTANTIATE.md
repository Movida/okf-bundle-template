# Instancier ce template

Cette checklist est conçue pour être **déroulée par une session Claude qui
interroge l'humain**. Si tu es cette session : pose les questions dans l'ordre,
une par une, attends la réponse, et n'invente aucune valeur par défaut sur les
points marqués « demander ». Quand tout est rempli, supprime ce fichier du dépôt
instancié — il n'a plus d'objet.

Si tu es un humain qui préfère faire à la main : les mêmes étapes se suivent
très bien seul.

---

## 1. Identité de la base

**Demander :** de quoi cette base parle-t-elle, en une ou deux phrases ?
En creux, qu'est-ce qui n'y a explicitement pas sa place ?

Déduire de la réponse, puis **faire valider** :

- `name` — identifiant technique, motif `[a-z0-9-]+`. C'est la valeur que les
  outils MCP attendront en paramètre `base`. Court et sans ambiguïté :
  `solution-editeur-x`, pas `base` ni `kb`.
- `title` — nom lisible, ≤ 100 caractères, une seule ligne.
- `description` — 1 à 3 phrases. **Rédige-la pour le routage** : elle sera
  injectée dans les descriptions d'outils MCP de toutes les sessions connectées
  au hub, et c'est sur elle qu'un agent décidera d'interroger cette base plutôt
  qu'une autre. « Documentation de X » ne suffit pas ; dis ce qu'on y trouve.

Reporter les trois valeurs dans `okf-bundle.yaml`, et le `title` dans le titre
de `GOVERNANCE.md`.

## 2. Périmètre

**Demander :** cite deux ou trois choses qui appartiennent clairement à cette
base, et deux ou trois qui n'y appartiennent pas.

Remplacer les placeholders de la section « Périmètre » de `GOVERNANCE.md` par
ces exemples concrets. Des exemples réels valent mieux qu'une définition
abstraite : c'est sur eux que le gestionnaire calera son jugement.

## 3. Golden rules

Le template propose six règles de départ. Les passer en revue avec l'humain :

**Demander, pour chacune :** celle-ci convient-elle telle quelle ?

Puis : **y a-t-il une règle propre à ce domaine ?** (règle 7). Exemples de ce
qui remonte souvent : « toute procédure indique la version du produit sur
laquelle elle a été vérifiée », « aucune capture d'écran, elles périment trop
vite », « les incidents sont datés et portent leur numéro de ticket ».

## 4. Organisation du corpus

**Demander :** comment veux-tu ranger les documents ? Par domaine
fonctionnel ? par produit ? par type (procédures / incidents / références) ?

Créer les sous-répertoires correspondants sous `knowledge/`, et mettre à jour
l'arborescence donnée dans la section « Organisation du corpus » de
`GOVERNANCE.md`. Ne pas créer de répertoire « au cas où » : un répertoire vide
est du bruit pour la recherche comme pour la lecture.

## 5. Style

**Demander :** langue du corpus ? tutoiement ou vouvoiement dans les
procédures ? y a-t-il un glossaire ou des conventions de nommage existants à
respecter ?

Reporter dans la section « Style et conventions » de `GOVERNANCE.md`.

## 6. Schéma de frontmatter

**Demander :** quelles valeurs de `type` vas-tu réellement utiliser ?

Les lister dans le champ `type` de `schema.yaml`. Puis proposer, sans imposer :
« veux-tu suivre la fraîcheur des documents ? » — si oui, garder `verified` et
`stale_after` ; si non, les retirer du schéma plutôt que les laisser inutilisés,
ce qui égarerait le gestionnaire.

**Demander aussi :** la base aura-t-elle des scripts qui vérifient ses propres
règles (format d'une section, liens vers d'autres bases, secrets) ou qui
régénèrent des vues ? Si oui, les déclarer dans `governance.checks` du
manifeste, dans l'ordre où ils s'enchaînent : le gestionnaire les rejouera sur
une copie avant chaque revue (`okf-review verify`). Une règle propre à la base
que ces scripts ne vérifient pas s'écrit dans `GOVERNANCE.md`, jamais dans la
skill de revue du hub, qui est générique.

**Demander enfin :** des champs, des sections ou des tags ont-ils un sens que
l'interface du hub devrait montrer — d'où vient un contenu et sa preuve, une
section « pièges », des tags `facette:valeur`, une période ? Si oui, compléter le
profil en fin de `schema.yaml` (rôles, `types`, `facets`, `sections`, `views`).
Si la base citera d'autres bases, les nommer dans `cites` du manifeste.

## 7. Premier document

**Demander :** quel est le premier vrai sujet à documenter ?

Écrire ce document dans `knowledge/`, en suivant le schéma retenu, et
supprimer `knowledge/exemple-document.md`. Un template livré avec son document
d'exemple encore en place produit une base dont le premier résultat de
recherche est du remplissage.

Mettre à jour `knowledge/index.md` et `knowledge/log.md` en conséquence.

## 8. Valider la gouvernance et passer à `stable`

Le `GOVERNANCE.md` du template est livré avec `status: draft` dans son
frontmatter. Tant que ce statut tient :

- `kb_governance` préfixe ses sorties de
  `[GOUVERNANCE EN BROUILLON — les règles peuvent évoluer, les propositions
  restent acceptées]` ;
- la skill `kb-review` prévient l'humain, à chaque revue, que les règles
  appliquées ne sont pas validées.

Rien n'est bloqué pour autant : les propositions sont acceptées et les revues
possibles en brouillon. C'est un avertissement, pas une machine à états.

**Demander :** les golden rules et le périmètre, tels qu'ils sont maintenant,
sont-ils ceux que tu veux voir appliqués à toute proposition ?

Sur réponse affirmative, passer le frontmatter à :

```yaml
---
status: stable
---
```

Sur réponse négative, laisser `draft` : c'est exactement ce à quoi il sert.
Le repasser à `stable` plus tard ne demande qu'une ligne.

## 9. Finalisation du dépôt

```sh
# Renommer le remote si le dépôt vient d'un clone du template
git remote remove origin      # ou : git remote set-url origin <ton-url>

rm INSTANTIATE.md
rm -r arbre                   # déclaration HOLARCH du template, propre à lui
git add -A
git commit -m "Instanciation de la base <name>"
```

Si la base est suivie par HOLARCH, la déclarer ensuite comme un projet à part entière :
`holarch projet creer <name> --type depot-public` (type à adapter à la visibilité du dépôt).

## 10. Déploiement sur le hub

```sh
cd <racine-du-hub>
git clone <url-du-bundle> bases/<name>
```

Puis, depuis une session connectée au hub, appeler l'outil `kb_hub_rescan`.

Si la base déclare des `governance.checks`, l'opérateur du hub les approuve
après relecture des scripts, dans `hub-config.local.yaml` (jamais versionné) :
`trusted-checks: [<name>]`. Sans cette ligne, `okf-review verify` refuse de les
lancer.

**Rappeler à l'humain :** le rescan n'a d'effet que sur la session qui
l'exécute. Les autres sessions Claude déjà ouvertes sur ce hub ne verront la
nouvelle base qu'après leur propre rescan, ou après redémarrage.

## 11. Vérification

Depuis une session connectée :

- `kb_list` → la base apparaît, avec son titre, sa description et son nombre de
  documents ;
- `kb_governance` avec `base: <name>` → les golden rules et le schéma sortent ;
- `kb_search` sur un mot du premier document → il est trouvé ;
- `kb_propose` avec une proposition d'essai → elle atterrit dans
  `proposals/pending/` et un commit `proposal: …` apparaît dans le dépôt ;
- `kb_proposal_status` avec l'`id` retourné → la proposition ressort `pending`.

Résoudre ensuite la proposition d'essai avec la skill `kb-review`, puis rappeler
`kb_proposal_status` sur le même `id` : le verdict doit sortir, avec
`integrated-into` ou le motif de rejet. C'est la boucle complète
contribution → revue → consultation, à vérifier avant d'ouvrir la base à des
contributeurs.
