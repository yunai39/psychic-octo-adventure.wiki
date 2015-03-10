Welcome to the psychic-octo-adventure wiki!

# Psychic Octo Adventure

Les differents composants
=========================

Quand vous voulez acceder au site vous devez vous rendre dans le dossier web/ sur le fichier index.php?page=home


En MVC les pages sont en faite generer par des fonctions.

Routing
=======
Les routes permettent d'associer a un nom de page une fonction. Ainsi quand vous faites **index.php?page=home**
Vous appelez en faite la page **home**. 

Dans le fichier **config/routes.php** vous avez l'ensemble des routes definit

    $routes->add('home', new Routing\Route(  'CMS\\Controller\\HomeController::indexAction'));

Ceci veux dire que la page **home** (que l'on appel avec **index.php?page=home**) correspond a la fonction indexAction de la classe **CMS\\Controller\\HomeController::indexAction**


Controller
==========


Twig
====