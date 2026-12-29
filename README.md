# BillingRD

Plataforma de facturación y punto de venta para pequeñas tiendas y negocios en República Dominicana.

> **In English:** billing and point-of-sale platform for small businesses in the Dominican Republic,
> built with .NET 10 and PostgreSQL. Work in progress: the backend covers the core sales flow; the UI
> and the submission of e-invoices to the tax authority (DGII) are not implemented yet.

## Estado

En desarrollo; todavía no está listo para producción. El detalle y la evidencia de cada punto están en
[docs/work.md](docs/work.md).

### Implementado en el backend

- **Multiempresa:** autenticación con cookie HttpOnly y datos aislados por negocio.
- **Ventas:** productos, clientes, factura interna, pagos múltiples e ITBIS (exento, 0 %, 16 % y 18 %).
- **Inventario:** existencias por sucursal, movimientos auditables y rechazo de sobreventa concurrente.
- **Caja:** apertura, movimientos, cierre y conciliación entre lo esperado y lo contado.
- **Devoluciones:** parciales o totales, con reposición de inventario y reembolso por método de pago.
- **Base e-CF:** borradores de los tipos 31, 32 y 34, vista previa XML de 31 y 32 validada contra los XSD
  oficiales de la DGII, y asignación de secuencias e-NCF por ambiente.

Las ventas y devoluciones son idempotentes: un reintento no duplica la operación.

### Pendiente

- Certificado, firma XMLDSig y envío a la DGII. **Hoy no se emiten comprobantes fiscales electrónicos.**
- Interfaz de usuario: el frontend Angular es solo una pantalla inicial.
- Aplicaciones de escritorio y móvil, y funcionamiento offline.

## Tecnología

ASP.NET Core / .NET 10 · EF Core 10 · PostgreSQL · Angular 22 · Docker · GitHub Actions

El backend es un monolito modular. Las razones están en [docs/decisions.md](docs/decisions.md).

## Desarrollo local

Requisitos: SDK de .NET 10.0.401 o superior (10.0.x), Node.js 22.22.3 o superior y Docker.

```bash
# Base de datos
docker compose -f infra/docker-compose.yml up -d

# Migraciones (desde backend/)
cd backend
dotnet tool restore
dotnet ef database update --project src/BillingRD.Infrastructure --startup-project src/BillingRD.Infrastructure

# API
dotnet run --project src/BillingRD.Api
```

En otra terminal, desde la raíz:

```bash
cd frontend
npm install
npm start
```

## Pruebas

Las pruebas de integración corren contra PostgreSQL y requieren la variable `BILLINGRD_TEST_DB`.

> **Atención:** las pruebas borran y vuelven a crear la base indicada. Usa una exclusiva para pruebas,
> nunca la de desarrollo.

```bash
export BILLINGRD_TEST_DB="Host=localhost;Port=5432;Database=billingrd_test;Username=billingrd;Password=billingrd_dev_only"
dotnet test tests/BillingRD.Infrastructure.IntegrationTests
```

## Estructura

- `backend/` — API y monolito modular .NET.
- `frontend/` — Angular compartido.
- `apps/` — targets desktop/mobile (planificados).
- `infra/` — PostgreSQL local con Docker.
- `tests/` — pruebas de integración.
- `.agents/` — router y perfiles especializados.
- `docs/` — producto, decisiones, trabajo y bugs.

Lee [AGENTS.md](AGENTS.md) antes de modificar el repositorio.
