Controller
==========

On retrouvera certain fonctionnalité des controller intéressante notamment les getter:

	public function getUser(){
		if($this->session->has('user')){
			return unserialize($this->session->get('user'));
	}
		else return false;
	}
	
	public function getDirectoryRoot(){
		return __DIR__.'/../../';
	}
	
	public function getDatabaseManager($databaseName = 'default'){
		return NULL;
	}

**render** qui permets d'afficher une vue Twig

	public function render($view, array $parameters = array(), Response $response = null)
	{
		//$parameters = $this->decode($parameters);
		$template = $this->twig->loadTemplate($view);
		return $template->display($parameters);
	}
	