```sql
-- Hola 👋 Esta es mi presentación, en el idioma que más uso.
SELECT nombre, rol, enfoque, ubicacion
FROM   personas
WHERE  usuario = 'josuedacota';
```

| nombre | rol | enfoque | ubicacion |
|---|---|---|---|
| Josué Cocoma | Estudiante de Ingeniería de Sistemas · Tecnólogo ADSI | Bases de datos (SQL · PostgreSQL) | Valle del Cauca, Colombia 🇨🇴 |

<sub>(1 fila)</sub>


### 🗄️ Mi stack

```sql
SELECT categoria, herramientas FROM habilidades ORDER BY uso DESC;
```

| categoria | herramientas |
|---|---|
| **bases de datos** | SQL · PostgreSQL · diseño de BD · transacciones · migraciones · JDBC · pgAdmin |
| **desarrollo** | Java · Servlets y JSP · Maven · Tomcat · HTML · CSS |
| **contenedores y versiones** | Docker · Docker Compose · WSL2 · Git · GitHub |
| **aprendiendo** | Linux · Python · Node.js · Racket |

---

### 📂 Proyectos

```sql
SELECT * FROM proyectos ORDER BY relevancia DESC LIMIT 4;
```

| proyecto | lo que aprendí | stack |
|---|---|---|
| 🌿 [**natural-center-botica-web**](https://github.com/josuedacota/natural-center-botica-web) | Diseñar una base de datos real y descontar inventario en **una sola transacción** para no vender lo que no hay. Proyecto en equipo de 5. | Java · JSP · PostgreSQL · Tomcat |
| 🐳 [**docker-wsl2-environment**](https://github.com/josuedacota/docker-wsl2-environment) | Orquestar 5 servicios y dejar PostgreSQL aislado en una red interna, con datos persistentes. | Docker · PostgreSQL · Node.js · Nginx |
| 🔥 [**laboratorio bajo estrés**](https://github.com/josuedacota/laboratorio-de-microservicios-bajo-estr-s-con-Docker-y-Next.js) | Ver cómo se comporta Linux cuando el servidor y la base de datos están al límite (Sistemas Operativos). | Docker · Next.js · PostgreSQL |
| 🧠 [**flp-2026-2-proyecto-txlang-uv**](https://github.com/josuedacota/flp-2026-2-proyecto-txlang-uv) | Construir un intérprete con bloques transaccionales y chequeo de tipos, hecho en pareja. | Racket |


```sql
INSERT INTO contactos (medio, enlace) VALUES
  ('portafolio', 'josuedacota.github.io'),
  ('linkedin',   'linkedin.com/in/josue-cocoma'),
  ('correo',     'jdcocoma@gmail.com');
-- INSERT 0 3 ✅  ¿Hablamos?
```

🌐 [Portafolio](https://josuedacota.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/josue-cocoma) · 📧 [jdcocoma@gmail.com](mailto:jdcocoma@gmail.com)
