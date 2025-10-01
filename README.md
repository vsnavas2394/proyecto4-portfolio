# Para compilar el fichaero sass (los archivos css y scss)
1. sass --watch sass/app.scss css/style.css

# Guía de instalación con Vite + Sass

1. Instalar Node versión 22.12
2. npm create vite@latest sass-vite-template
3. cd sass-vite-template
4. npm i
5. npm i sass --save-dev
6. Crear fichero de configuración vite.config.js para conseguir que los enlaces de los archivos sean relativos

# Notas clase 37:
    # Solo comprobar las intalaciones (Ya todo esta instalado) 
1. Instalar Node JS: http://nodeje.org/en en su ultima version LTS
2. Comprobar la version de NodeJs: node -v
3. Comprobar la version de NP: npm -v
4. Instalar vite: npm install -g vite 
5. Comprobar que tenemos instalado vite con : vite -v

   # Tenemos node, vite y npm instalados 
6. Crear nuestro primer proyecto con vite: npm create vite
7. Luego seleccionamos Vanilla y JavaScript

   # Para entrar al proyecto desde VSC
8. Nos metemos a la carpeta que acabamos de crear con el nombre del proyecto
   Para abrir el archivo es: code base-vite-project-sass (Nombre del proyecto)

   # Para empezar el proyecto
9. Ejecutamos el siguiente comando para instalar las dependencias: npm i
10. Para ver si funciona y ver la web: npm run dev (Para arrancar)

    # Luego debemo de agregar sass para que funcione
11. Instalamos el modulo de sass para que vite pueda entender y compilar sass: npm i -d sass
12. Copiamos nuestra carpeta de archivos de sass a nuestro nuevo archivo
13. En el archivo main.js no llamamos cambiamos de css a --> import "./sass/style.scss";
#Para usar el mixin
