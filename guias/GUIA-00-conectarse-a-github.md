# Guía 00 · Conectarse a GitHub y a los repos de Nous

Para **todos los integrantes**. Se hace una vez por computador (y otra vez si cambias de PC).
Tiempo: 15 minutos.

Al terminar podrás clonar los repos privados de `nous-edu`, hacer `push` con **tu** usuario y usar tu
asistente de IA sobre el código.

> **PC compartido (salas de Riwi):** sigue también el paso 7 al terminar el día. Si no, la siguiente
> persona trabajará con tu cuenta, o tú con la suya (por eso aparece el error **403**).

---

## Paso 1: aceptar la invitación y activar 2FA

1. Entra a https://github.com/nous-edu. Si ves un aviso de invitación, pulsa **Join**.
2. Activa la verificación en dos pasos en https://github.com/settings/security → **Enable two-factor authentication**
   (con una app como Google Authenticator o Microsoft Authenticator). GitHub la exige y sin ella pierdes acceso.

## Paso 2: instalar Git y GitHub CLI

| Sistema | Comandos |
|---|---|
| **Ubuntu / Linux** | `sudo apt update && sudo apt install -y git gh` |
| **Windows** | Instala [Git for Windows](https://git-scm.com/download/win) y luego, en PowerShell: `winget install --id GitHub.cli` |
| **macOS** | `brew install git gh` |

En Windows, usa **Git Bash** para todos los comandos de esta guía.

Comprueba:
```bash
git --version
gh --version
```

> Si `apt` no tiene `gh`, sigue las instrucciones de https://cli.github.com.

## Paso 3: cerrar cualquier sesión que no sea la tuya

```bash
gh auth status
```

- Si dice **"You are not logged into any GitHub hosts"**: sigue al paso 4.
- Si aparece **otro usuario** que no eres tú: ciérralo.
  ```bash
  gh auth logout -h github.com
  ```

## Paso 4: iniciar sesión con tu cuenta

```bash
gh auth login -h github.com -s repo,workflow,read:org
```

Responde así:

| Pregunta | Respuesta |
|---|---|
| *What is your preferred protocol for Git operations?* | **HTTPS** |
| *Authenticate Git with your GitHub credentials?* | **Yes** |
| *How would you like to authenticate GitHub CLI?* | **Login with a web browser** |

1. Copia el código de 8 caracteres (por ejemplo `ABCD-1234`) y presiona **Enter**.
2. En el navegador, revisa que arriba a la derecha esté **tu** foto. Si es la de otra persona, cierra su sesión de GitHub en el navegador primero.
3. Pega el código y pulsa **Authorize github**.
4. Vuelve a la terminal y **espera** hasta ver:
   ```
   ✓ Logged in as <tu-usuario>
   ```

Luego conecta Git con esa sesión:
```bash
gh auth setup-git
```

## Paso 5: clonar los repos

Todos en una misma carpeta, uno al lado del otro (Docker Compose lo necesita así):

```bash
mkdir -p ~/nous && cd ~/nous
for r in nous-docs nous-infra nous-api-core nous-web nous-notifications nous-recommender; do
  gh repo clone nous-edu/$r -- -b develop
done
```

Queda así:
```
nous/
├── nous-docs/   nous-infra/   nous-api-core/
└── nous-web/    nous-notifications/   nous-recommender/
```

## Paso 6: poner tu nombre en los commits

Los commits llevan el nombre y correo que tenga configurado Git. En un PC compartido, configúralo
**dentro de cada repo** (sin `--global`), para no firmar con el nombre de otra persona:

```bash
cd ~/nous
for r in nous-*; do
  git -C $r config user.name  "tu-usuario-de-github"
  git -C $r config user.email "tu-correo-de-github@ejemplo.com"
done
```

> Usa el mismo correo de tu cuenta de GitHub (o el `...@users.noreply.github.com` que aparece en
> https://github.com/settings/emails) para que los commits salgan con tu foto.

### Comprobar que todo quedó bien

```bash
cd ~/nous/nous-api-core
gh auth status              # "Logged in to github.com account <tu-usuario>"
git config user.name        # tu usuario
git ls-remote origin -h     # lista las ramas sin pedir contraseña ni dar 403
```

Si los tres funcionan, ya estás conectado. Sigue con [08-entorno-local.md](../08-entorno-local.md) para levantar la base de datos.

---

## Conectar tu asistente de IA

Primero lee el `AGENTS.md` de cada repo: son las reglas que la IA debe seguir. La mayoría de las herramientas lo leen solas.

| Herramienta | Cómo se conecta |
|---|---|
| **Claude Code** (terminal o VS Code) | Abre la terminal **dentro de la carpeta del repo** (`cd ~/nous/nous-api-core`) y ejecuta `claude`. Usa la sesión de `gh` y de Git de los pasos 4 y 6, y lee `CLAUDE.md` y `AGENTS.md` solo |
| **GitHub Copilot** (VS Code / JetBrains) | En VS Code: icono de cuenta (abajo a la izquierda) → **Sign in with GitHub** → tu cuenta. Abre la carpeta del repo con *File → Open Folder* |
| **Cursor / Windsurf / otros** | Abre la carpeta del repo clonado. Si la herramienta pide "Connect GitHub", autoriza con **tu** cuenta y, si aparece `nous-edu`, pulsa **Grant** o **Request** |
| **Herramientas que piden un token** (MCP de GitHub, Codex, scripts) | Crea un *fine-grained token* en https://github.com/settings/personal-access-tokens/new con **Resource owner: nous-edu**, solo los repos `nous-*` y permisos *Contents*, *Issues* y *Pull requests* en *Read and write*. Queda **pendiente** hasta que el líder (LP) lo apruebe: avisa en el canal |

**Nunca** pegues tu token en el chat de una IA, en el código ni en un commit.

---

## Paso 7: al terminar el día en un PC compartido

```bash
gh auth logout -h github.com
```

Y cierra tu sesión de GitHub en el navegador. Al día siguiente repites solo el paso 4 y `gh auth setup-git`.

---

## Problemas comunes

| Mensaje | Causa | Solución |
|---|---|---|
| `Permission to nous-edu/<repo>.git denied to OTRO-USUARIO` (403) | El PC tiene guardada la cuenta de otra persona | Pasos 3, 4 y 6 |
| `Repository not found` al clonar | No aceptaste la invitación o estás con otra cuenta | Paso 1 y `gh auth status` |
| `could not read Username for 'https://github.com'` | Falta conectar Git con `gh` | `gh auth setup-git` |
| `Resource not accessible by personal access token` | Tu token fino está pendiente de aprobación | Avisa a LP para que lo apruebe |
| `organization has enabled OAuth App access restrictions` | La app de IA necesita aprobación de la organización | En la app pulsa **Request access** y avisa a LP |
| Los commits salen con el nombre de otra persona | `user.name` / `user.email` de otro | Paso 6 |
| `gh: command not found` | No está instalado o no está en el PATH | Paso 2; cierra y abre la terminal |

Si nada de esto lo resuelve, manda en el canal una **captura del mensaje completo** y la salida de `gh auth status`.
