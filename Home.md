Welcome to the psychic-octo-adventure wiki!


Avant de tenter quoi que ce soit placer vous dans le dossier et lancer la commande

    php composer.phar install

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
Les controllers sont ces classes ou chaque fonction correspond a une pages. Revenons sur not HomeController

    class HomeController extends \Arch\Controller{
        public function indexAction(){
            return $this->render('Default/home.html.twig');
        }
    }

Cette fonction **indexAction** est la fonction qui affiche la page home. Pour le moment elle est tres simple elle se contente de monter une **View**

Mais on pourrait imaginer quel fait des requetes SQL des verifications, de l'authentification

Twig
====

Twig est le moteur de templates. Il est appele dans la fonction **indexAction** quand on appel **render**
Il appel le fichier definit dans src/CMS/View/Default/home.html.twig

Vous pouvez aussi passez des argument a twig comme dans la fonction **helloAction** qui elle est appeler **index.php?page=hello&name=toto**


    public function helloAction($request){
 		return $this->render('Default/hello.html.twig', array('name' => $request->get('name')));
    }

et dans votre fichier twig pour l'affichage

    Salut {{name}}!!


La puissance d'un modele MVC, c'est que vous allez faire tout vos traitement dans Votre controller et tout vos rendu dans les fichier twig