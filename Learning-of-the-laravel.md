# Source of learning
https://www.youtube.com/watch?v=ImtZ5yENzgE

lately, i have changed to learn from https://www.youtube.com/watch?v=376vZ1wNYPA.

# Start-up the server for continue studying
```console
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ php artisan serve
Starting Laravel development server: http://127.0.0.1:8000
[Mon Nov  1 21:41:53 2021] PHP 7.4.3 Development Server (http://127.0.0.1:8000) started
```

# The change of logo
Laravel 8 using JetStream.  The change of logo is in `/var/www/localhost/public_html/resources/views/components/application-logo.blade.php`. 
I changed the svg by changing it's path.  The project is using laravel-breeze rather then laravel-jetstream.

# Problem of npm run dev
When I tried to use `npm run dev`, I ran into the following error.  The use of the css preprocessor is according to (https://www.youtube.com/watch?v=376vZ1wNYPA&t=10459s).

```
ERROR in ./resources/scss/app.scss
Module build failed (from ./node_modules/mini-css-extract-plugin/dist/loader.js):
ModuleBuildError: Module build failed (from ./node_modules/sass-loader/dist/cjs.js):
ValidationError: Invalid options object. Sass Loader has been initialized using an options object that does not match the API schema.
 - options has an unknown property '1'. These properties are valid:
   object { implementation?, sassOptions?, additionalData?, sourceMap?, webpackImporter?, warnRuleAsWarning? }
    at validate (/mnt/e/max/laravel/node_modules/webpack/node_modules/schema-utils/dist/validate.js:105:11)
    at Object.getOptions (/mnt/e/max/laravel/node_modules/webpack/lib/NormalModule.js:578:19)
    at Object.loader (/mnt/e/max/laravel/node_modules/sass-loader/dist/index.js:25:24)
    at processResult (/mnt/e/max/laravel/node_modules/webpack/lib/NormalModule.js:751:19)
    at /mnt/e/max/laravel/node_modules/webpack/lib/NormalModule.js:853:5
    at /mnt/e/max/laravel/node_modules/loader-runner/lib/LoaderRunner.js:399:11
    at /mnt/e/max/laravel/node_modules/loader-runner/lib/LoaderRunner.js:251:18

1 ERROR in child compilations (Use 'stats.children: true' resp. '--stats-children' for more details)
webpack compiled with 2 error
```

## Solution
My webpack.mix.js default is like this
```
mix.js('resources/js/app.js', 'public/js')
    .sass('resources/scss/app.scss', 'public/css', [
    require('postcss-import'),
    require('tailwindcss'),
    require('autoprefixer'),
]);
```

Those required items made me run into trouble and I removed them.  The command `npm run dev` then works.