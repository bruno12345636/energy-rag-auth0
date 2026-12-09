<<<<<<< HEAD
# Energy RAG Assistant + Auth0 (versión sencilla)

El RAG original con inicio de sesión OIDC. Todos los usuarios autenticados pueden subir PDF, procesarlos y conversar con el asistente. Los PDF subidos, el índice FAISS y el historial son propios de la sesión; no hay una biblioteca documental compartida. No hay roles, RBAC, Actions ni API de gestión de Auth0.

## 1. Auth0

Crea un tenant en https://auth0.com/ y una aplicación de tipo **Regular Web Applications** (Applications > Applications > Create Application). En Settings configura:

- Allowed Callback URLs: `http://localhost:8501/oauth2callback`
- Allowed Logout URLs: `http://localhost:8501`

Guarda los cambios. Comprueba que una conexión de base de datos de usuarios esté habilitada para esta aplicación. Puedes permitir el registro desde Universal Login o crear un usuario de prueba en User Management > Users. Cualquier cuenta que pueda autenticarse en esta aplicación tendrá acceso, sin asignar roles. Usa un tenant de desarrollo; si reutilizas el anterior, no necesitas la Action de roles (puedes desasociarla del flujo si ya no la usas en otras aplicaciones).

## 2. Configurar Streamlit

Copia `.streamlit/secrets.toml.example` a `.streamlit/secrets.toml`. Sustituye Client ID, Client Secret y Domain por los de Auth0 (Settings). Para el cookie_secret genera un valor con:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

No compartas ni subas secrets.toml al repositorio. Usa siempre localhost:8501, no alternes con 127.0.0.1. Si cambias el puerto debes cambiar también las URLs. Se utiliza prompt=login para solicitar autenticación al proveedor cuando se pulsa iniciar sesión.

## 3. Ejecutar

Desde la carpeta del proyecto, en PowerShell (Windows):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
ollama pull llama3.2:3b
python -m streamlit run app.py
```

Si ya tienes el entorno original, basta con instalar `python -m pip install "streamlit[auth]==1.64.0"` en él. Ollama debe estar instalado y ejecutándose. El modelo de embeddings se descarga la primera vez si no está en caché. Accede a http://localhost:8501.

## 4. Probar

Antes de iniciar sesión no debe aparecer la subida de archivos. Inicia sesión con un usuario sin roles: debe poder subir PDF y consultar el RAG. Cierra sesión, entra con otro usuario y comprueba que no ve los archivos, índice o historial anteriores. Repite con un PDF con texto extraíble. Todos los usuarios tienen las mismas funcionalidades, no comparten sus documentos subidos.

## 5. Alcance

Streamlit gestiona el protocolo OIDC, `st.login()` inicia el flujo y `st.user` ofrece los datos de identidad. `st.stop()` impide ejecutar el RAG si no hay sesión válida. `st.logout()` cierra la sesión de la aplicación; el cierre de sesión en el proveedor y otras pestañas depende del proveedor/Streamlit. La caducidad se comprueba al ejecutar el script. Se mantiene la CLI `main.py` original para uso local, fuera de Auth0. No es un despliegue de producción. No se incluyen credenciales, entorno virtual ni modelos descargados.

Documentación: https://docs.streamlit.io/develop/concepts/connections/authentication
=======
# energy-rag-assistant-with-Auth0
>>>>>>> 3b7769dacb0253ccd650d3bd7383995e2c3f5307
