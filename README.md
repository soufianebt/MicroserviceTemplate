# MicroserviceTemplate

## Using the template

This repository is a .NET microservice template intended to bootstrap new services quickly and consistently. Below are the main benefits and the common `dotnet` commands to install and create projects from the template.

- **Consistency:** Provides a well-structured solution layout (API, Data, DAL, Service, SAL, Models) so teams follow a single standard.
- **Productivity:** Saves time by scaffolding common layers, configuration, and a sample controller so you can focus on business logic.
- **Best practices:** Includes sensible defaults (appsettings, EF Core context, DI registration) that you can extend.
- **Extensibility:** Easy to adapt — replace or remove layers you don't need, or add new modules.

**Install the template package**

Install the published NuGet template package globally:

```sh
dotnet new install MicroserviceTemplate.Template
```

**Create a new project from the template**

List available templates to verify the template is installed:

```sh
dotnet new --list
```

Create a new project using the `microservice` short name:

```sh
dotnet new microservice -n MyNewService -o MyNewService
cd MyNewService
```

This creates a solution and the recommended project layout. Typical next steps:

- Restore and build:

```sh
dotnet restore
dotnet build
```

- Run the API project in VS Code or Visual Studio.

## Publishing

The GitHub Actions workflow builds and publishes the template package to NuGet when a version tag is pushed. Add a NuGet API key as the repository secret `NUGET_API_KEY`, then push a semantic version tag:

```sh
git tag v1.0.0
git push origin v1.0.0
```
