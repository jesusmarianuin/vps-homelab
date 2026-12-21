# Cómo trabajo en este repositorio

Este repositorio es personal y privado: no acepta contribuciones externas. Este documento recoge cómo trabajo con Git, para hacerlo siempre igual.

La forma de trabajar con el contenido (repositorios de referencia, pasos, código) está en [CLAUDE.md](CLAUDE.md).

## Ramas

### Rama de trabajo (la habitual)

Muchas veces no está claro qué contendrá la rama hasta terminar. Por eso lo normal es crear una rama de trabajo en curso (WIP, *work in progress*) con la fecha:

```bash
git checkout -b wip/<usuario>/$(date +%Y%m%d)-short-description
```

Por ejemplo: `wip/jesus/20261222-initial-docs`.

### Ramas con un objetivo concreto

Cuando el trabajo está bien acotado, se sigue [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow), inspirado en [un modelo de ramas de Git exitoso](https://nvie.com/posts/a-successful-git-branching-model/):

- `feature/`: algo nuevo. Ejemplo: `feature/install-bunkerweb`.
- `bugfix/`: corregir un error. Ejemplo: `bugfix/review-inconsistent-steps`.
- `docs/`: documentación del propio repositorio. Ejemplo: `docs/update-readme`.
- `experiment/`: probar ideas que quizá no se queden. Ejemplo: `experiment/test-crowdsec`.

Los pasos de instalación y mantenimiento cuentan como `feature`, no como `docs`.

Los nombres de rama van en inglés, en minúsculas y con las palabras separadas por `-`.

## Commits

Se usa [Conventional Commits](https://www.conventionalcommits.org/), con los mensajes en inglés. `init` y `security` son extensiones propias.

- `init`: arranque del proyecto o de un módulo, solo estructura. Ejemplo: `init: initialize project with base structure`.
- `feat`: algo nuevo, también pasos o instrucciones. Ejemplo: `feat: add bunkerweb installation step`.
- `fix`: corregir un error. Ejemplo: `fix: correct ssh key path in initial setup`.
- `refactor`: reorganizar sin cambiar lo que hace. Ejemplo: `refactor: split install guide into steps`.
- `security`: cambios de seguridad. Ejemplo: `security: allow outgoing smtp port in hardening`.
- `docs`: documentación del repositorio, no del contenido. Ejemplo: `docs: update readme index`.
- `style`: formato, sin cambiar contenido. Ejemplo: `style: fix markdown lint warnings`.
- `test`: pruebas. Ejemplo: `test: add check for alert script`.
- `ci`: automatización en GitHub. Ejemplo: `ci: add markdown lint workflow`.
- `chore`: tareas menores. Ejemplo: `chore: add words to spell checker`.
- `revert`: deshacer un commit anterior. Ejemplo: `revert: revert commit 1234abcd`.

Reglas:

- Descripción en imperativo: "add", no "added" ni "adds".
- Asunto de 72 caracteres como máximo.
- Si hay cuerpo, separarlo del asunto con una línea en blanco.

### Corregir el último commit

Para cambiar el último commit, por ejemplo para añadir un archivo olvidado o cambiar el mensaje:

```bash
git commit --amend -m "New message"
```

Sin `-m "New message"` se mantiene el mensaje.

Si ya estaba subido, hay que subirlo forzando:

```bash
git push origin <rama> --force-with-lease
```

`--force-with-lease` es más seguro que `--force`: no sobrescribe el remoto si alguien lo ha cambiado mientras tanto.

## Mantener la rama al día

Traer de vez en cuando los cambios de `main` con `rebase`, para que el historial quede lineal:

```bash
git fetch origin main
git rebase origin/main
```

Si hay conflictos, resolverlos y continuar:

```bash
git add <archivo>
git rebase --continue
```

Antes de subir la rama, revisar sus commits para juntar los pequeños y aclarar los mensajes:

```bash
git rebase -i origin/main
```

Si la rama ya estaba subida, el `rebase` cambia su historial y hay que subirla con `--force-with-lease`.

## Submódulos de knowledge-base

Los repositorios de referencia de `knowledge-base/` son submódulos de Git.

Descargarlos después de clonar este repositorio:

```bash
git submodule update --init
```

Actualizarlos a su última versión:

```bash
git submodule update --remote
```

Actualizarlos cambia este repositorio: hay que hacer commit, por ejemplo `chore: update knowledge-base submodules`.

## Herramientas

Con [VS Code](https://code.visualstudio.com/) y estas extensiones:

- [GitHub Pull Requests](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github): crear y revisar pull requests sin salir del editor.
- [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint): detectar errores de formato en Markdown.
- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) y su diccionario en español: corregir la ortografía. Las palabras propias del proyecto están en [cspell.json](cspell.json).

La configuración del editor está en [.vscode/settings.json](.vscode/settings.json). Hace que el asistente de IA de control de código fuente proponga los mensajes de commit con Conventional Commits.
