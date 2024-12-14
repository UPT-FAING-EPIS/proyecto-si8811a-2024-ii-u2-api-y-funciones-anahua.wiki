## Versión 1.0.0

### Fecha de lanzamiento
13/12/2024

---

### Funcionalidades principales

1. **Gestión de bases de datos con CouchDB**
   - **Conexión con CouchDB** mediante `CouchDBManager`.
   - Funcionalidades disponibles:
     - Crear o acceder a bases de datos: `get_db(db_name)`
     - Listar bases de datos existentes: `get_existing_collections()`
     - Eliminar bases de datos: `delete_collection(db_name)`
     - Eliminar todas las bases de datos excepto las del sistema: `delete_all_collections(exclude_system_dbs=True)`

2. **Generación de APIs dinámicas con FastAPI**
   - Crear APIs completas basadas en modelos definidos.
   - Funcionalidades generadas automáticamente:
     - **GET**: Recuperar todos los elementos o uno específico.
     - **POST**: Crear nuevos elementos.
     - **PUT**: Actualizar elementos.
     - **DELETE**: Desactivar elementos.

   - Dos enfoques disponibles:
     - **Endpoints genéricos**: `/generic/{collection_name}/`.
     - **Endpoints específicos**: Rutas personalizadas según el modelo (por ejemplo, `/pizzas/`).

3. **Operaciones CRUD básicas**
   - Crear, leer, actualizar y desactivar elementos en las colecciones.
   - Métodos disponibles:
     - `create_item`
     - `get_items`
     - `get_item`
     - `update_item`
     - `deactivate_item`

4. **Modelos de datos personalizados**
   - Basados en `BaseCollectionSchema`, los desarrolladores pueden definir modelos propios.
   - Modelos incluidos:
     - `PizzaModel`
     - `DrinkModel`
     - `LugarModel`

---

### Notas importantes
- **Flexibilidad**: La API permite reutilización para cualquier modelo basado en `BaseCollectionSchema`.
- **Limitaciones**:
  - Solo soporta CouchDB.
  - No incluye autenticación o seguridad avanzada.
  - No maneja relaciones entre documentos.
