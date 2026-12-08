# Changelog

All notable changes to Tindev are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and dates are the days the work landed on `master`.

## [Unreleased]

### Added

- Repository guides: refreshed README, development notes, changelog, support policy, issue form config, code owners, and EditorConfig.

## [0.1.0] - 2025-06-03

### Added

- Create React App client with TypeScript, CSS Modules, and routes for the home and about pages.
- Firebase Authentication: email and password, Google sign-in, sign-out, and password reset.
- Firestore user profiles and security rules so a signed-in user can write only their own `users` document.
- Home page role picker that stores a developer or client choice on the profile.
- Developer form covering identity, location, phone, professional details, salary, skill categories, and spoken languages.
- Shared option lists for timezones, country calling codes, currencies, salary periods, employment types, availability, skills, and languages.
- Client form for company name and project description.
- Open Graph and Twitter meta tags, theme colour, and the Poppins font on the HTML shell.
- MIT licence, code of conduct, contributing guide, and security policy.

### Changed

- Developer skill inputs use dropdowns and a flex layout.
- Firebase config reads from environment variables instead of hard-coded values.
- `.gitignore` ignores environment files, editor folders, and build caches.

[Unreleased]: https://github.com/Hum2a/Tindev/compare/master...HEAD
[0.1.0]: https://github.com/Hum2a/Tindev/commits/master
