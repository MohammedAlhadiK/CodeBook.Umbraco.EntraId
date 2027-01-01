# Microsoft Entra ID login for the Umbraco backoffice

Adds a "Sign in with Microsoft Entra ID" button to the login screen of the Umbraco backoffice, so that your team can use
their work accounts. You set it up in `appsettings.json`, without writing code. Entra ID was called Azure AD before.

Built and tested on Umbraco 19. It is for backoffice users, not for members of the website.

The package is commercial: free on localhost, and with a licence key on other domains.

![The Umbraco login screen with the Microsoft Entra ID button](screenshots/01-login.png)

## Demo video

It plays here without sound. To hear the voice that explains each step, [download the MP4](https://github.com/code-book-dev/CodeBook.Umbraco.EntraId/raw/main/video/demo.mp4) (1:24).

![Demo video of the Microsoft Entra ID login](video/demo.webp)

## Set up

**1. Install the package.**

```bash
dotnet add package CodeBook.Umbraco.EntraId
```

**2. Register the site in the [Microsoft Entra admin center](https://entra.microsoft.com)**, under App registrations:

- Supported account types: only your own directory (single tenant).
- Redirect URI: the platform "Web", with the address `https://<your site>/umbraco-entraid-signin`. Add one for every
  address of the site, also for your own computer, such as `https://localhost:44300/umbraco-entraid-signin`.
- Under Certificates & secrets, create a client secret and copy its value. Microsoft shows it only once.

**3. Add the two IDs from the registration's overview page** to `appsettings.json`:

```json
{
  "EntraId": {
    "TenantId": "<Directory (tenant) ID>",
    "ClientId": "<Application (client) ID>"
  }
}
```

**4. Keep the client secret out of source control.** On a server, set it as the environment variable
`EntraId__ClientSecret`. On your own computer, use the .NET user secrets:

```bash
dotnet user-secrets init
dotnet user-secrets set "EntraId:ClientSecret" "<the secret's value>"
```

**5. Restart the site.** The settings are only read when it starts. If there is no button, the log says why:
`Entra ID login is off: ClientSecret is missing.`

## Who can sign in

- **People who have an Umbraco user** are matched by email address and keep their user groups. Users who are disabled or
  locked out in Umbraco stay out.
- **New people** get an Umbraco user without a user group, and see a page in Arabic and English that says their account is
  waiting for access. Give them a user group in the Users section. The next time they sign in, they see the backoffice.

![The page for people who wait for access, in Arabic and English](screenshots/02-waiting.png)

This can be changed in two ways:

- **Let new people in at once:** list the aliases of the user groups they get, such as `"DefaultUserGroups": ["editor"]`.
- **Only let in people you added to Umbraco yourself:** set `"NoAccessPage": ""`.

Everyone in your directory can use the button. To allow only some people, turn on "Assignment required" for the site under
Enterprise applications in the Entra admin center.

## Pricing

| Licence | Price | Covers |
|---|---|---|
| Single site | **$149 per year** | One production domain and all its subdomains, including staging |
| Agency | **$499 per year** | Up to 10 client sites |

**Launch offer:** the first 10 customers pay **$99** for the first year of a single-site licence.

Prices are in US dollars. Localhost is always free, so you can try everything before you buy. A licence includes the
updates released during the year. If you don't renew it, the login with Microsoft Entra ID switches off, and the login with
a password keeps working.

To buy, or to ask about an invoice, a purchase order or more sites, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact).

## Licence key

**On localhost the login works without a key**, so you can try it and develop with it freely. On any other domain it needs
a licence key.

Licences are yearly, per website: see the [current prices](#pricing).

**To buy a licence**, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact)
with the domains you want to use it on. You receive a key by email. Add it to `appsettings.json`, or to the environment
variable `EntraId__LicenceKey`, and restart the site:

```json
{
  "EntraId": {
    "LicenceKey": "EIDL1...."
  }
}
```

A key for `example.com` also covers `www.example.com`. A key for `*.example.com` covers `example.com` and all its
subdomains, which is useful for staging sites.

The log shows the licence when the site starts, for example `Entra ID login: licensed to <your company> for example.com`.
Without a valid key, the button leads to a page that says the login is not available. The login with a password always
keeps working, so keep at least one administrator who has a password.

The key is checked on your own server; the package never contacts us. The check uses the host name that the site receives.
If a proxy changes the host name, forward the original one (see "Good to know" below).

## Settings

All settings are in the `EntraId` section. Every change needs a restart.

| Setting | Default | Meaning |
| --- | --- | --- |
| `Enabled` | `true` | `false` turns the login off and keeps the other settings. |
| `TenantId` | | The directory (tenant) ID. Only accounts from this directory can sign in. |
| `ClientId` | | The application (client) ID. |
| `ClientSecret` | | The value of the client secret. |
| `LicenceKey` | | The key you bought. Not needed on localhost. |
| `CallbackPath` | `/umbraco-entraid-signin` | The path of the redirect URI in the app registration. |
| `DefaultUserGroups` | `[]` | Aliases of the user groups that new people get. |
| `NoAccessPage` | the package's own page | The page for people without a user group. |

To use your own page for people without a user group, add it to the site, for example as `wwwroot/no-access.html`, and set
`"NoAccessPage": "/no-access.html"`.

## Good to know

- The login with a password keeps working. People who came in through Entra ID have no password. If you turn this login
  off, an administrator has to give them one.
- If Microsoft shows the error `AADSTS50011`, the redirect URI in the app registration differs from the address of the site.
  Behind a proxy, the site must be told its public address with
  [forwarded headers](https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer).
- Umbraco Cloud has [its own setting for external logins](https://docs.umbraco.com/umbraco-cloud/begin-your-cloud-journey/project-features/external-login-providers).
  Use that one there.

## Help and licence terms

Please open an issue at
[github.com/code-book-dev/CodeBook.Umbraco.EntraId/issues](https://github.com/code-book-dev/CodeBook.Umbraco.EntraId/issues).

This is commercial software: a paid licence is required to use it on any domain other than localhost. See the
[licence terms](https://github.com/code-book-dev/CodeBook.Umbraco.EntraId/blob/main/LICENSE).

This package is made by Code Book. It is not a product of Microsoft or Umbraco.
