# 🛒 CRUD de Productos - Laravel

Este proyecto es una aplicación web desarrollada con **Laravel** que implementa un CRUD (Crear, Leer, Actualizar y Eliminar) de productos. Incluye autenticación de usuarios utilizando Laravel Breeze.

---

## 📌 Funcionalidades

* ✅ Registro e inicio de sesión de usuarios
* ✅ Crear productos
* ✅ Listar productos
* ✅ Editar productos
* ✅ Eliminar productos
* ✅ Paginación de resultados
* ✅ Interfaz con Blade y Tailwind CSS

---

## 🛠️ Tecnologías utilizadas

* **Laravel**
* **PHP**
* **MySQL**
* **Blade (Motor de plantillas)**
* **Laravel Breeze**
* **Tailwind CSS**
* **Vite**
* **Node.js & NPM**

---


### 1. Instalar dependencias de PHP

```bash
composer install
```

### 2. Instalar dependencias de Node

```bash
npm install
```

### 3. Configurar el archivo `.env`

Copia el archivo de ejemplo:

```bash
cp .env.example .env
```

Luego configura tu base de datos:

```env
DB_DATABASE=tu_base_de_datos
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Generar clave de la aplicación

```bash
php artisan key:generate
```

### 5. Ejecutar migraciones

```bash
php artisan migrate
```

### 6. Compilar assets

```bash
npm run dev
```

### 7. Levantar el servidor

```bash
php artisan serve
```

---

## 🚀 Uso

Accede a la aplicación en tu navegador:

```
http://127.0.0.1:8000
```

Para ver el CRUD de productos:

```
http://127.0.0.1:8000/products
```

---

## 🔐 Autenticación

El sistema incluye:

* Registro de usuarios
* Inicio de sesión
* Protección de rutas (middleware `auth`)

---

## 📂 Estructura relevante

* `app/Http/Controllers/ProductController.php`
* `resources/views/products/`
* `routes/web.php`
* `database/migrations/`

---

## ⚠️ Notas

* Asegúrate de tener **XAMPP/WAMP/Laragon** activo
* Verifica que MySQL esté corriendo
* No olvides ejecutar `npm run dev` para los estilos

---

## 👨‍💻 Autor

* **Abrahan Tuñon**

---

## 📄 Licencia

Este proyecto es de uso académico.



Imagenes de Resultado--------
![Laravel](image.png)


