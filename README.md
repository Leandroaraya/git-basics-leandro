"# Mi primer repositorio" 
# Mi primer repositorio

## 📘 Descripción
Este repositorio fue creado para aprender los comandos básicos de Git.

## 🧩 Comandos utilizados y su función

1. `mkdir mi-primer-repo`  
   → Crea una carpeta llamada *mi-primer-repo*.

2. `cd mi-primer-repo`  
   → Entra a esa carpeta.

3. `git init`  
   → Inicializa un nuevo repositorio Git local.

4. `echo "# Mi primer repositorio" > README.md`  
   → Crea el archivo README con un título inicial.

5. `git add README.md`  
   → Prepara el archivo README para ser guardado (stage).

6. `git commit -m "Initial commit: Agregar README básico"`  
   → Crea el primer commit con el archivo README.

7. `.gitignore`  
   → Archivo usado para indicar qué archivos **no** deben ser rastreados por Git.  
     En este caso se añadió `desktop.ini`.

8. `git status` y `git log --oneline`  
   → Sirven para revisar el estado del repositorio y los commits realizados.



---------------------------------------------------------------------------
## configuracion inicial
git config --global user.name "Tu Nombre Completo"
git config --global user.email "tu.email@ejemplo.com"
git config --global core.editor "code --wait"  # Para VS Code
git config --global init.defaultBranch main

## Verificacion de configuracion
git config --list --show-origin

## Crear primer repositorio


mkdir mi-primer-repo                                  → crear carpeta
cd mi-primer-repo                                     → ingresar a la carpeta
git init                              → iniciar repositorio donde ahora la carpeta pasa a ser una carpeta mejorada con git
echo "# Mi primer repositorio" > README.md            → crea un archivo readme.md con un texto #mi primer repositorio dentro
git status
git add README.md                                     → agregar archivo al área de stage
echo "desktop.ini" > .gitignore     →despues se tuvo que ingresar y eliminar comillas porque no reconocia el archivo desktop.ini
git add .gitignore                                    → agregar archivo al área de stage
git commit -m "Initial commit: Agregar README básico" → guardar cambios con descripción
git status                                            → revisa el estatus de los archivos si hay que hacer algun commit
git log --oneline                                     → muestra los commit con sus codigos y su historial 

R