## Création d'une nouvelle soultion
_dotnet new sln --name CatalogAPI_
## Création d'un nouveau projet
_dotnet new classlib -n CatalogAPI.Model_
## Ajouter un projet existant à une solution
_dotnet sln Catalog.API.sln add CatalogAPI.Core/CatalogApi.Core.csproj_
## Générer
_dotenet build_