<div align="center">

# Josué Cocoma

**Estudiante de Ingeniería de Sistemas · Tecnólogo ADSI · Bases de datos**

[![Portafolio](https://img.shields.io/badge/Portafolio-josuedacota.github.io-4fd1a5?style=for-the-badge&logo=githubpages&logoColor=white)](https://josuedacota.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-josue--cocoma-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/josue-cocoma)
[![Correo](https://img.shields.io/badge/Correo-jdcocoma@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jdcocoma@gmail.com)

</div>

```sql
-- Hola! Esta es mi presentación, en el idioma que más uso.
SELECT nombre, rol, enfoque, ubicacion
FROM   personas
WHERE  usuario = 'josuedacota';
```

| nombre | rol | enfoque | ubicacion |
|:--|:--|:--|:--|
| Josué Cocoma | Estudiante de Ingeniería de Sistemas · Tecnólogo ADSI | Bases de datos (SQL · PostgreSQL) | Valle del Cauca, Colombia 🇨🇴 |

<sub>(1 fila)</sub>

<br>

## Mi stack

```sql
SELECT categoria, herramientas FROM habilidades ORDER BY uso DESC;
```

<table>
  <tr>
    <td><b>Bases de datos</b></td>
    <td>
      <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/pgAdmin-2F6792?style=flat-square&logo=postgresql&logoColor=white" alt="pgAdmin">
      <img src="https://img.shields.io/badge/JDBC-5382A1?style=flat-square&logo=openjdk&logoColor=white" alt="JDBC">
      <br><sub>diseño de BD · transacciones · migraciones</sub>
    </td>
  </tr>
  <tr>
    <td><b>Desarrollo</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
      <img src="https://img.shields.io/badge/Servlets_y_JSP-007396?style=flat-square&logo=jakartaee&logoColor=white" alt="Servlets y JSP">
      <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven">
      <img src="https://img.shields.io/badge/Tomcat-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black" alt="Tomcat">
      <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
      <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS">
    </td>
  </tr>
  <tr>
    <td><b>Contenedores y versiones</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
      <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
      <img src="https://img.shields.io/badge/WSL2-0078D6?style=flat-square&logo=linux&logoColor=white" alt="WSL2">
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
      <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
    </td>
  </tr>
  <tr>
    <td><b>Aprendiendo</b></td>
    <td>
      <img src="https://img.shields.io/badge/Linux-555555?style=flat-square&logo=linux&logoColor=white" alt="Linux">
      <img src="https://img.shields.io/badge/Python-555555?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Node.js-555555?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
      <img src="https://img.shields.io/badge/Racket-555555?style=flat-square&logo=racket&logoColor=white" alt="Racket">
    </td>
  </tr>
</table>

<br>

## Proyectos

```sql
SELECT * FROM proyectos ORDER BY relevancia DESC LIMIT 4;
```

<table>
  <tr>
    <th align="left">Proyecto</th>
    <th align="left">Lo que aprendí</th>
    <th align="left">Stack</th>
  </tr>
  <tr>
    <td><a href="https://github.com/josuedacota/natural-center-botica-web"><b>natural-center-botica-web</b></a></td>
    <td>Diseñar una base de datos real y descontar inventario en <b>una sola transacción</b> para no vender lo que no hay. Proyecto en equipo de 5.</td>
    <td><code>Java</code> <code>JSP</code> <code>PostgreSQL</code> <code>Tomcat</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/josuedacota/docker-wsl2-environment"><b>docker-wsl2-environment</b></a></td>
    <td>Orquestar 5 servicios y dejar PostgreSQL aislado en una red interna, con datos persistentes.</td>
    <td><code>Docker</code> <code>PostgreSQL</code> <code>Node.js</code> <code>Nginx</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/josuedacota/laboratorio-de-microservicios-bajo-estr-s-con-Docker-y-Next.js"><b>laboratorio bajo estrés</b></a></td>
    <td>Ver cómo se comporta Linux cuando el servidor y la base de datos están al límite (Sistemas Operativos).</td>
    <td><code>Docker</code> <code>Next.js</code> <code>PostgreSQL</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/josuedacota/flp-2026-2-proyecto-txlang-uv"><b>flp-2026-2-proyecto-txlang-uv</b></a></td>
    <td>Construir un intérprete con bloques transaccionales y chequeo de tipos, hecho en pareja.</td>
    <td><code>Racket</code></td>
  </tr>
</table>

<br>

## Contacto

```sql
INSERT INTO contactos (medio, enlace) VALUES
  ('portafolio', 'josuedacota.github.io'),
  ('linkedin',   'linkedin.com/in/josue-cocoma'),
  ('correo',     'jdcocoma@gmail.com');
-- INSERT 0 3 ✅  ¿Hablamos?
```

<div align="center">
<sub>Valle del Cauca, Colombia · UTC-5 · Español nativo · Inglés intermedio</sub>
</div>
