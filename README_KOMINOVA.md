# KOMINOVA

**Votre regard sur le monde**

KOMINOVA est une plateforme média numérique destinée à présenter et
partager des publications, des photographies et des vidéos. Le site est
accessible au public, tandis que la création et la gestion des
publications sont réservées aux administrateurs autorisés.

## Présentation

KOMINOVA propose une expérience simple et visuelle : découvrir les
publications, consulter les photos et les vidéos, lire les informations
associées et partager les contenus.

Le projet privilégie une interface légère, adaptée aux téléphones,
tablettes et ordinateurs.

## Fonctionnalités du site

### Espace public

-   Accueil présentant les contenus mis en avant et les publications
    récentes.
-   Découverte des publications disponibles.
-   Espaces dédiés aux photos et aux vidéos.
-   Page de présentation de KOMINOVA.
-   Page individuelle pour consulter une publication et la partager.
-   Réactions et commentaires, selon les fonctions activées.

### Espace d'administration

L'accès à l'administration est réservé aux comptes autorisés.
L'administrateur peut gérer les publications et leurs médias,
enregistrer des brouillons, publier ou retirer un contenu et modérer les
commentaires.

Le tableau de bord est également destiné au suivi de l'activité du site
et des statistiques de consultation. Les statistiques nécessitent la
configuration de la base de données prévue à cet effet.

## Technologies

-   **HTML, CSS et JavaScript** pour l'interface du site.
-   **Supabase** pour l'authentification, la base de données et le
    stockage des médias.
-   **GitHub Pages** pour l'hébergement du site public.

## Structure du dépôt

  -----------------------------------------------------------------------
  Fichier                             Rôle
  ----------------------------------- -----------------------------------
  `index.html`                        Accueil et espace public de
                                      KOMINOVA

  `admin.html`                        Tableau de bord et gestion réservés
                                      aux administrateurs

  `about.html`                        Présentation de KOMINOVA

  `README.md`                         Documentation du projet
  -----------------------------------------------------------------------

Les fichiers de configuration ou scripts SQL complémentaires doivent
être conservés dans le dépôt lorsqu'ils sont nécessaires à
l'installation ou à la maintenance.

## Configuration

Le site utilise un projet Supabase. Pour exécuter le projet dans votre
propre environnement :

1.  Créez ou sélectionnez le projet Supabase utilisé par KOMINOVA.
2.  Vérifiez les tables, les règles de sécurité RLS et le bucket de
    stockage requis par l'application.
3.  Configurez dans le code les paramètres publics Supabase
    correspondant à votre projet.
4.  N'insérez jamais une clé `service_role` ou une clé secrète dans le
    code accessible au public.
5.  Vérifiez que seul un compte administrateur autorisé peut accéder aux
    fonctions de gestion.
6.  Testez les publications, les médias, les commentaires et les
    réactions avant de mettre à jour le site public.

Les scripts SQL éventuels doivent être exécutés dans le SQL Editor du
projet Supabase correspondant, après vérification de leur contenu. Ne
relancez pas un script de création de tables sans vérifier s'il a déjà
été appliqué.

## Publication avec GitHub Pages

Le dépôt est prévu pour être publié avec GitHub Pages. Le fichier
`index.html` doit rester à la racine de la branche configurée pour la
publication.

Après chaque modification :

1.  Vérifiez les changements dans les fichiers.
2.  Enregistrez-les dans GitHub avec un commit.
3.  Attendez la fin du déploiement GitHub Pages.
4.  Ouvrez le site publié et testez-le sur téléphone et ordinateur.

## Référencement (SEO)

KOMINOVA vise à rendre ses pages publiques accessibles aux moteurs de
recherche. Les pages et publications destinées au public doivent
disposer de titres et descriptions pertinents, d'URL stables et de liens
accessibles sans connexion. Les brouillons et l'espace d'administration
ne doivent pas être indexés.

L'indexation par Google n'est jamais garantie. Elle dépend notamment de
l'exploration et de l'évaluation des pages par Google. Google Search
Console peut être utilisé pour vérifier le site et suivre son
indexation.

## Sécurité et confidentialité

-   L'administration doit rester protégée par l'authentification et les
    règles d'autorisation Supabase.
-   Les règles RLS doivent limiter les opérations d'écriture aux
    administrateurs autorisés.
-   Les informations privées des visiteurs ne doivent pas être affichées
    publiquement.
-   Les statistiques de consultation doivent être utilisées de manière
    proportionnée et ne pas servir à identifier inutilement les
    visiteurs.
-   Ne publiez jamais de clés secrètes, mots de passe ou jetons d'accès
    dans ce dépôt.

## Identité

**Nom :** KOMINOVA\
**Slogan :** Votre regard sur le monde\
**Modèle :** plateforme média administrée\
**Langue principale de l'interface :** français

------------------------------------------------------------------------

*Documentation du projet KOMINOVA. Mettez ce fichier à jour lorsque les
fonctionnalités, la configuration ou l'architecture du site évoluent.*
