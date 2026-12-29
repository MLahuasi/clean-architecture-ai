# 🔌 Inversión de dependencias

La inversión de dependencias consiste en hacer que la lógica de negocio dependa de contratos o abstracciones, en lugar de tecnologías concretas.

En Arquitectura Limpia, las capas internas definen lo que necesitan y las capas externas proporcionan la implementación.

**Ejemplo:** un caso de uso necesita guardar un usuario. En lugar de depender directamente de SQLite, utiliza el contrato `UserRepository`. Una implementación externa cumple ese contrato y guarda los datos en SQLite.

## 1️⃣ Definir el contrato

```ts
// application/ports/user-repository.ts

import { User } from "../../domain/user";

export interface UserRepository {
  save(user: User): Promise<void>;
}
```

## 2️⃣ Usar el contrato en el caso de uso

```ts
// application/use-cases/register-user.ts

import { User } from "../../domain/user";
import { UserRepository } from "../ports/user-repository";

export class RegisterUser {
  constructor(private readonly userRepository: UserRepository) {}

  async execute(name: string): Promise<void> {
    const user = new User(name);

    await this.userRepository.save(user);
  }
}
```

## 3️⃣ Implementar el contrato en infraestructura

```ts
// infrastructure/sqlite-user-repository.ts

import { User } from "../domain/user";
import { UserRepository } from "../application/ports/user-repository";

export class SqliteUserRepository implements UserRepository {
  async save(user: User): Promise<void> {
    // Aquí se ejecutaría la operación real contra SQLite.
    console.log(`Guardando usuario: ${user.name}`);
  }
}
```

En este ejemplo, la implementación es ilustrativa: imprime un mensaje y no persiste datos realmente.

## 4️⃣ Conectar las piezas al iniciar la aplicación

```ts
// main.ts

const userRepository = new SqliteUserRepository();
const registerUser = new RegisterUser(userRepository);

await registerUser.execute("Mauricio");
```

Así, la base de datos puede cambiar sin modificar el caso de uso, siempre que la nueva implementación cumpla el mismo contrato.

---

⬅️ Anterior: [🧅 Capas y regla de dependencia](02-capas-y-dependencias.md) · 🧭 [Índice](../README.md) · Siguiente: [🧩 Organización por funcionalidades](04-organizacion-por-funcionalidad.md)
