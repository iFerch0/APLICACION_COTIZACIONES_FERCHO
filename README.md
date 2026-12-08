# CotizaPro

Aplicación web para preparar cotizaciones de computadores y piezas de PC. Organiza los productos y servicios por cliente, calcula costos de compra local o importada —incluidos envío, impuestos y cargos de importación— y genera documentos PDF listos para compartir.

## Funcionalidades

- **Cotizaciones y facturas:** crea, edita, consulta y archiva documentos con numeración automática. Convierte una cotización en factura sin volver a ingresar sus artículos.
- **Clientes y datos del vendedor:** guarda la información de contacto que se reutiliza en los documentos.
- **Cotización de PCs:** agrega productos y servicios, define su origen (local, Amazon u otro proveedor extranjero) y agrupa piezas de una misma configuración.
- **Cálculo de costos:** desglosa impuestos, envío, promociones de envío, importación y la tarifa de Amazon; permite configurar margen y redondeo.
- **PDF:** prepara versiones completas, resumidas y de lista de productos para compartir con el cliente.
- **Gestión de documentos:** consulta y busca cotizaciones y facturas, revisa su estado y administra su archivo.

## Cómo se calculan los costos

Los valores de compra, impuestos, envío e importación se ingresan en la aplicación. CotizaPro calcula los totales con esos datos; **no consulta precios ni realiza compras en Amazon en tiempo real**.

Para un producto importado:

```text
Envío neto = envío - promoción de envío
Tarifa Amazon = 2,25 % × (precio base + impuesto + envío bruto + importación)
Costo unitario = precio base + impuesto + tarifa Amazon + envío neto + importación
```

La tarifa del 2,25 % solo se aplica a artículos cuyo origen de compra sea Amazon. Los artículos de otro proveedor extranjero pueden incluir impuesto, envío e importación, pero no esa tarifa. Los productos locales suman su precio y envío local; los servicios no agregan esos costos.

El margen puede calcularse sobre el precio base o sobre el costo total, con redondeo opcional. Los documentos muestran los totales en COP.

## Tecnologías

- Next.js 16 y React 19 con TypeScript
- Tailwind CSS 4
- PostgreSQL y Prisma ORM
- Zod para validación
- `@react-pdf/renderer` para generar PDF

## Requisitos

- Node.js compatible con Next.js 16
- npm
- Una base de datos PostgreSQL accesible desde la aplicación

## Inicio local

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/iFerch0/APLICACION_COTIZACIONES_FERCHO.git
   cd APLICACION_COTIZACIONES_FERCHO
   npm install
   ```

2. Crea una base de datos PostgreSQL y configura `DATABASE_URL` en un archivo `.env` en la raíz:

   ```env
   DATABASE_URL="postgresql://usuario:contraseña@localhost:5432/cotizapro"
   ```

   Reemplaza los valores de ejemplo por los de tu base de datos.

3. Genera el cliente de Prisma, aplica las migraciones e inicia la aplicación:

   ```bash
   npx prisma generate
   npm run db:migrate
   npm run dev
   ```

4. Abre [http://localhost:3000](http://localhost:3000).

Para cargar los datos de ejemplo del proyecto, ejecuta `npm run db:seed`.

## Comandos disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera el cliente de Prisma y compila la aplicación. |
| `npm run start` | Inicia la aplicación compilada. |
| `npm run lint` | Ejecuta el script de lint configurado en el proyecto. |
| `npm run db:migrate` | Aplica las migraciones pendientes de Prisma. |
| `npm run db:push` | Sincroniza el esquema de Prisma con la base de datos. |
| `npm run db:studio` | Abre Prisma Studio. |
| `npm run db:seed` | Carga los datos de ejemplo. |

## Nota sobre el acceso

La pantalla de contraseña disponible en la aplicación es un control de interfaz del lado del cliente; no reemplaza autenticación ni autorización en el servidor. No debe considerarse una protección para publicar datos sensibles en una instancia pública.
