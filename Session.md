Seesion
=======

La session est activé au debut de chaque requête. Pas besoin de gérer session_start. Pour y acceder depuis un controller:

    $session = $this->getSession();

Pour y acceder depuis twig:

    {{session}}

On a plusieurs fonction:

    $session->set($key,$value);

permet de rajouter un champs a la session identifier par la valeur $key et qui a comme valeur $value

    $session->get($key);

permet de recuperer un champs identifier par la valeur $key

    $session->has($key);

permet de determiner si un champs identifier par la valeur $key exist

    $session->remove($key);

permet de supprimer un champs identifier par la valeur $key exist

    $session->clear();

supprimer la session

    $session->hasUser($);

Y a t'il un utilisateur dans la session

    $session->getUser();

Recuperer l'utilisateur (On recupere un objet)

    $session->getUser();

Definir l'utilisateur (on passe un objet qui sera serialize dans la session)

Enfin on a la method getFlashBag qui permet de recuperer le flashBag

    $session->getFlashBag();

Les FlashBag
============

Les flashBag sont des messages qui ne sont enregistrer dans la session qu un fois. Un fois qu'il seront afficher ils seronts supprimer. On s'en sers surtout pour afficher des message d'erreur ou de reusite.

Pour utiliser les flash bag il faut tester si il existe un flashBag avec tel ou tel cle et ansuite on iter sur ce flash bag

exemple avec les erreurs pour le formulaire d'inscription:


        {% if session.getFlashBag.has('error_register') %} // test d'existance
            <ul>
                {% for error in session.getFlashBag.get('error_register') %} //iteration
                    <li><p>{{error}}</p></li>
                {% endfor %}
            </ul>
        {% endif %}

