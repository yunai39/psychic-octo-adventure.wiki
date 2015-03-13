Welcome to the psychic-octo-adventure wiki!



# Psychic Octo Adventure

Les differents composants
=========================

Quand vous voulez accéder au site vous devez vous rendre dans le dossier web/ sur le fichier index.php?page=home


En MVC les pages sont en faite générer par des fonctions.

[Routing](https://github.com/yunai39/psychic-octo-adventure/wiki/Routing)
=======
Les routes permettent d'associer a un nom de page une fonction. Ainsi quand vous faites **index.php?page=home**
Vous appelez en faite la page **home**. 

Dans le fichier **config/routes.php** vous avez l'ensemble des routes définit

    $routes->add('home', new Routing\Route(  'CMS\\Controller\\HomeController::indexAction'));

Ceci veux dire que la page **home** (que l'on appel avec **index.php?page=home**) correspond a la fonction indexAction de la classe **CMS\\Controller\\HomeController::indexAction**


[Controller](https://github.com/yunai39/psychic-octo-adventure/wiki/Conroller)
==========
Les controllers sont ces classes ou chaque fonction correspond a une pages. Revenons sur notre HomeController

    class HomeController extends \Arch\Controller{
        public function indexAction(){
            return $this->render('Default/home.html.twig');
        }
    }

Cette fonction **indexAction** est la fonction qui affiche la page home. Pour le moment elle est très simple elle se contente de monter une **View**

Mais on pourrait imaginer quel fait des requêtes SQL des vérifications, de l'authentification

[Twig](https://github.com/yunai39/psychic-octo-adventure/wiki/Twig)
====

Twig est le moteur de templates. Il est appelle dans la fonction **indexAction** quand on appel **render**
Il appel le fichier définit dans src/CMS/View/Default/home.html.twig

Vous pouvez aussi passez des argument a twig comme dans la fonction **helloAction** qui elle est appeler **index.php?page=hello&name=toto**


    public function helloAction($request){
 		return $this->render('Default/hello.html.twig', array('name' => $request->get('name')));
    }

et dans votre fichier twig pour l'affichage

    Salut {{name}}!!


La puissance d'un modèle MVC, c'est que vous allez faire tout vos traitement dans Votre controller et tout vos rendu dans les fichier twig


Les systèmes de gestion de BDD
==============================

Il y a un petit système de gestion de base de donnée, directement intégrée dans les controller. Ce système vous permet de recuperer des elements de la base de donnée, d'en ajouter ou de les mettres à jour.

Le databasesManager est accesible depuis n'importe quel controller en fesant getDatabaseManager
Vous obtenez un objet qui vas permettre de gérer les entitées.

        $newMembre = new Membre();
        $membres = $db->getFinder('CMS\Model\Membre')->getAll();
        //Membre d'id 1
        $membre1 = $db->getFinder('CMS\Model\Membre')->get(1);

Creation d'un Membre

        $db = $this->getDatabaseManager();
        $newMembre = new Membre();
        $newMembre->setLogin('a')->setNom('lola')->setPrenom('zaza');
        $db->add($newMembre);

Pour que ce systeme fonctionne il faut pour chaque table créer un Class heritant de Arch\Connect\Entity
et de cree les attribut ainsi que des getter et setter

Attention !! Le nom de la table et les attribut doivent ^etre les memes qu'en BDD

Enfin si vous voulez seulement avoir un objet PDO de connexion:

        $conn = $this->getDatabaseManager()->getConnect();


[Session](https://github.com/yunai39/psychic-octo-adventure/wiki/Session)
======

Vous pouvez accèder au session depuis n'importe quel controller en fesant 

        $session = $this->getSession();
