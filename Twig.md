Twig
====


On peux rajouter des extensions a twig au fur et à mesure selon ce que vous voulez faire.

Pour le moment l'extension la plus utile est la fonction urlGenerator qui vous permet de generer un lien depuis le twig grace au nom de la page.

    {{urlgenerator('home'}}
    // Resultat: index.php?page=home

Il est aussi possible de passer des arguements en get

    {{urlgenerator('forum', {id: 1} ) }}
    // Resultat: index.php?page=forum&id=1

