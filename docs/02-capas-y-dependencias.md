# Capas y regla de dependencia

[← Volver al índice](../README.md) · [Anterior: Fundamentos](01-fundamentos.md) · [Siguiente: Inversión de dependencias](03-inversion-de-dependencias.md)

## Círculos y límites arquitectónicos

Los círculos concéntricos representan límites arquitectónicos que separan las responsabilidades del software según su nivel de abstracción. Su objetivo es proteger las reglas de negocio de los detalles tecnológicos, favoreciendo el bajo acoplamiento, la mantenibilidad, la capacidad de evolución y la facilidad para realizar pruebas.

Cuanto más cerca del centro se encuentra una capa, mayor es su nivel de abstracción e independencia tecnológica.

![](../assets/01-clean-architecture.png)

Desde la capa más externa hacia el centro:

### 4. Frameworks & Drivers — Frameworks e infraestructura

Contiene los detalles tecnológicos y los mecanismos externos que permiten ejecutar la aplicación.

Incluye componentes como:

- Frameworks.
- Bases de datos.
- Interfaces de usuario.
- Servicios externos.
- Dispositivos.
- Herramientas concretas, como frameworks web, motores de bases de datos y SDK de proveedores.

### 3. Interface Adapters — Adaptadores de interfaces

Transforman los datos entre las capas internas y externas, permitiendo su comunicación sin acoplar las reglas de negocio a detalles tecnológicos.

Incluye componentes como:

- Controladores (controllers).
- Repositorios.
- Clientes de servicios.

### 2. Use Cases — Casos de uso

**Reglas de negocio de la aplicación (Application Business Rules).**

En esta capa se definen los pasos para completar una intención. Por ejemplo:

> _Cancelar un pedido._

Implementa las operaciones específicas que ofrece la aplicación y coordina las entidades y las abstracciones necesarias para cumplir un objetivo de negocio.

### 1. Entities — Entidades

**Reglas de negocio del dominio (Enterprise Business Rules).**

En esta capa se define qué es válido y qué no. Por ejemplo:

> _Un pedido enviado no se puede cancelar._

Contiene las entidades, los comportamientos y las reglas fundamentales del negocio. Es la capa más interna y no depende de aplicaciones, frameworks ni infraestructura.

## Regla de dependencia

Las dependencias del código fuente siempre deben apuntar hacia las capas internas: el exterior conoce al núcleo.

```mermaid
flowchart TD
    A[Frameworks & Drivers] --> B[Interface Adapters]
    B --> C[Use Cases]
    C --> D[Entities]
```

Las capas internas no deben conocer ni depender de las externas. Cuando el flujo de ejecución necesita comunicarse con el exterior, se utilizan abstracciones e inversión de dependencias.

## Continuar

- [Inversión de dependencias: ejemplo práctico](03-inversion-de-dependencias.md)
- [Organización por funcionalidades](04-organizacion-por-funcionalidad.md)
