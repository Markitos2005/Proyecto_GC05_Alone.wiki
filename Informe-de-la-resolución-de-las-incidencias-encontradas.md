<html>
<body>
<!--StartFragment--><h1><span>Práctica 4 — Análisis de calidad con SonarCloud</span></h1><p><strong><span>Alumno:</span></strong><span> Marcos Escribano Latorre</span><br><strong><span>Grupo:</span></strong><span> GC05</span><br><strong><span>Asignatura:</span></strong><span> Gestión de Proyectos Software</span><br><strong><span>Proyecto:</span></strong><span> Lost&amp;Found UEx</span><br><strong><span>Componente:</span></strong><span> C4 — Hallazgos: cliente</span></p><h2><span>1. Objetivo</span></h2><p><span>El objetivo de esta práctica es analizar y mejorar la calidad del código mediante SonarCloud, utilizando GitHub Actions para automatizar los análisis.</span></p><p><span>Se deben detectar y corregir al menos cinco incidencias y comprobar la evolución de la calidad del proyecto.</span></p><h2><span>2. Configuración</span></h2><p><span>Se ha utilizado un repositorio individual público, conectado con SonarCloud mediante GitHub Actions.</span></p><ul><li><p><strong><span>Repositorio GitHub:</span></strong><span> </span><a href="https://github.com/Markitos2005/Proyecto_GC05_Alone"><span>https://github.com/Markitos2005/Proyecto_GC05_Alone</span></a></p></li><li><p><strong><span>Proyecto SonarCloud:</span></strong><span> </span><a href="https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone"><span>https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone</span></a></p></li><li><p><strong><span>Workflow:</span></strong><span> </span><code><span>.github/workflows/sonar.yml</span></code></p></li><li><p><strong><span>Configuración:</span></strong><span> </span><code><span>sonar-project.properties</span></code></p></li></ul><p><span>El análisis se ha limitado a los archivos asignados del componente C4.</span></p><h2><span>3. Análisis inicial</span></h2><p><span>En el primer análisis del alcance definitivo, SonarCloud detectó </span><strong><span>5 incidencias de fiabilidad</span></strong><span> en el archivo </span><code><span>client/src/SearchFindingsPage.jsx</span></code><span>.</span></p><p><span>Todas pertenecían a la regla </span><code><span>javascript:S9383</span></code><span>, relacionada con la gestión de promesas asíncronas en JavaScript.</span></p>



### Estado inicial: 5 incidencias

