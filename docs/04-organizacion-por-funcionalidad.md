# Organización por funcionalidades

[← Volver al índice](../README.md) · [Anterior: Inversión de dependencias](03-inversion-de-dependencias.md)

## Arquitectura Limpia y módulos funcionales

- **Arquitectura Limpia** define quién puede conocer a quién; es decir, establece los límites y las dependencias.
- **Módulos funcionales (feature modules)** definen dónde vive cada funcionalidad; reúnen el código relacionado.

Un proyecto debe expresar lo que hace. Por ejemplo:

```txt
src/
  users/
  payments/
  shared/
  app.composition.ts
  main.ts
```

Esta estructura separa las **capacidades del negocio** (usuarios y pagos) de las **piezas comunes** (utilidades compartidas y composición de la aplicación).

Dentro de cada funcionalidad pueden existir estas capas:

```txt
src/
  payments/
    domain/
    application/
    presentation/
    infrastructure/
```

Donde:

1. **domain**: reglas de negocio.
2. **application**: casos de uso.
3. **presentation**: entrada y salida.
4. **infrastructure**: persistencia e integraciones.

## Límites entre módulos

- Los módulos también necesitan límites.
- Cada módulo es dueño de sus reglas y sus datos.
- Hay que respetar los límites arquitectónicos. Las reglas de dominio de un módulo no deben acceder directamente a las entidades internas de otro; la comunicación debe hacerse mediante contratos o interfaces explícitas.

## Preguntas antes de definir las carpetas de una funcionalidad

- ¿Cuál es la regla?
- ¿Quién la necesita?
- ¿Qué dependencias debe tener?
- ¿Se deben crear abstracciones?

---

[← Volver al índice](../README.md) · [Fundamentos](01-fundamentos.md) · [Capas y dependencias](02-capas-y-dependencias.md)
