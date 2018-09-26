# Config
Add your config files in the `config/` dir (`.php`, `.json` and `.ini` supported)

After that, you can access them in your views and php files.

**config/settings.php**
```php
return [
	'title' => 'MyApp',
];
```

**your-view.blade.php**
```php
Welcome to {{ Config::get('settings.title') }}.
```