![Estado inicial](https://github.com/user-attachments/assets/13ee2448-0c6f-4c2a-b292-cb2787f358c7)

### Pull Requests fusionadas

![Cinco PR fusionadas](https://github.com/user-attachments/assets/f37a3d4a-df3c-42c8-8401-6f9f260aaa48)

### Estado final: 0 incidencias

![Estado final](https://github.com/user-attachments/assets/2d47c1bd-acbf-49f9-b47f-97f2448c6a7f)

### Evolución de la calidad

![Activity de SonarCloud](https://github.com/user-attachments/assets/714e8d93-4212-4b7f-96bc-5ea7eaaa3ef5)
<img width="1762" height="852" alt="Activity" src="https://github.com/user-attachments/assets/714e8d93-4212-4b7f-96bc-5ea7eaaa3ef5" />
<img width="788" height="723" alt="Fusion-PR" src="https://github.com/user-attachments/assets/f37a3d4a-df3c-42c8-8401-6f9f260aaa48" />
<img width="1762" height="833" alt="Incidencias-5" src="https://github.com/user-attachments/assets/13ee2448-0c6f-4c2a-b292-cb2787f358c7" />
<img width="1776" height="777" alt="Sonar-0-Incidencias" src="https://github.com/user-attachments/assets/2d47c1bd-acbf-49f9-b47f-97f2448c6a7f" />


Indicador | Resultado inicial
-- | --
Incidencias abiertas | 5
Seguridad | 0 incidencias
Quality Gate | Passed

<p><span>La solución consistió en utilizar el operador </span><code><span>void</span></code><span> en llamadas a funciones asíncronas que ya gestionaban internamente sus errores mediante </span><code><span>try/catch</span></code><span>.</span></p><p><span>Por ejemplo:</span></p><pre><code><span>// Antes
loadResults(filters, 1);

// Después
void loadResults(filters, 1);</span></code></pre><p><span>Las cinco Pull Requests fueron fusionadas en la rama </span><code><span>main</span></code><span>.</span></p><h2><span>5. Resultados y evolución</span></h2><p><span>Después de las correcciones, GitHub Actions ejecutó nuevos análisis de SonarCloud.</span></p><p><span>La pestaña </span><strong><span>Activity</span></strong><span> muestra una evolución descendente del número de incidencias, permitiendo comprobar la mejora de la calidad del componente.</span></p><ul><li><p><a href="https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone"><span>Ver resultados de SonarCloud</span></a></p></li><li><p><a href="https://sonarcloud.io/project/activity?id=Markitos2005_Proyecto_GC05_Alone"><span>Ver evolución en Activity</span></a></p></li></ul><h2><span>6. Conclusión</span></h2><p><span>La práctica ha permitido detectar y corregir cinco problemas de calidad relacionados con la gestión de promesas asíncronas en JavaScript.</span></p><p><span>Se ha utilizado GitHub Actions para automatizar los análisis y Pull Requests para documentar cada corrección, siguiendo el proceso de desarrollo de la asignatura.</span></p><!--EndFragment-->
</body>
</html># Práctica 4 — Análisis de calidad con SonarCloud

**Alumno:** Marcos Escribano Latorre  
**Grupo:** GC05  
**Asignatura:** Gestión de Proyectos Software  
**Proyecto:** Lost&Found UEx  
**Componente:** C4 — Hallazgos: cliente

## 1. Objetivo

El objetivo de esta práctica es analizar y mejorar la calidad del código mediante SonarCloud, utilizando GitHub Actions para automatizar los análisis.

Se deben detectar y corregir al menos cinco incidencias y comprobar la evolución de la calidad del proyecto.

## 2. Configuración

Se ha utilizado un repositorio individual público, conectado con SonarCloud mediante GitHub Actions.

- **Repositorio GitHub:** https://github.com/Markitos2005/Proyecto_GC05_Alone
- **Proyecto SonarCloud:** https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone
- **Workflow:** `.github/workflows/sonar.yml`
- **Configuración:** `sonar-project.properties`

El análisis se ha limitado a los archivos asignados del componente C4.

## 3. Análisis inicial

En el primer análisis del alcance definitivo, SonarCloud detectó **5 incidencias de fiabilidad** en el archivo `client/src/SearchFindingsPage.jsx`.

Todas pertenecían a la regla `javascript:S9383`, relacionada con la gestión de promesas asíncronas en JavaScript.

| Indicador | Resultado inicial |
|---|---|
| Incidencias abiertas | 5 |
| Seguridad | 0 incidencias |
| Quality Gate | Passed |

## 4. Corrección de incidencias

Se corrigieron las cinco incidencias mediante ramas independientes, commits y Pull Requests hacia `main`.

| Incidencia | Función corregida | Pull Request |
|---|---|---|
| 1 | `loadOptions()` | [[PR #1](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/1)](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/1) |
| 2 | Búsqueda inicial con `loadResults()` | [[PR #2](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/2)](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/2) |
| 3 | `handleSearch()` | [[PR #3](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/3)](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/3) |
| 4 | `handleClear()` | [[PR #4](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/4)](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/4) |
| 5 | `handlePageChange()` | [[PR #5](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/5)](https://github.com/Markitos2005/Proyecto_GC05_Alone/pull/5) |

La solución consistió en utilizar el operador `void` en llamadas a funciones asíncronas que ya gestionaban internamente sus errores mediante `try/catch`.

Por ejemplo:

```javascript
// Antes
loadResults(filters, 1);

// Después
void loadResults(filters, 1);
```

Las cinco Pull Requests fueron fusionadas en la rama `main`.

## 5. Resultados y evolución

Después de las correcciones, GitHub Actions ejecutó nuevos análisis de SonarCloud.

La pestaña **Activity** muestra una evolución descendente del número de incidencias, permitiendo comprobar la mejora de la calidad del componente.

- [[Ver resultados de SonarCloud](https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone)](https://sonarcloud.io/project/overview?id=Markitos2005_Proyecto_GC05_Alone)
- [[Ver evolución en Activity](https://sonarcloud.io/project/activity?id=Markitos2005_Proyecto_GC05_Alone)](https://sonarcloud.io/project/activity?id=Markitos2005_Proyecto_GC05_Alone)

## 6. Conclusión

La práctica ha permitido detectar y corregir cinco problemas de calidad relacionados con la gestión de promesas asíncronas en JavaScript.

Se ha utilizado GitHub Actions para automatizar los análisis y Pull Requests para documentar cada corrección, siguiendo el proceso de desarrollo de la asignatura.