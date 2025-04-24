## 📌 Introducción

¡Gracias por tu interés en contribuir a este proyecto! Esta guía estandariza el proceso de contribución para garantizar un código de alta calidad y una colaboración efectiva. Sigue estos pasos para contribuir de manera eficiente.

## 🚀 Requisitos Previos

Antes de comenzar, asegúrate de tener lo siguiente:

* [Git](https://git-scm.com/) instalado en tu sistema.
* Una cuenta en [GitHub](https://github.com/).
* Acceso al repositorio del proyecto.
* Node.js y npm.

## 📂 Clonar el Repositorio

Para obtener una copia local del proyecto, usa el siguiente comando:

 ```
 git clone https://github.com/valeae/eco-stock.git
 ```

Luego, accede al directorio del proyecto:

 ```
 cd eco-stock
 ```

## 🔧 Configurar el Entorno de Desarrollo
### 🎨Frontend
* Instala las dependencias necesarias:
    ```
    cd eco-stock-frontend
    npm install
    ```
* Configura las variables de entorno.
* Verifica que el proyecto funciona correctamente ejecutando:
    ```
    npm run dev
    ```
### ⚙️Backend
* Crea y activa un entorno virtual:
    ```
    cd eco-stock-backend
    python -m venv venv
    source venv/bin/activate  # En Linux/Mac
    venv\Scripts\activate  # En Windows 
    ```
* Instala las dependencias necesarias:
    ```
    pip install -r requirements.txt
    ```
* Configura las variables de entorno.
* Ejecuta el servidor:
   ```
   python manage.py runserver
   ```

## 🌿 Creación de una Rama
- La rama principal es master, pero la rama de desarrollo actualizada es develop.
- Para cada nueva funcionalidad, crear una rama basada en develop con el formato feature/nombre-funcionalidad.
- Para correcciones, usar el formato `fix/descripcion-correccion`

Siempre trabaja en una rama separada. Usa la siguiente convención para nombrarla:

    git checkout -b tipo-nombre-breve

Ejemplo:

    git checkout -b feat-login-form

## ✍️ Commits Semánticos

Sigue el formato de [Conventional Commits](https://www.conventionalcommits.org/)
```
git commit -m "feat(auth): add login functionality using JWT"
git commit -m "fix(ui): correct button alignment on mobile"
```

### 📝Tipos de commits

- **feat**: Nueva funcionalidad.
- **fix**: Corrección de errores.
- **docs**: Cambios en la documentación.
- **style**: Cambios en formato (sin afectar la lógica del código).
- **refactor**: Refactorización sin cambio en funcionalidad.
- **test**: Agregar o modificar pruebas.
- **chore**: Tareas menores, cambios en configuración.

## 🔄 Sincronización con la Rama Principal

 Antes de enviar tus cambios, asegúrate de estar actualizado:
 ```
  git checkout main
  git pull origin main
  git checkout tu-rama
  git rebase main
```

## 🖀 Crear un Pull Request
Sube tus cambios al repositorio remoto:

 ```
 git push origin tu-rama
 ```

Ve a GitHub y abre un Pull Request (PR) hacia `develop`.

Asegúrate de:
* Usar un título semántico.
* Agregar una descripción clara del cambio.
* Solicitar revisión a los responsables del proyecto.

## 📋 Revisión y Aprobación

El equipo revisará tu PR y podrá hacer comentarios o sugerencias. Una vez aprobado:

* Se hará el merge a la rama principal.
* Se podría solicitar que hagas cambios antes de aprobar.

## 📝 Licencia

Al contribuir, aceptas que tu código se distribuya bajo los términos del proyecto.


**Gracias por contribuir y hacer crecer este proyecto. 🚀**