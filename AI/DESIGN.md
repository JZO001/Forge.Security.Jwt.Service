# Design

## The parts

| File / folder | Namespace | Role |
| --- | --- | --- |
| `JwtManagementService.cs` | `Forge.Security.Jwt.Service` | `IJwtManagementService`: generates, refreshes, validates and removes tokens; keeps the refresh tokens in memory and in the `IStorage<JwtRefreshToken>` |
| `JwtTokenConfiguration.cs` | `Forge.Security.Jwt.Service` | The token settings (secret, issuer, audience, lifetimes, clock skew …) |
| `Validations/JwtTokenConfigurationValidation.cs` | `…Service.Validations` | Validates the configuration (`IValidateOptions`) |
| `JwtTokenMaintenanceHostedService.cs` | `Forge.Security.Jwt.Service` | A hosted service that removes the expired refresh tokens |
| `ServiceCollectionExtensions.cs` | `Forge.Security.Jwt.Service` | `AddForgeJwtServerAuthenticationCore(IServiceCollection, IConfiguration)` |

## The targets

| Target | Package references |
| --- | --- |
| `net8.0` | `Microsoft.AspNetCore.Authentication.JwtBearer` 8.0.0 |
| `net9.0` | `Microsoft.AspNetCore.Authentication.JwtBearer` 9.0.0 |
| `net10.0` | `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.0 |
| `net11.0` | `Microsoft.AspNetCore.Authentication.JwtBearer` 11.0.0 (added on 2026-11-15) |

`Forge.Security.Jwt.Shared` (project reference) on every target.

## The build and the package

- SDK: `Microsoft.NET.Sdk`. `SignAssembly` with `..\.Documents\Forge.snk`.
- `GenerateDocumentationFile`: each target writes its own `Forge.Security.Jwt.Service.xml` under
  `obj/<configuration>/<target>/`, and the build copies it next to the assembly (since 2026-11-15; before, one
  `DocumentationFile` in the project folder served every target).
- `GeneratePackageOnBuild` for Release; `PackageOutputPath` is `..\.Documents\`.
- The package holds `lib/<target>/Forge.Security.Jwt.Service.dll` and `.xml` for every target, and at its root `LICENSE`
  (the license is stated as `PackageLicenseExpression` `MIT` since 2026-11-15; the file is still packed), `README.md`
  (`PackageReadmeFile`) and `logo.png` (`PackageIcon`, from 2026-11-15).
- The post-build copy (`xcopy` of the `.dll`, `.pdb`, `.xml` to `$(SolutionDir).Output\<target>\`) is commented out in
  the project file (Zoltán, 2026-11-15).
- The `Scc*` properties (`SAK`) and the `.vspscc` file belong to the TFS binding of the solution.

## Why each choice was made

- **One package version of the framework libraries per target:** the same pattern as in `Forge.Next.Shared`, where the
  reason is recorded: the package does not force a newer framework package on a consumer than its framework's own.
- **Strong naming:** the seven packages of the solution are signed with the same key, so the assemblies have a stable
  identity. Until 2026-11-15 the projects named the password-protected `Forge.pfx`, which only Visual Studio's MSBuild
  can sign with; since then its key pair as `Forge.snk`, which `dotnet build` can use too.
- **JwtBearer without a use in the code:** no source file uses `Microsoft.AspNetCore.Authentication.JwtBearer`. The
  package brings the ASP.NET Core shared framework (`FrameworkReference Microsoft.AspNetCore.App`, checked in its 6.0.11
  and 10.0.0 `.nuspec`) into the build and to the consumers. Why it is referenced is not recorded. On `net11.0` the code
  compiles without it (2026-11-15); it is referenced there as well, so that every target has the same dependency group
  (Zoltán, 2026-11-15).
