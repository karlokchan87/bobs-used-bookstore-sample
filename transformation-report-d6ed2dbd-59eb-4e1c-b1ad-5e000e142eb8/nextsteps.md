# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## 1. Restore Dependencies

Run the following command from the solution root to ensure all NuGet packages are restored correctly:

```bash
dotnet restore
```

Review the output for any warnings related to package version conflicts or deprecated packages that may need attention.

---

## 2. Build the Solution

Perform a full solution build to confirm the error-free state is consistent across all configurations:

```bash
dotnet build --configuration Release
```

Check the output for any warnings that, while not blocking, may indicate compatibility issues introduced during the transformation (e.g., nullable reference warnings, obsolete API usage).

---

## 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected on the new platform:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated before proceeding, as they may indicate behavioral differences between the legacy platform and the new cross-platform .NET runtime.

---

## 4. Verify Data Layer Functionality

The `Bookstore.Data` project likely contains database access logic. Confirm the following:

- Connection strings are correctly configured for the target environment.
- Any Entity Framework migrations are up to date. If using EF Core, run:

```bash
dotnet ef migrations list --project app/Bookstore.Data
dotnet ef database update --project app/Bookstore.Data
```

- If the project was migrated from EF 6 to EF Core, verify that queries, relationships, and lazy loading behavior are functioning as expected.

---

## 5. Run and Smoke Test the Web Application

Start the `Bookstore.Web` project locally and perform basic functional verification:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:

- Application starts without runtime exceptions.
- Core pages and routes load correctly.
- Authentication and authorization flows work if applicable.
- Any static assets (CSS, JS) are served correctly.

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project appears to be an infrastructure-as-code project (AWS CDK). Verify the following:

- The target framework and AWS CDK NuGet package versions are compatible with the rest of the solution.
- Infrastructure definitions still accurately reflect the intended deployment environment.
- Run a CDK diff to check for any unintended infrastructure changes before deploying:

```bash
cdk diff
```

---

## 7. Address Any Runtime Warnings

After completing the above steps, review application logs for runtime warnings that may not have surfaced during the build. Common post-migration issues include:

- Platform-specific API calls that compile but fail at runtime on non-Windows environments.
- Configuration file handling differences (e.g., `Web.config` vs `appsettings.json`).
- Changes in default serialization or culture behavior between .NET Framework and modern .NET.