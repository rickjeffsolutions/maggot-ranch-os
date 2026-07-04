# MaggotRanch OS
> Full-stack black soldier fly production management for serious insect farms

MaggotRanch OS is an early-stage prototype for managing black soldier fly (BSF) operations end-to-end — from feedstock inputs through larvae harvest. It's built for small-to-mid-scale BSF producers who need more than a spreadsheet but can't justify an enterprise ag platform that wasn't designed with insects in mind.

## Features
- Feedstock input logging and batch tracking across grow bins
- Larvae weight gain recording and basic growth curve visualization
- Frass yield tracking per production cycle
- Compliance reporting scaffold targeting USDA/FDA documentation requirements
- Dashboard view aggregating key production metrics across active batches

## Integrations
None yet. IoT bin sensor and environmental control integration is planned but not wired up in the current prototype.

## Architecture
This is a single-application prototype with a straightforward frontend dashboard and local data management. There is no production database, message queue, or distributed infrastructure in place — the current build is scoped to demonstrating the core tracking and reporting flows.

## Status
> 🧪 Early prototype / concept. Not production-ready.

This is a working concept, not a finished product. Data persistence, authentication, and hardware integration are not yet implemented.

## License
MIT