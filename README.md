# Forge.Security.Jwt.Service
**Build authentication. Not token infrastructure.**

Server-side JWT authentication and token lifecycle management for modern .NET applications.

[![NuGet](https://img.shields.io/nuget/v/Forge.Security.Jwt.Service.svg)](https://www.nuget.org/packages/Forge.Security.Jwt.Service/)
[![NuGet Downloads](https://img.shields.io/nuget/dt/Forge.Security.Jwt.Service.svg)](https://www.nuget.org/packages/Forge.Security.Jwt.Service/)
[![License](https://img.shields.io/github/license/JZO001/Forge.Security.Jwt.Service)](LICENSE)
![.NET](https://img.shields.io/badge/.NET-8%20%7C%209%20%7C%2010%20%7C%2011-512BD4)
![C#](https://img.shields.io/badge/Language-C%23-512BD4)
![JWT](https://img.shields.io/badge/Security-JWT-blue)

Forge.Security.Jwt.Service is a server-side authentication and token management library for ASP.NET Core and .NET. It provides JSON Web Token (JWT) access and refresh token management, claims-based authentication, and pluggable refresh token storage.

## Features

- JWT access and refresh token generation
- Token validation and renewal
- Claims-based authentication and support for authorization
- Configurable token expiration
- Refresh token revocation and cleanup of expired refresh tokens
- Pluggable refresh token storage, including a separate SQL Server storage provider
- Optional secondary keys for associating tokens with client-specific context
- Integration with ASP.NET Core applications, REST APIs, and centralized authentication services
- Support for .NET 8, .NET 9, .NET 10, and .NET 11


## Installing

To install the package, add the following line to your `.csproj` file, replacing `x.x.x` with the latest version number:

```xml
<PackageReference Include="Forge.Security.Jwt.Service" Version="x.x.x" />
```

You can also install the package using the .NET CLI:

```bash
dotnet add package Forge.Security.Jwt.Service
```

If you are using Visual Studio, you can also install the package through the built-in NuGet Package Manager.


## Usage
The following example demonstrates how to integrate Forge.Security.Jwt.Service into a server-side application using ASP.NET Core Identity. Application-specific types and services are taken from the reference implementation.

```csharp
public async Task<LoginResult> Login(string username, string password, IEnumerable<JwtKeyValuePair> secondaryKeys)
{
	await _signInManager.SignOutAsync();

	LoginResult result = new LoginResult();

	bool isExist = false;
	bool isAccountDisabled = false;
	using (DatabaseContext db = DatabaseContext.Create())
	{
		InititalizationAtStartup.IsUserAccountDisabled(db, username, out isExist, out isAccountDisabled);
	}

	if (isExist && !isAccountDisabled)
	{
		User user = await _userManager.FindByNameAsync(username);
		if (user == null)
		{
			return result;
		}

		SignInResult signInResult = await _signInManager.PasswordSignInAsync(user, password, false, false);
		result.Succeeded = signInResult.Succeeded;
		result.RequiresTwoFactor = signInResult.RequiresTwoFactor;
		result.IsLockedOut = signInResult.IsLockedOut;
		result.IsNotAllowed = signInResult.IsNotAllowed;

		// Only issue tokens after successful authentication.
		if (!signInResult.Succeeded)
		{
			return result;
		}

		var claims = new[]
		{
			new Claim(ClaimTypes.Name, username),
			new Claim(ClaimTypes.Role, user.Role),
			new Claim(ClaimTypes.NameIdentifier, user.Id),
			new Claim(ClaimTypes.Surname, user.Surname),
			new Claim(ClaimTypes.GivenName, user.Givenname),
			new Claim(ClaimTypes.Email, user.Email),
		};

		JwtTokenResult jwtResult = _jwtAuthManager.GenerateTokens(username, claims, DateTime.UtcNow, secondaryKeys);
		result.LoginResponse = jwtResult;
	}

	return result;
}

```

About the incoming parameters:

- `username` and `password` are the user's standard authentication credentials.
- `secondaryKeys` is an optional set of additional keys or attributes used to associate tokens with client-specific context. Examples include an IP address or user-agent string. Such attributes can change or be spoofed and should not be treated as independent proof of identity.

When multi-factor authentication is required, complete the additional authentication step before issuing tokens.

A full reference implementation is available in [Forge.Yoda](https://github.com/JZO001/Forge.Yoda). See the `Forge.Yoda.Services.Authentication` project in the solution.

## Related Projects

| Project | Description |
| --- | --- |
| [Forge.Yoda](https://github.com/JZO001/Forge.Yoda) | Reference implementation |
| [Forge.Security.Jwt.Shared](https://github.com/JZO001/Forge.Security.Jwt.Shared) | Shared JWT contracts and types |
| [Forge.Security.Jwt.Service.Storage.SqlServer](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer) | SQL Server token storage provider |
| [Forge.Security.Jwt.Client](https://github.com/JZO001/Forge.Security.Jwt.Client) | Client-side JWT authentication and token management |
| [Forge.Security.Jwt.Client.Storage.Browser](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser) | Browser-based JWT token storage |
| [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages) | Browser storage for .NET WebAssembly applications |
| [Forge.Wasm.BrowserStorages.NewtonSoft.Json](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json) | Newtonsoft.Json serialization support for browser storage |

## Keywords

JWT authentication, JSON Web Token, ASP.NET Core authentication, JWT bearer authentication, access tokens, refresh tokens, token generation, token validation, token renewal, refresh token revocation, token lifecycle management, claims-based authentication, pluggable token storage, SQL Server token storage, REST API security, single sign-on (SSO), server-side authentication, .NET authentication library, C#, .NET 8, .NET 9, .NET 10, .NET 11.

## Support the Project

**Forge.Security.Jwt.Service** is developed and maintained independently and provided free of charge.

If this library saves you development time, helps your business, or makes your daily work easier, please consider giving the repository a ⭐ on GitHub.

- ⭐ Star the repository on GitHub
- 💬 Share your feedback and experiences
- 🐛 Report bugs and suggest improvements
- 📢 Recommend the library to other developers
- ☕ Consider sponsoring its continued development

Even a simple GitHub star is a meaningful way to say thank you.

**Open source is free to use, but it is not free to create and maintain.**
