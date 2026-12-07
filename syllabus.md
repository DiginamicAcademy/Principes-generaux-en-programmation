# Syllabus : Concepts généraux en programmation

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Concepts généraux en programmation |
| Titres RNCP visés | RNCP37873 : TP Concepteur développeur d'applications, niveau 6, ministère du Travail et des Solidarités<br>RNCP37674 : TP Développeur web et web mobile, niveau 5, ministère du Travail et des Solidarités<br>RNCP40573 : Expert en informatique et systèmes d'information, niveau 7, 3W ACADEMY |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Mode de déroulement | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formateur ou formatrice |
| Langages supports | Python 3.14, JavaScript (Node.js 24 LTS), Java 25 LTS |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent l'un des trois titres visés :

- RNCP37873 : TP Concepteur développeur d'applications, niveau 6 ;
- RNCP37674 : TP Développeur web et web mobile, niveau 5 ;
- RNCP40573 : Expert en informatique et systèmes d'information, niveau 7.

Il constitue un socle commun de concepts de programmation, indépendant du langage utilisé par la suite. Aucun bloc optionnel n'est visé : le module travaille des compétences des blocs obligatoires de ces titres, listées au § 4.

## 3. Prérequis

- Savoir ouvrir un terminal et y lancer une commande.
- Avoir installé au moins l'un des trois langages du cours (Python 3.14, Node.js 24 LTS ou Java 25 LTS), ou disposer d'un environnement en ligne.
- Aucune connaissance préalable en programmation n'est exigée ; avoir déjà écrit quelques lignes de code aide.

## 4. Objectifs pédagogiques et contribution au bloc

### 4.1 Objectifs pédagogiques

À la fin de ce module, les participants sauront :

1. Déclarer et utiliser des variables et des constantes, et les nommer correctement.
2. Reconnaître les types de base, manipuler un texte comme une suite de caractères, distinguer typage statique et dynamique, convertir une valeur.
3. Manipuler des tableaux, des listes et des tableaux associatifs : accès, ajout, retrait, parcours, copie.
4. Expliquer ce qu'est un objet, et distinguer l'égalité de l'identité.
5. Écrire une classe avec constructeur, attributs et méthodes, en protégeant son état.
6. Utiliser l'héritage et le polymorphisme, et savoir quand leur préférer la composition.
7. Découper un programme en modules et utiliser des librairies, standard ou tierces.

### 4.2 Contribution aux blocs RNCP

Les compétences ci-dessous sont celles que le module travaille réellement. Le module ne couvre pas l'ensemble des blocs cités : il en travaille les compétences suivantes, par la lecture, l'écriture et l'exécution de code.

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP37873 : TP Concepteur développeur d'applications | RNCP37873BC01 : Développer une application sécurisée | Installer et configurer son environnement de travail en fonction du projet |
| RNCP37873 : TP Concepteur développeur d'applications | RNCP37873BC01 : Développer une application sécurisée | Développer des composants métier |
| RNCP37674 : TP Développeur web et web mobile | RNCP37674BC02 : Développer la partie back-end d'une application web ou web mobile sécurisée | Développer des composants métier côté serveur |
| RNCP40573 : Expert en informatique et systèmes d'information | RNCP40573BC03 : Concevoir et développer une application informatique | Expliquer le recours aux patterns logiciels et de classes en POO |

## 5. Programme minuté

Le module dure une demi-journée, de 9h00 à 12h30, soit 3 h 30. Les exercices de fin de chapitre sont inclus dans les durées indiquées.

| Début | Fin | Séquence | Contenu |
|---|---|---|---|
| 9h00 | 9h10 | Accueil et cadrage | Objectifs, tour de table des langages connus, méthode "l'idée d'abord, le code ensuite". |
| 9h10 | 9h30 | 01 : Variables et constantes | Boîtes étiquetées, déclaration, affectation, constantes, conventions de nommage. Exercice : échanger deux valeurs, calculer une remise, éprouver une constante. |
| 9h30 | 10h00 | 02 : Types | Types de base, chaînes de caractères, typage statique ou dynamique, fort ou faible, conversions et pièges. Exercice : calculer un total à partir de textes de formulaire. |
| 10h00 | 10h35 | 03 : Tableaux et listes | Indices, ajout et retrait, parcours, références partagées, tableaux associatifs. Exercice : analyser une série de températures. |
| 10h35 | 10h50 | Pause | |
| 10h50 | 11h15 | 04 : Objets | État et comportement, notation pointée, égalité et identité, JSON. Exercice : créer et comparer des objets livre. |
| 11h15 | 11h45 | 05 : Classes | Classe et instance, constructeur, méthodes, encapsulation, membres de classe, classes de données. Exercice : écrire une classe Rectangle. |
| 11h45 | 12h10 | 06 : Héritage | Relation "est un", redéfinition, appel au parent, polymorphisme, abstraction, composition. Exercice : écrire une classe CompteEpargne à partir de Compte. |
| 12h10 | 12h25 | 07 : Import et librairies | Modules, bibliothèque standard, gestionnaires de paquets, installation d'une librairie tierce, choix et mise à jour d'une dépendance. Exercice : écrire un module geometrie et installer une librairie. |
| 12h25 | 12h30 | Synthèse | Aide-mémoire, questions, pistes de révision. |

## 6. Méthodes pédagogiques

