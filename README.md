# csharp-api-client

C# SDK for the [Mifiel](https://www.mifiel.com) API.

## Documentation

API reference, guides, and examples:

- English: https://docs.mifiel.com/en/
- Español: https://docs.mifiel.com/es/

This README covers installation and client setup only.

## Installation

Requires **.NET 8** or later. The client is published on NuGet as [MifielAPIClient](https://www.nuget.org/packages/MifielAPIClient).

```shell
dotnet add package MifielAPIClient
```

Or from the Visual Studio Package Manager Console:

```shell
Install-Package MifielAPIClient
```

## Setup

1. Create an account (production or [sandbox](https://app-sandbox.mifiel.com)).
2. Generate an `APP_ID` and `APP_SECRET` in [Access Tokens](https://app-sandbox.mifiel.com/settings/access-tokens).
3. Configure the client:

```csharp
using MifielAPI;

ApiClient apiClient = new ApiClient(appId, appSecret);
// Production is the default (https://app.mifiel.com).
// For sandbox:
apiClient.Url = "https://app-sandbox.mifiel.com";
```

## Releasing

See [RELEASING.md](https://github.com/Mifiel/csharp-api-client/blob/master/RELEASING.md).
