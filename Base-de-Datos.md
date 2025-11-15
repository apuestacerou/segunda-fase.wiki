El sistema utiliza SQLite como base de datos. Los modelos principales son:

* Clientes: Información de clientes (nombre, email, teléfono)
* Productos: Catálogo de productos (nombre, precio, stock)
* Ventas: Registro de transacciones
* Venta_Productos: Relación muchos a muchos entre ventas y productos
Testing
Importa la colección postman_collection.json en Postman o Insomnia para probar todos los endpoints de la API.

# Ejemplos de Uso
Crear un cliente:

1. **Crear un cliente:**
   ```json
   POST /api/clients
   {
     "nombre": "Juan Pérez",
     "email": "juan.perez@email.com",
     "telefono": "+57 300 123 4567"
   }
   ```

2. **Crear un producto:**
   ```json
   POST /api/products
   {
     "nombre": "Laptop Dell",
     "precio": 2500000,
     "stock": 10
   }
   ```

3. **Crear una venta:**
   ```json
   POST /api/sales
   {
     "cliente_id": 1,
     "productos": [
       {
         "producto_id": 1,
         "cantidad": 2
       }
     ]
   }
   ```