# Fundamentos y propósito

[← Volver al índice](../README.md)

## ¿Qué es la Arquitectura Limpia?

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

## ¿Para qué sirve?

- **Probar reglas** sin iniciar el servidor ni conectar una base de datos.
- **Limitar el impacto de los cambios** al conectar la tecnología en los bordes.
- **Reutilizar acciones**: una misma operación puede atender una petición HTTP o ejecutarse como una tarea.

## Temas relacionados

- [Capas y regla de dependencia](02-capas-y-dependencias.md)
- [Inversión de dependencias](03-inversion-de-dependencias.md)
- [Organización por funcionalidades](04-organizacion-por-funcionalidad.md)

<!--

### Reglas de negocio

Organiza el software de manera que las reglas de negocio permanezcan independientes de las interfaces de usuario, bases de datos, frameworks y demás detalles de infraestructura. Esto permite proteger la lógica del negocio frente a cambios tecnológicos, facilitando su mantenimiento, evolución y verificación mediante pruebas automatizadas.

## Casos de uso

## ¿Por qué me interesa?

## Inversión de dependencias

## Abstracciones -->
