# 🧠 Fundamentos y propósito

## 🏛️ ¿Qué es la Arquitectura Limpia?

La Arquitectura Limpia organiza un sistema para que pueda evolucionar sin volverse difícil de mantener. Busca:

- Controlar la complejidad.
- Facilitar los cambios.
- Mejorar la calidad.
- Facilitar el trabajo en equipo.

En el desarrollo actual se añade otro objetivo:

- Permitir que la IA genere código consistente.

También busca mantener un bajo nivel de acoplamiento. Un ejemplo de código con alto acoplamiento es una sola función que:

- Recibe la petición.
- Decide las reglas.
- Escribe en la base de datos.

En ese caso, un cambio técnico puede afectar una decisión del negocio.

> _Cuantas más responsabilidades se mezclan, más difícil resulta aislar un cambio._

## 🎯 ¿Para qué sirve?

- **Probar reglas** sin iniciar el servidor ni conectar una base de datos.
- **Limitar el impacto de los cambios** al conectar la tecnología en los bordes.
- **Reutilizar acciones**: una misma operación puede atender una petición HTTP o ejecutarse como una tarea.

---

⬅️ Índice: [README](../README.md) · Siguiente: [🧅 Capas y regla de dependencia](02-capas-y-dependencias.md)
