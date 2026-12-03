# Syllabus — Concepts généraux en programmation

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Concepts généraux en programmation |
| Titres RNCP visés | RNCP37873 — TP Concepteur développeur d'applications<br>RNCP37674 — TP Développeur web et web mobile<br>RNCP40573 — Expert en informatique et systèmes d'information |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Langages supports | Python 3.14, JavaScript (Node.js 24 LTS), Java 25 LTS |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent l'un des trois titres visés :

- RNCP37873 — TP Concepteur développeur d'applications ;
- RNCP37674 — TP Développeur web et web mobile ;
- RNCP40573 — Expert en informatique et systèmes d'information.

Il constitue un socle commun de concepts de programmation, indépendant du langage utilisé par la suite. Aucun bloc optionnel n'est visé : le module travaille des compétences des blocs obligatoires de ces titres, listées au § 4.

## 3. Prérequis

- Savoir ouvrir un terminal et y lancer une commande.
- Avoir installé au moins l'un des trois langages du cours — Python 3.14, Node.js 24 LTS ou Java 25 LTS — ou disposer d'un environnement en ligne.
- Aucune connaissance préalable en programmation n'est exigée ; avoir déjà écrit quelques lignes de code aide.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce module, les participants sauront :

1. Déclarer et utiliser des variables et des constantes, et les nommer correctement.
2. Reconnaître les types de base, manipuler un texte comme une suite de caractères, distinguer typage statique et dynamique, convertir une valeur.
3. Manipuler des tableaux, des listes et des tableaux associatifs : accès, ajout, retrait, parcours, copie.
4. Expliquer ce qu'est un objet, et distinguer l'égalité de l'identité.
5. Écrire une classe avec constructeur, attributs et méthodes, en protégeant son état.
6. Utiliser l'héritage et le polymorphisme, et savoir quand leur préférer la composition.
7. Découper un programme en modules et utiliser des librairies, standard ou tierces.

### Contribution aux blocs RNCP

Les compétences ci-dessous sont celles que le module travaille réellement, telles que consignées dans `RNCP.yaml`. Le module ne couvre pas l'ensemble des blocs cités : il en travaille les compétences suivantes, par la lecture, l'écriture et l'exécution de code.

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP37873 — TP Concepteur développeur d'applications | BC01 — Développer une application sécurisée | Installer et configurer son environnement de travail en fonction du projet |
| RNCP37873 — TP Concepteur développeur d'applications | BC01 — Développer une application sécurisée | Développer des composants métier |
| RNCP37674 — TP Développeur web et web mobile | BC02 — Développer la partie back-end d'une application web ou web mobile sécurisée | Développer des composants métier côté serveur |
| RNCP40573 — Expert en informatique et systèmes d'information | BC03 — Concevoir et développer une application informatique | Justifier l'utilisation de patterns logiciels et de classes |

## 5. Programme minuté

Le module dure une demi-journée, soit 3 h 30. Les exercices de fin de chapitre sont inclus dans les durées indiquées.

| Durée | Cumul | Séquence | Contenu |
|---|---|---|---|
| 10 min | 0:10 | Accueil et cadrage | Objectifs, tour de table des langages connus, méthode « l'idée d'abord, le code ensuite ». |
| 20 min | 0:30 | 01 — Variables et constantes | Boîtes étiquetées, déclaration, affectation, constantes, conventions de nommage. Exercice : échanger deux valeurs, calculer une remise, éprouver une constante. |
| 30 min | 1:00 | 02 — Types | Types de base, chaînes de caractères, typage statique ou dynamique, fort ou faible, conversions et pièges. Exercice : calculer un total à partir de textes de formulaire. |
| 35 min | 1:35 | 03 — Tableaux et listes | Indices, ajout et retrait, parcours, références partagées, tableaux associatifs. Exercice : analyser une série de températures. |
| 15 min | 1:50 | Pause | — |
| 25 min | 2:15 | 04 — Objets | État et comportement, notation pointée, égalité et identité, JSON. Exercice : créer et comparer des objets `livre`. |
| 30 min | 2:45 | 05 — Classes | Classe et instance, constructeur, méthodes, encapsulation, membres de classe. Exercice : écrire une classe `Rectangle`. |
| 25 min | 3:10 | 06 — Héritage | Relation « est un », redéfinition, `super`, polymorphisme, abstraction, composition. Exercice : écrire une classe `CompteEpargne` à partir de `Compte`. |
| 15 min | 3:25 | 07 — Import et librairies | Modules, bibliothèque standard, gestionnaires de paquets, installation d'une librairie tierce, choix et mise à jour d'une dépendance. Exercice : écrire un module `geometrie` et installer une librairie. |
| 5 min | 3:30 | Synthèse | Aide-mémoire, questions, pistes de révision. |

## 6. Méthodes pédagogiques

- Chaque concept est présenté deux fois : d'abord par une image du quotidien, sans code ; ensuite en code, dans les trois langages côte à côte.
- Les participants suivent le langage qui les concerne et observent les autres, pour distinguer le concept de sa syntaxe.
- Chaque chapitre se termine par un exercice individuel, suivi d'une correction commentée en séance.
- Les schémas et l'aide-mémoire servent de support de révision.

## 7. Moyens

- Support de cours : sept chapitres et un aide-mémoire, accompagnés de diapositives et d'exercices corrigés.
- Un poste de travail par participant, avec Python 3.14, Node.js 24 LTS ou Java 25 LTS, ou un environnement en ligne équivalent.
- Un terminal pour lancer les exemples et les exercices.
- Un accès réseau pour l'exercice d'installation d'une librairie tierce.

## 8. Modalités d'évaluation

- Évaluation formative continue, sans certification.
- À chaque chapitre, un exercice met en œuvre le concept étudié ; la correction est fournie et commentée.
- L'évaluation porte sur la capacité à écrire et exécuter un programme court dans au moins un des trois langages, et à reconnaître le même concept dans les deux autres.
- Ce module ne délivre pas de certification. Les compétences RNCP listées au § 4 sont évaluées dans le cadre du titre concerné.

## 9. Accessibilité

- Les supports sont fournis sous forme textuelle (Markdown), ce qui permet l'agrandissement et l'adaptation du format de lecture.
- Les adaptations de rythme, de support ou d'outil sont étudiées avec l'organisme de formation avant l'entrée en formation.

## 10. Ressources

- [Readme du cours](Readme.md) : présentation, objectifs et parcours.
- Les sept étapes du cours :
  - [01 — Variables et constantes](01-Variables-et-constantes.md)
  - [02 — Types](02-Types.md)
  - [03 — Tableaux et listes](03-Tableaux-et-listes.md)
  - [04 — Objets](04-Objets.md)
  - [05 — Classes](05-Classes.md)
  - [06 — Héritage](06-Heritage.md)
  - [07 — Import et librairies](07-Import-et-librairies.md)
- [Aide-mémoire](A-Aide-memoire.md) : les images du cours et la syntaxe des trois langages, concept par concept.
- [Diapositives](slides.md) : support de présentation.
- Documentation officielle de Python, de Node.js et de Java, selon le langage suivi.

## 11. Mise à jour

Rédigé le 3 décembre 2026 à partir de la version v1.0.0 du cours public « Concepts généraux en programmation » (dépôt `DiginamicAcademy/Principes-generaux-en-programmation`). Le contenu du cours fait foi ; ce syllabus est régénéré à chaque version publiée.
