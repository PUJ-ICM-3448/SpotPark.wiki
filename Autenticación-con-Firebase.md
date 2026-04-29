# Autenticación con Firebase

SpotPark utiliza **Firebase Authentication** para el manejo seguro de cuentas de usuario. La autenticación es el primer paso del flujo de la aplicación: ningún usuario puede acceder al mapa de parqueaderos sin haber iniciado sesión o registrado una cuenta.

## Método de autenticación

Se implementó autenticación por **correo electrónico y contraseña** (`Email/Password`), que es uno de los proveedores nativos de Firebase Authentication. Esto permite:

- Crear nuevas cuentas de usuario
- Iniciar sesión con cuentas existentes
- Validación automática del formato de correo electrónico
- Validación automática de longitud mínima de contraseña (6 caracteres, exigida por Firebase)
- Manejo de errores como correo duplicado, contraseña débil o credenciales incorrectas

## Configuración del proyecto

El proyecto está vinculado al servicio Firebase mediante el archivo `google-services.json`, ubicado en la raíz del módulo `app/`. Las dependencias relevantes en `build.gradle.kts`:

- `com.google.firebase:firebase-auth`
- `com.google.firebase:firebase-bom`
- `com.google.gms.google-services` (plugin)

## Flujo de autenticación

### 1. Pantalla de Login (`MainActivity.kt`)

La pantalla principal de la aplicación es el login, implementado con **Jetpack Compose**. Captura correo y contraseña en campos `OutlinedTextField`, y al presionar "Iniciar Sesión" ejecuta:

\```kotlin
auth.signInWithEmailAndPassword(usuario, contrasena)
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            onLogin() // Navega al MapaActivity
        } else {
            Toast.makeText(context, "Error: ${task.exception?.message}", Toast.LENGTH_SHORT).show()
        }
    }
\```

Antes de invocar a Firebase se valida que ambos campos no estén vacíos.

### 2. Pantalla de Registro (`RegistroActivity.kt`)

Si el usuario no tiene cuenta, desde el login puede navegar a la pantalla de registro. Esta vista está implementada con **Views/XML** y permite:

- Ingresar correo y contraseña
- Seleccionar el tipo de cuenta: **Conductor** o **Administrador**
- Crear la cuenta en Firebase

El método principal es:

\```kotlin
auth.createUserWithEmailAndPassword(email, pass)
    .addOnCompleteListener(this) { task ->
        if (task.isSuccessful) {
            Toast.makeText(this, "Registro exitoso", Toast.LENGTH_SHORT).show()
            startActivity(Intent(this, MapaActivity::class.java))
            finish()
        } else {
            Toast.makeText(this, "Error: ${task.exception?.message}", Toast.LENGTH_LONG).show()
        }
    }
\```

### 3. Selección de rol en registro

Durante el registro, el usuario elige entre Conductor o Administrador mediante dos botones que cambian su estilo visual al seleccionarse (`bg_tipo_seleccionado` vs `bg_tipo_normal`). Si selecciona Administrador, se navega a `RegistroAdminActivity` para capturar los datos adicionales del administrador del parqueadero.

## Validaciones implementadas

| Validación | Implementación |
|---|---|
| Campos no vacíos | Verificación local con `isNotEmpty()` antes de llamar a Firebase |
| Limpieza de espacios | `trim()` en email y contraseña |
| Formato de email | Delegada a Firebase Auth |
| Longitud mínima de contraseña | Delegada a Firebase Auth (6 caracteres) |
| Correo duplicado | Manejada en el `addOnCompleteListener` con mensaje de error |
| Credenciales incorrectas | Manejada en el `addOnCompleteListener` con mensaje de error |

## Manejo de errores

Todos los posibles errores devueltos por Firebase se muestran al usuario mediante un `Toast`, exponiendo el mensaje de la excepción capturada en `task.exception?.message`. Esto da retroalimentación inmediata sobre problemas como:

- "The email address is badly formatted"
- "The password is invalid or the user does not have a password"
- "The email address is already in use by another account"
- "There is no user record corresponding to this identifier"

## Archivos relacionados

- `MainActivity.kt` — Pantalla de Login
- `ui/theme/RegistroActivity.kt` — Pantalla de Registro
- `RegistroAdminActivity.kt` — Pantalla específica para registro de administradores
- `AndroidManifest.xml` — Declaración de actividades
- `google-services.json` — Configuración del proyecto Firebase