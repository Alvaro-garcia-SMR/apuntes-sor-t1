- **Alumno:** Alvaro Garcia
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase 16c
- **Fecha de inicio:** 11/12/2026
- **Fecha de entrega:** 11/12/2026

---

## 🎯 Qué se pedía

Poner permisos NTFS por usuario en `C:\Compartida` (`W11-SRV`) aplicando el mínimo privilegio: `juan` y `pedro` en **Modificar**, `maria` en **Lectura y ejecución**, y `ana` **fuera**. Probarlo con **Acceso efectivo** y en la unidad `S:` desde `W11-CLI`.
## ⌨️ Comandos y pasos importantes

- `compmgmt.msc` — Abre Administración de equipos elevado. 
- `icacls C:\Compartida ` — Corta la herencia y quita lo heredado de `C:\`. 
- `icacls C:\Compartida` — Quita los grupos generales. 
- `net view \\W11-SRV` — Muestra los recursos compartidos visibles en el servidor.

## 🛠️ Qué he hecho

Abrí `compmgmt.msc` como administrador en `W11-SRV`, revisé el acceso efectivo previo de `maria` y `ana`, corté la herencia convirtiendo permisos a explícitos, quité los grupos generales y dejé *Administradores* y *SYSTEM* con Control total, `juan` y `pedro` con Modificar, `maria` con Lectura y ejecución y `ana` sin fila. Comprobé el acceso efectivo nuevo, probé cada usuario en `S:` desde `W11-CLI` (cerrando sesión entre ellos), revisé en el servidor desde el Explorador y creé la instantánea.

## 🚩 Qué me ha fallado y cómo lo he resuelto

Se me ha bugeado un usuario que era ana y lo he solucionado borrando ese usuario y volviendolo a crear en "compmgmt.msc".

## 🤔 Respuestas a las preguntas

1. **Cortar la herencia a `maria`:** Convertir lo heredado en explícito mantiene la misma lista; seguía entrando por los grupos hasta quitarlos.
2. **Recurso compartido y `juan`:** En red gana la restricción más alta. Si el recurso compartido pasa a "Todos: leer", `juan` tampoco podrá crear ni borrar por red.
3. **Que `ana` ni sepa que existe:** Carpeta de nóminas o despidos; ver que existe ya filtra información sensible.
4. **Tres becarios más:** Crear un grupo con Lectura y ejecución y meterlos ahí en vez de añadir filas sueltas.
5. **Predicción vs. resultado:** Todo coincidió; lo más sutil era que `ana` sí ve `Compartida` en `\\W11-SRV` por el permiso del recurso compartido, pero falla al entrar.
6. **Administradores* y *SYSTEM:** SYSTEM es necesario para tareas del sistema y copias; *Administradores* evita que el equipo quede bloqueado sin gestión.
7. **Explorador vs. Administración de equipos:** El Explorador va sin elevar por UAC y `b1w11srv` ya no está en la lista; `compmgmt.msc` abre elevado y usa los permisos de Administradores.

| Usuario | Ver que existe `Compartida` | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| :------ | :-------------------------: | :--------------: | :-------------: | :--------------: | :---------------: |
| juan    |             Si              |        SI        |       SI        |        SI        |        SI         |
| pedro   |             SI              |        SI        |       SI        |        SI        |        SI         |
| maria   |             SI              |        SI        |       SI        |        NO        |        NO         |
| ana     |             SI              |        NO        |       NO        |        NO        |        NO         |
Vocabulario
- **ACL**: Es como la lista de invitados en la puerta de una carpeta en NTFS donde se indica quién entra y qué puede hacer. *Ejemplo:* en `C:\Compartida`, la ACL deja a `juan` y `pedro` en *Modificar*, a `maria` en *Lectura y ejecución* y deja fuera a `ana`.
- **Herencia**: Es cuando una carpeta o archivo recibe automáticamente los permisos de la carpeta que está por encima. *Ejemplo:* `C:\Compartida` empezó heredando permisos de `C:\`, y luego los archivos de dentro (como `pedro_2.txt`) heredaron los nuevos permisos de `Compartida`.
- **Principio de mínimo privilegio**: Consiste en darle a cada usuario solo los permisos justos que necesita para hacer su trabajo, ni más ni menos. *Ejemplo:* `maria` solo necesita leer documentos, así que se queda en *Lectura y ejecución* sin poder crear ni borrar archivos.
- **Acceso efectivo:** Es lo que un usuario puede hacer realmente al final tras sumar todas las reglas que le afectan (permisos propios, grupos, herencia y la regla más restrictiva). *Ejemplo:* antes del cambio, el acceso efectivo mostraba que `maria` podía crear y borrar; tras quitar el grupo y ajustar NTFS, pasaba a tenerlo bloqueado.
- **Ventana elevada:** Es una ventana o programa que se abre con privilegios reales de administrador después de pasar por el aviso del UAC. *Ejemplo:* abrir `compmgmt.msc` como administrador para cambiar los permisos de `Compartida` sin que el Explorador normal se quede a medias o te bloquee.
## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/f9zUyXzzdEE
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

Ninguna duda que repasar