# Gráficas del perfil / Profile graphics

El [script de Python](profile.py) consulta la API GraphQL de GitHub. El total de commits incluye repositorios públicos y privados propios, excepto forks. Se filtran bots conocidos y tareas automáticas recurrentes. Los demás datos son públicos. Las barras de lenguaje cuentan repositorios según su lenguaje principal. Otros incluye los que no tienen lenguaje asignado. Cada gráfica compara los commits de los últimos 90 días en la rama predeterminada de los proyectos indicados. La versión corresponde al último lanzamiento en GitHub.

GitHub Actions publica las gráficas a diario en la rama `profile-graphics`. Si falla la consulta, se conserva la última versión. Para generar las imágenes localmente, necesitas acceso a la variable de conteos del repositorio. Inicia sesión con GitHub CLI y ejecuta los comandos siguientes desde la raíz del repositorio.

Python combina las ilustraciones animadas del repositorio con las tablas de datos de GitHub. Si activas la opción de reducir el movimiento, las gráficas siguen visibles sin animación. Las grabaciones de las demos se reproducen por separado.

Python combines the repository’s animated SVG illustrations with the live project tables. Motion is decorative. Counts and bar lengths stay fixed between refreshes. With reduced motion enabled, the generated illustrations and charts remain visible as still images. Recorded demos are embedded from GitHub separately and retain their original playback behavior.

[The Python renderer](profile.py) reads GitHub GraphQL through the authenticated GitHub CLI. It uses only the Python standard library. From the repository root, run the offline tests and then render with live data.

```sh
python3 -B scripts/test_profile.py
PROFILE_COMMITS_90D="$(gh variable get PROFILE_COMMITS_90D)" python3 scripts/profile.py
```

Repository, star, fork and language totals cover owned public repositories excluding forks, including the profile repository. Language segments count repositories by primary language. Other includes unclassified projects and languages outside the top three. Stars and forks are current totals. The overview commit total includes all contributors on the default branches of owned public and private repositories, excluding forks, over the 90 days ending at the snapshot time in UTC.

A separate daily job filters known bot identities and recurring automation such as heartbeats, snapshots and generated QA reports, including jobs that use a contributor’s account. A new job without a recognizable signature can still count. The same filter applies to each public project. The repository variable `PROFILE_COMMITS_90D` carries the owner, UTC timestamp, combined total and public counts keyed by public repository ID. Private credentials and private repository details stay outside this workflow. Missing, invalid or expired data (over 48 hours old) stops publication and preserves the previous graphics. Local live rendering requires access to the variable. Offline tests use fixtures.

Project charts use the public repositories listed in `PANELS`, including related projects from other owners. Bars compare commit counts within each chart. Release labels use GitHub's latest release tag, with a dash for no release. Long names and tags are shortened. Open the repository links in the profile for full details.

[GitHub Actions](../.github/workflows/profile.yml) refreshes the images daily, on relevant changes to main and on manual dispatch from main. The workflow uses the built-in token. It publishes the contents of `generated/` to the separate [profile-graphics branch](https://github.com/creandotumatrix-labs/.github/tree/profile-graphics) in one commit. It skips identical output. API or rendering failures leave the previous snapshot in place. If a featured project is renamed or becomes private, update `PANELS` and the profile together. GitHub may cache images after a refresh.
