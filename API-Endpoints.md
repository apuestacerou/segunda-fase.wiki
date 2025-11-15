# Clientes
GET /api/clients - Obtener todos los clientes
GET /api/clients/:id - Obtener cliente por ID
POST /api/clients - Crear nuevo cliente
PUT /api/clients/:id - Actualizar cliente
DELETE /api/clients/:id - Eliminar cliente
# Productos
GET /api/products - Obtener todos los productos
GET /api/products/:id - Obtener producto por ID
POST /api/products - Crear nuevo producto
PUT /api/products/:id - Actualizar producto
PUT /api/products/:id/stock - Actualizar stock de producto
DELETE /api/products/:id - Eliminar producto
# Ventas
GET /api/sales - Obtener todas las ventas
GET /api/sales/:id - Obtener venta por ID
GET /api/sales/client/:clienteId - Obtener ventas por cliente
POST /api/sales - Crear nueva venta
DELETE /api/sales/:id - Eliminar venta
# Health Check
GET /api/health - Verificar estado del servicio