- Chaque concept est présenté deux fois : d'abord par une image du quotidien, sans code ; ensuite en code, dans les trois langages côte à côte.
- Les participants suivent le langage qui les concerne et observent les autres, pour distinguer le concept de sa syntaxe.
- Chaque chapitre se termine par un exercice individuel, suivi d'une correction commentée en séance.
- Les schémas et l'aide-mémoire servent de support de révision.
- La formation est animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance selon le mode retenu. Il ou elle cadre le rythme, accompagne les exercices et commente les corrections.

## 7. Moyens

- Support de cours : sept chapitres et un aide-mémoire, accompagnés de diapositives et d'exercices corrigés.
- Un poste de travail par participant, avec Python 3.14, Node.js 24 LTS ou Java 25 LTS, ou un environnement en ligne équivalent.
- Un terminal pour lancer les exemples et les exercices.
- Un accès réseau pour l'exercice d'installation d'une librairie tierce.
- Selon le mode retenu, une salle équipée ou un poste à distance avec un outil de visioconférence. L'animation est assurée par un formateur ou une formatrice.

## 8. Modalités d'évaluation

- Évaluation formative continue, sans certification.
- À chaque chapitre, un exercice met en œuvre le concept étudié ; la correction est fournie et commentée.
- L'évaluation porte sur la capacité à écrire et exécuter un programme court dans au moins un des trois langages, et à reconnaître le même concept dans les deux autres.
- Ce module ne délivre pas de certification. Les compétences RNCP listées au § 4 sont évaluées dans le cadre du titre concerné.

## 9. Accessibilité

- Les supports sont fournis sous forme textuelle (Markdown), ce qui permet l'agrandissement et l'adaptation du format de lecture.
- Les adaptations de rythme, de support ou d'outil sont étudiées avec l'organisme de formation avant l'entrée en formation.
- La formation peut se dérouler en présentiel, à distance ou en mode mixte. À distance, une connexion stable et un outil de visioconférence sont nécessaires ; les supports et les exercices restent les mêmes.

## 10. Ressources

Les ressources ci-dessous sont les chapitres et documents du cours. Chaque chapitre se termine par un exercice corrigé, qui tient lieu de travaux pratiques.

- **Readme du cours** : présentation du module, objectifs, prérequis, parcours et trois langages d'exemple. Portée : situe l'ensemble des objectifs 1 à 7 et prépare la lecture des chapitres.
- **01 : Variables et constantes** : l'image des boîtes étiquetées, la déclaration, l'affectation, les constantes et les conventions de nommage dans les trois langages. Portée : contribue à l'objectif 1, "Déclarer et utiliser des variables et des constantes, et les nommer correctement", par la manipulation directe de valeurs et de noms.
- **02 : Types** : les types de base, le texte comme suite de caractères, le typage statique ou dynamique, fort ou faible, les conversions et les pièges classiques. Portée : contribue à l'objectif 2, "Reconnaître les types de base, manipuler un texte comme une suite de caractères, distinguer typage statique et dynamique, convertir une valeur", par des conversions et des cas d'erreur exécutés.
- **03 : Tableaux et listes** : la comparaison avec une feuille de tableur, les tableaux de taille fixe, les listes dynamiques, le parcours, les références partagées et les tableaux associatifs. Portée : contribue à l'objectif 3, "Manipuler des tableaux, des listes et des tableaux associatifs : accès, ajout, retrait, parcours, copie", par des opérations et un exercice de synthèse.
- **04 : Objets** : l'image du compte en banque, l'état et le comportement, la notation pointée, l'égalité et l'identité, la représentation en JSON. Portée : contribue à l'objectif 4, "Expliquer ce qu'est un objet, et distinguer l'égalité de l'identité", par la création et la comparaison d'objets.
- **05 : Classes** : la classe des mammifères, la classe et l'instance, le constructeur, les méthodes, l'encapsulation, les membres de classe et les classes de données. Portée : contribue à l'objectif 5, "Écrire une classe avec constructeur, attributs et méthodes, en protégeant son état", par l'écriture d'une classe complète avec validation.
- **06 : Héritage** : la relation "est un", la redéfinition, l'appel au parent, le polymorphisme, les classes abstraites et les interfaces, le choix entre héritage et composition. Portée : contribue à l'objectif 6, "Utiliser l'héritage et le polymorphisme, et savoir quand leur préférer la composition", par un exercice d'extension d'une classe existante.
- **07 : Import et librairies** : l'image de l'emprunt en bibliothèque, les modules, la bibliothèque standard, les gestionnaires de paquets, l'installation d'une librairie tierce, son choix et sa mise à jour. Portée : contribue à l'objectif 7, "Découper un programme en modules et utiliser des librairies, standard ou tierces", et à la compétence "Installer et configurer son environnement de travail en fonction du projet".
- **Aide-mémoire** : les images du cours et la syntaxe des trois langages, concept par concept. Portée : consolide les objectifs 1 à 7 et sert de support de révision.
- **Diapositives** : support de présentation du cours, avec les schémas et les tableaux de comparaison. Portée : accompagne tous les objectifs et donne une vue d'ensemble du parcours.

## 11. Mise à jour

- Dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.0.2.
- Référentiel RNCP consulté le 7 décembre 2026 : fiches RNCP37873 (https://www.francecompetences.fr/recherche/rncp/37873/), RNCP37674 (https://www.francecompetences.fr/recherche/rncp/37674/) et RNCP40573 (https://www.francecompetences.fr/recherche/rncp/40573/).
