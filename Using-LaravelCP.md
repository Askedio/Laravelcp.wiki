    NavigationHelper::Add(['nav' => 'main', 'sort' => '1', 'link' => url('/module'), 'title' => 'Module', 'icon' => 'fa-cubes']);
    HookHelper::Add(['hook' => 'dashboard', 'template' => 'l5cp-module::dashboard.welcome', 'sort' => '1']);
    SearchHelper::Add(
      ['model' => 'Askedio\Laravelcp\Models\User', 
      'name' => 'User', 
      'var' => 'user', 
      'columns' => ['email', 'name', 'id'], 
      'actions' => ['id' => 
            ['method'=>'link', 'action'=>'admin/users/?/edit']
           ]]
      
     );
