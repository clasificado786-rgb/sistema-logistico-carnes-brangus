# Sistema de Gestión Logística — Carnes Brangus (Sede Alameda)

**Institución:** Institución Universitaria Antonio José Camacho  
**Asignatura:** Ingeniería de Software I — Grupo 441A  
**Profesor:** Juan Felipe Castro Camelo  
**Integrantes:** Juan Camilo Aguilar, Jefferson Silva  
**Empresa:** Agropecuaria Criadero Villa María S.A.S. (Carnes Brangus - Sucursal Alameda, Cali)

---

## Descripción del Proyecto
Solución tecnológica basada en arquitectura *No-Code* en la nube (**AppSheet + Google Sheets**) diseñada para reemplazar el cuaderno físico de pedidos y despachos de la sede Alameda. Centraliza la información de los clientes habituales y conecta en tiempo real a los tres roles operativos del negocio: **Caja**, **Digitación** y **Domiciliarios**.

## Arquitectura de la Solución
* **Base de Datos Relacional en la Nube:** Google Sheets (`Clientes Alameda 2`), estructurada con campos normalizados: `ID_Cliente`, `Nombre`, `NIT`, `Telefono`, `Direccion`, `Tipo_Inmueble`, `Valor_Domicilio`, `Notas_Observaciones` y `Link_Ayuda`.
* **Interfaz Móvil y Escritorio:** Aplicación desarrollada en **AppSheet** con vistas personalizadas por rol:
  * **Hoja 1 Form (Caja):** Registro rápido de clientes y buscador instantáneo por nombre/teléfono con alerta de notas permanentes.
  * **Vista Tabular (Digitación):** Listado limpio y legible de pedidos listos para facturar.
  * **Vista Móvil de Ruta (Domiciliarios):** Tarjetas con dirección, tipo de inmueble, notas de entrega y enlace directo a Google Maps (`Link_Ayuda`).

## Alcance del MVP
* **Incluye:** Registro, búsqueda en tiempo real, gestión de observaciones compartidas y consulta móvil de rutas.
* **Excluye:** Facturación electrónica DIAN, control de inventario cárnico, integración con básculas y pasarelas de pago.
