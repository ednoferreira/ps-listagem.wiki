### Passo 1
Em seu projeto Laravel, altere alguns itens do composer.json como abaixo:

```json
"require": {
   "proseleta/ps-listagem": "^0.2"
},
"autoload": {
    "psr-4": {
       "App\\": "app/",
       "Proseleta\\Listagem\\" : "vendor/ednoferreira/ps-listagem/src"
    }
},
"repositories": [
    {
       "type": "vcs",
       "url": "https://github.com/ednoferreira/ps-listagem"
    }
],
```
### Passo 2
```terminal
composer update
```
### Passo 3
No arquivo config/app.php:
```php
/*
 * Package Service Providers...
*/
Proseleta\Listagem\ListagemServiceProvider::class,
```

### Testando:
No arquivo routes/web.php, crie uma rota para exibir uma simples listagem como no exemplo abaixo:
OBS: está cru, sem CSS, pois esta parte vai ser configurada via projeto independente da lib.

```php 
Route::get('/', function () {

    # iniciando a listagem:
    $listagem = new Proseleta\Listagem\Listagem('id_cargo');
    $listagem->setSource(\DB::table('tbconcursos_cargos'));
    $listagem->setColunas([
        'cargo',
        'id_concurso',
        'valor_inscricao'
    ]);
    return '<div style="width:830px">'.$listagem->render().'</div>';
});
```




