## Unreleased

### Features

- Add an option to copy the technician's solution from the parent ticket to its child tickets when the parent is solved.

## 4.0.1

### Security

- Fix authorization checks when creating child tickets.
- Fix entity visibility checks on ticket categories.
- Fix potential javascript interpolation from translations.

### Fixed

- Remove deprecated login check code
- Add validation checks when creating child tickets

## 4.0.0

### Features

- GLPI 11.0.X compatibility (requires GLPI >= 11.0).

### Breaking Changes

- Dropped support for GLPI 10.0.X. Use version 3.0.2 for GLPI 10.

### Migration

- Removed `Glpi\Toolbox\Sanitizer` usage (removed in GLPI 11). GLPI ORM now handles sanitization internally.
- Removed deprecated `$AJAX_INCLUDE` / `inc/includes.php` bootstrap (automatic in GLPI 11).
- Removed deprecated `Hooks::CSRF_COMPLIANT` hook.
- Replaced deprecated `Plugin::getWebDir()` with literal plugin path.
- Updated AJAX JSON Content-Type headers.
- Replaced FontAwesome icons with Tabler Icons (`ti-*`) throughout.
- Fixed `sr-only` → `visually-hidden` (Bootstrap 5).
- Fixed `requesttypes_id` bug in ITILFollowup (was using ticket ID instead of request type ID).
- Added Spanish (es_ES, es_CO) locale.
- Updated `check_prerequisites()` to use `Plugin::messageIncompatible()`.

### Contribution

- Thanks to [giovanny07](https://github.com/giovanny07) for his help on this long overdue update!


## 3.0.2

### Bugfix

- As it was before 3.0.x, assign current user as requester if template has no requester when creating a child ticket.

## 3.0.1

### Security

- Validate inputs in AJAX code.

## 3.0.0

### Features

- Updated the code to work with GLPI 10.0.X. Use previous versions for use with previous GLPI versions. 

## 2.0.4

- Correction pour régler le bogue d'insertion d'image lors de l'ajout d'un suivi dans un ticket

## 2.0.3

- Added a verification to make sure we're actually on page ticket.form.php before doing anything
- Minor code cleanup

## 2.0.2

- Made plugin compatible with new GLPI 9.3 mecanics that stored ticket solution not as a field, but as an entry in a separate table
- Fixed a glitch that broke cascading resolution/closing of tickets if you went from main ticket page to ticket followup page

## 2.0.1

- Fixed incorrect binding that kept cascading resolution/closing of tickets from working
- Reset list value when the ticket type changes to avoid problems with potentially impossible combinations

## 2.0.0

- Made the plugin compatible with GLPI 9.3.X

## 1.2.7

- Fixed a glitch that prevented the list from correctly updating if ticket type had not previously been opened in browser (because condition was
  not yet saved in session)

## 1.2.6

### Bugfix

- Fixed a glitch with the binding of a "change" event and removed some unused debugging code
- Fixed a glitch that desynched the list's filter if a user changed the type of ticket while the list is hidden

## 1.2.5

### Bugfix

- Fixed a glitch in the dropdown that made it display categories that should have been forbidden

## 1.2.2

### Bugfix

- Fixed a bug with the redirection after creating a ticket

## 1.2.1 (2018-04-27)

### Features

- Add popups that more explicitely describe what happened when doing a cascading closure/resolution

## 1.1.1 (2018-04-25)

### Bugfix

- Fixed a bug with the french locale

## 1.1.0 (2018-04-25)

### Features

- Add english language support
