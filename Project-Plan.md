A living document.

## Launch new features v2

Features:
* PowerBI dashboard
* "Number of connections"
* General UI restructuring
* General refactoring
* Check-in backend (caveat: performance)

Blocked by:
* Bugs
 * PowerBI needs periodic update
 * "Number of connections" slider is invisible
 * Search bar CSS / spacing issues

Deployment process:
* (Unknowns exist)
* Hypothesis:
 * Update API in place (on legacy VM)
 * Move UI to Azure Web Apps
 * No DB migrations

## Launch new features v2.5

* Finalize Check-in backend
 * Needs its own Redis
 * and...?

## Launch new features v3

Need implementing:
* Shareable URL w/ subnetworks
* Ability to zoom into network
* High-level intro / explanation to user

## Rejigger hosting

* Want to move away from single VM to hosted Azure services:
 * Azure Web Apps
 * Azure MySQL
 * Azure Redis
 * etc.
