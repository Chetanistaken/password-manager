
# Password Manager

## Welcome!

The _Password Manager_ project provides resources for improving password management compatibility, security, and user experience. It contains data, known website-specific behaviors (also called "quirks"), and supporting code.

This project is based on Apple's open-source [Password Manager Resources](https://github.com/apple/password-manager-resources), with original licensing and attribution retained.

A "quirk" is a website-specific behavior used to work around an issue that cannot be addressed through a universal solution. These resources help password managers provide a better experience across different websites.

The current resources include:

- **Password Rules:** Rules for generating passwords compatible with individual websites.
- **Shared Credentials:** Groups of websites known to use the same credential backend.
- **Change Password URLs:** Direct links to websites' password-change pages.
- **2FA Password Appending:** Websites that require users to append a two-factor authentication code to their passwords.

Having password managers collaborate on these resources provides several benefits:

1. Shared resources allow password managers to improve compatibility without duplicating research and development work.
2. Documenting website-specific behaviors encourages websites to adopt standards that improve compatibility with password managers.
3. Improving password manager compatibility helps build user trust and encourages stronger password security practices.

## The Resources, In Detail

### Password Rules

Many password managers generate strong, unique passwords to prevent users from creating easily guessed or reused passwords.

However, some websites impose specific password requirements that prevent automatically generated passwords from being accepted.

The `quirks/password-rules.json` file contains a JSON object mapping domains to known password rules.

The [Password Rules language](https://developer.apple.com/password-rules/) provides a human- and machine-readable format for describing password requirements.

The rules can be applied to domains and their subdomains. For example, a rule for `example.com` also applies to its subdomains unless `exact-domain-match-only` is set to `true`.

### Password Rules Language Parser

A JavaScript implementation of the Password Rules language parser is available at:

`tools/PasswordRulesParser/PasswordRulesParser.js`

It can be used to interpret password rules and convert them into application-specific formats.

A third-party Rust implementation is also available:

https://github.com/1Password/password-rules-parser

### Shared Credentials

The following files describe relationships between websites that share credential systems:

- `quirks/shared-credentials.json`
- `quirks/shared-credentials-historical.json`

The historical file describes relationships that were valid in the past but are no longer confirmed to be valid.

This information can help password managers suggest relevant saved accounts when users visit related websites.

Credentials must never be released to another website without the user's explicit review and consent.

### Change Password URLs

The file `quirks/change-password-URLs.json` contains a JSON object mapping domains to URLs where users can change their passwords.

This helps users navigate directly to password-change pages and encourages better password security.

The project follows the concept of the [Well-Known URL for Changing Passwords](https://github.com/w3c/webappsec-change-password-url).

### Apple App IDs to Domains That Share Credentials

The file `apple-appIDs-to-domains-shared-credentials.json` maps application identifiers to domains that share credentials.

This information supports credential suggestions for applications running on macOS, iOS, and iPadOS.

It is particularly useful for applications that do not have an associated domain configuration.

The system AutoFill capability can use this information to improve the experience of signing into applications.

### Web Browser Extension Distribution Information

The file `web-browser-extension-distribution-information.json` describes relationships between web browsers and their extension storefronts.

This information can help password managers identify supported browsers where users may want to install companion browser extensions.

For this project:

- A web browser is an application that can open HTTP and HTTPS URLs and provides URL entry, search functionality, or bookmarks.
- A browser extension storefront is a destination where users can install extensions for one or more web browsers.

#### How Apple Uses Web Browser Extension Distribution Information

Apple uses this information in macOS to help restrict the Native Messaging Host of the iCloud Passwords extension to recognized web browsers.

For further information, refer to Apple's original repository:

https://github.com/apple/password-manager-resources

### Websites Where 2FA Code Is Appended to Password

The file `quirks/websites-that-append-2fa-to-password.json` contains a JSON array of domains that require users to append a generated two-factor authentication code to their passwords when signing in.

This information can help password managers:

- Prevent automatic submission of incomplete sign-in forms.
- Allow users to append their 2FA codes correctly.
- Avoid unnecessary password-update prompts.

### Websites That Ask for Credentials for Other Services When Embedded as Third-Party

The file `quirks/websites-that-ask-for-credentials-for-other-services-when-embedded-as-third-party.json` contains a JSON array of domains known to request credentials for other services when embedded in third-party contexts.

For example, some payment processors request banking credentials directly when embedded inside another website.

Password managers can use this information to avoid incorrectly saving credentials that do not belong to the embedded service.

## Contributing

Contributions, improvements, and corrections to the project are welcome.

Before contributing, review the original project's contribution guidelines:

https://github.com/apple/password-manager-resources/blob/main/CONTRIBUTING.md

When modifying shared resources, ensure that changes are accurate and properly documented.

## Asking Questions and Discussing Ideas

For questions regarding the original upstream project, visit:

https://github.com/apple/password-manager-resources/issues

## Project Attribution

This project is based on Apple's open-source Password Manager Resources repository.

Original repository:

https://github.com/apple/password-manager-resources

Original authorship, copyright notices, licence terms, and applicable attribution requirements must be preserved.

This repository is an independently maintained copy and is not an official Apple project.

## Project Governance

The original upstream project is maintained by Apple. Its maintainers reserve the right to make changes to the original project, including its data formats and scope.

Changes made in this repository are maintained independently and should be clearly distinguished from upstream changes.
