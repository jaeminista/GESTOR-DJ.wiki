# GESTOR-DJ

Sistema de punto de venta e inventario para **Abarrotes Doña Juana**, desarrollado para la materia de **Base de Datos II** (UAdeO)[cite: 1, 2].

## Descripción
Aplicación de escritorio en **C# (.NET Windows Forms)** conectada a una base de datos normalizada en **3FN en SQL Server**[cite: 2]. Permite procesar ventas con tickets Maestro–Detalle[cite: 2], validar y descontar existencias en tiempo real[cite: 2, 3], registrar ajustes de almacén[cite: 4] y generar reportes de stock crítico y corte de caja diario[cite: 2, 4].

## Componentes de Base de Datos
* **Tablas:** `Roles`, `Empleados`, `Usuarios`, `Categorías`, `Productos`, `Ventas`, `Ventas_Detalle`, `Ajustes_Inventario` y `Tipos_Movimiento`[cite: 2].
* **Procedimiento:** `sp_ProcesarVenta` (manejo transaccional de ventas)[cite: 3, 7].
* **Triggers:** Validación de stock (`INSTEAD OF INSERT`)[cite: 3], actualización de inventario/total y ajustes de almacén (`AFTER INSERT`)[cite: 3, 4].
* **Vistas:** `vw_ProductosStockCritico` y `vw_CorteCajaDiario`[cite: 4].

## Equipo
* Danna Paola Rosales Cortez — `25030886`[cite: 1]
* Gerson Omar Camacho Campas — `25030785`[cite: 1]