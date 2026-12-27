<img src="assets/cabecera.svg" width="100%" alt="Juan Sebastián Rincón Tamara, desarrollador de software junior. .NET, SQL Server y Android. Tunja, Colombia.">

Desarrollador de software junior y estudiante de Ingeniería de Sistemas en la Universidad Santo Tomás, en Tunja. Trabajo en la modernización de sistemas de gestión pública: traslado procesos de Microsoft Access a .NET y SQL Server. Por cuenta propia desarrollo aplicaciones Android.

**[Portafolio](https://cevasz.github.io)** · **[Hoja de vida (PDF)](https://cevasz.github.io/cv-juan-sebastian-rincon.pdf)** · **[Correo](mailto:sebasrincon0427@gmail.com)**

## Experiencia

**HAS SQL · GESPUB · Arriendos** (desarrollador junior, septiembre de 2026 a la fecha)

HAS SQL desarrolla software administrativo para entidades públicas de Colombia. GESPUB es su sistema de gestión pública y Arriendos, el módulo que migré.

- Migré las reglas de negocio de una aplicación de Access/VBA a una API en .NET 8 con Dapper y SQL Server, con interfaz en ASP.NET MVC.
- Desarrollé la facturación mensual, los recaudos, los acuerdos de pago y los informes.
- Reservé el consecutivo de facturas con bloqueo dentro de la transacción, para que dos usuarios simultáneos no obtengan el mismo número.
- Restringí cada petición a los registros de la organización de la sesión. Lo que no tiene una regla registrada se rechaza, para que un olvido no exponga datos.
- Comparé los datos migrados con los de origen y volví a liquidar tres periodos, sin diferencias en los valores.

GESPUB es software de código cerrado. El [portafolio](https://cevasz.github.io/#facturacion) describe la arquitectura y las decisiones, con una demostración de datos ficticios.

## Proyectos

<p>
<a href="https://github.com/cevasz/Catedra"><img src="assets/catedra.svg" width="49%" alt="Cátedra: horario universitario desde PDF y avisos de salida según la ruta. Flutter, Riverpod y Drift"></a>
<a href="https://github.com/cevasz/Kivo"><img src="assets/kivo.svg" width="49%" alt="Kivo: historial financiero a partir de notificaciones. Kotlin, Jetpack Compose y Room"></a>
<a href="https://github.com/cevasz/Taller_Automotriz"><img src="assets/taller.svg" width="49%" alt="Taller Automotriz: inventario y reparaciones con permisos por rol. Java, Spring Boot y PostgreSQL"></a>
<a href="https://github.com/cevasz/NeuroColony"><img src="assets/neurocolony.svg" width="49%" alt="NeuroColony: simulación de bacterias con aprendizaje por refuerzo. Python y PyTorch"></a>
</p>

| Proyecto | Tipo | Decisión técnica principal |
|---|---|---|
| [Cátedra](https://github.com/cevasz/Catedra) · [descarga](https://cevasz.github.io/Catedra/) | Personal | Funciona sin conexión ni cuenta: los datos se guardan en SQLite, en el teléfono. |
| [Kivo](https://github.com/cevasz/Kivo) · [sitio](https://cevasz.github.io/Kivo/) | Personal | Interpreta las notificaciones con reglas locales y nunca solicita credenciales bancarias. |
| [Taller Automotriz](https://github.com/cevasz/Taller_Automotriz) | Académico | Las reglas de negocio se validan en el servicio y también en PostgreSQL. |
| [NeuroColony](https://github.com/cevasz/NeuroColony) | Académico, dos autores | Combina PPO, Neural ODE y LSTM, y documenta en qué difiere de los datos biológicos publicados. |
| [Gestión Académica](https://github.com/cevasz/Gestion_Academica) | Académico | Los permisos por rol se aplican en la base de datos con Row Level Security. |
| [CMS multipaís](https://github.com/cevasz/Proyecto_Integrador) | Académico | El servidor verifica la sesión en cada petición y limita cada cuenta a su país. |

## Tecnologías

| Área | Herramientas |
|---|---|
| Backend | C#, .NET 8, ASP.NET MVC, Dapper, Java, Spring Boot, Node.js |
| Datos | SQL Server, PostgreSQL, Supabase, SQLite |
| Móvil | Kotlin, Jetpack Compose, Flutter |
| Web | TypeScript, React, Next.js |
| Entorno | Git, GitHub Actions, Docker, Linux |
