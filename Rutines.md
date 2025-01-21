The template {{go to top}} inserts an intra-page link to the top of the page.
The link floats on the right side of the page and appears as shown here.
The template inserts the following HTML code:

<div style="float: right;">   [[#top|[top]]]</div>

Ajustar la configuración de la miniatura: 
Puede que MediaWiki no esté manejando bien las miniaturas de GIFs animados. 
Puedes intentar forzar la resolución correcta:

[[File:nombre_del_gif.gif|frame|none|alt=Texto alternativo]]

Mostrar archivos PDF dentro de MediaWiki

<pdf>File:2015_ArquitecturaDeSoftware-C1-3.pdf</pdf>

Verificación de extensiones en el archivo php.ini

php -m | findstr /C:"mbstring" /C:"fileinfo" /C:"intl"

Actualizar repo GIT

Lenovo 1@DESKTOP-1R53V1R MINGW64 /c/github
$ cd recott.github.io

Lenovo 1@DESKTOP-1R53V1R MINGW64 /c/github/recott.github.io (main)
$ git pull https://github.com/pmlugh/recott.github.io
remote: Enumerating objects: 15, done.
remote: Counting objects: 100% (15/15), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 12 (delta 6), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (12/12), 3.39 KiB | 55.00 KiB/s, done.
From https://github.com/pmlugh/recott.github.io
 * branch            HEAD       -> FETCH_HEAD
Updating 8adde02..d03eab2
Fast-forward
 docs/index.html | 7 ++++++-
 1 file changed, 6 insertions(+), 1 deletion(-)

Lenovo 1@DESKTOP-1R53V1R MINGW64 /c/github/recott.github.io (main)