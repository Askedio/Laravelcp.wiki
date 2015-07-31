You can add navigation items in the Modules LaravelcpServiceProvider.php boot() function.

    NavigationHelper::Add(['nav' => 'main', 'sort' => '0',  'link' => url('/dashboard'), 'title' => trans('lcp::nav.dashboard'), 'icon' => 'fa-dashboard']);

** NavigationHelper::Add **
* nav: main, navbar-left, navbar-right
* sort: int, the order you want them sorted
* link: the href
* title: in between <a></a>
* icon: the font-awesome icon [required atm]
