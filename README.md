# Lab 10: REST API with ASP.NET Core, MSSQL & Swagger Testing
- **Submitted by:** Sameed Mahmood (Roll Number: 23-ST-R-031)
- **Submitted to:** Umer Hayyat
- **Reference Videos:**
  - Part 1 (REST API): https://www.youtube.com/watch?v=_Or6UoNxG_Q
  - Part 2 (Swagger Testing): https://www.youtube.com/watch?v=E-1ddOLyz0Y

## Part 1: REST API Implementation
- Created an **ASP.NET Core Web API** project targeting .NET with SQL Server (`appsettings.json` connection string).
- Configured **Entity Framework Core** (`Data/AppDbContext.cs`) with `DbSet<Product>`.
- Built `Controllers/ProductsController.cs` decorated with `[ApiController]` and `[Route("api/[controller]")]` exposing `GET`, `POST`, `PUT`, and `DELETE` endpoints.

## Part 2: Testing REST API with Swagger UI
- Configured `Swashbuckle.AspNetCore` (`AddSwaggerGen()`, `UseSwagger()`, `UseSwaggerUI()`) in `Program.cs`.
- Verified all endpoints via `/swagger`:
  - `GET /api/products` & `GET /api/products/{id}` (200 OK)
  - `POST /api/products` (Create new product)
  - `PUT /api/products/{id}` (Update existing product)
  - `DELETE /api/products/{id}` (Delete product and verify removal)
