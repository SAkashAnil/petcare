<p align="center"><img src="assets/branding/petcare-banner.jpg" alt="PetCare V0.2 with the customer app and administrative dashboard"></p>

# PetCare V0.2

**Better Care. Smarter Connections. Healthier Pets.**

[**Open the live application ↗**](https://sakashanil.github.io/petcare/) · [Watch demo](#watch-product-demo) · [Features](#product-features) · [Screenshot gallery](#screenshot-gallery) · [Run locally](#run-locally) · [Documentation](#documentation)

PetCare is a functional product-management prototype that connects pet records, educational care guidance, veterinarian discovery and appointment management. It demonstrates how a veterinary medicines business could support pet owners from everyday questions through a simulated appointment and receipt.

**Who it serves.** Pet owners, including multi-pet households, can keep care records and appointment activity together. A separate administrative sandbox shows how an operating team could review bookings, customers, listings and payments.

> **Academic demo.** Use fictional data only. Veterinarians, appointments, transactions and administrative figures are demonstrations. Symptom guidance is educational. Browser-local accounts are unsuitable for sensitive information.

## Watch Product Demo

[![Watch PetCare’s 45-second product demo](assets/branding/demo-thumbnail.jpg)](https://github.com/SAkashAnil/petcare/releases/download/v0.2.0/PetCare_Demo.mp4)

[Download the original video](https://github.com/SAkashAnil/petcare/releases/download/v0.2.0/PetCare_Demo.mp4) · [V0.2 release notes](https://github.com/SAkashAnil/petcare/releases/tag/v0.2.0)

The 45-second video is a silent MP4 hosted as a GitHub Release asset.

## Product features

| Area | Implemented in V0.2 |
| --- | --- |
| Customer workspace | Registration, demo sign-in, personalised dashboard, multiple pet profiles, vaccination entries, allergies, medical history, visit timeline and an in-app notification centre. |
| Animal library and care | 17 animal and breed profiles in seven categories. Species-specific nutrition and habitat content, city or climate-region selection, and curated seasonal care. Optional location detection depends on browser permission and availability. |
| Symptom checker | Select a pet and symptoms, answer follow-up questions and review educational urgency guidance and suggested next steps. |
| Veterinary appointments | Browse eight fictional veterinarians, filter listings, review specialties and fees, book for a pet and manage appointment history, rescheduling or cancellation. |
| Payments and receipts | Simulated UPI, card and net banking, plus pay at clinic. Online checkout adds ₹30 to the consultation fee. Pay at clinic waives the platform fee. Eligible demo cancellations or admin actions record a simulated refund. A4 receipt download and print are available. |
| PetCare Assistant | Rule-based assistance that looks up information from the active browser account, answers supported care questions and links to app screens. |
| Admin sandbox | Overview and illustrative charts, appointment status and cancellation actions, customer and pet records, veterinarian visibility controls, and payment and refund monitoring. |

## Screenshot gallery

Genuine captures from the hosted V0.2 application using fictional data. Click a screenshot to open it at full size.

| Dashboard | Pet profile | Animal library | Regional care |
| --- | --- | --- | --- |
| [![Customer dashboard](assets/screenshots/customer/dashboard.png)](assets/screenshots/customer/dashboard.png) | [![Pet profile](assets/screenshots/customer/pet-profile.png)](assets/screenshots/customer/pet-profile.png) | [![Animal library](assets/screenshots/customer/animal-library.png)](assets/screenshots/customer/animal-library.png) | [![Regional nutrition guidance](assets/screenshots/customer/regional-care.png)](assets/screenshots/customer/regional-care.png) |

| Symptom assessment | Booking | Simulated checkout | Assistant |
| --- | --- | --- | --- |
| [![Symptom assessment result](assets/screenshots/customer/symptom-checker.png)](assets/screenshots/customer/symptom-checker.png) | [![Booking time selection](assets/screenshots/customer/booking.png)](assets/screenshots/customer/booking.png) | [![Simulated checkout](assets/screenshots/customer/payment.png)](assets/screenshots/customer/payment.png) | [![Appointment lookup in PetCare Assistant](assets/screenshots/customer/assistant.png)](assets/screenshots/customer/assistant.png) |

| Administrative overview | Appointment management |
| --- | --- |
| [![Administrative dashboard with synthetic figures](assets/screenshots/admin/dashboard.png)](assets/screenshots/admin/dashboard.png) | [![Administrative appointment management](assets/screenshots/admin/appointments.png)](assets/screenshots/admin/appointments.png) |

[Receipt and print controls](assets/screenshots/customer/receipt.png) · [Generated PDF receipt preview](assets/screenshots/customer/pdf-receipt.png) · [Customer management](assets/screenshots/admin/customers.png) · [Veterinarian management](assets/screenshots/admin/veterinarians.png) · [Payment management](assets/screenshots/admin/payments.png)

## Architecture

A standalone HTML entry point combines **React 18**, **htm**, CSS and JavaScript. The browser renders both interfaces and persists demo data in local storage. Receipt export uses browser canvas and PDF generation. GitHub Pages serves the application as a static site. [Technical documentation](docs/TECHNICAL_DOCUMENTATION.md)

## Run locally

```sh
git clone https://github.com/SAkashAnil/petcare.git
cd petcare
```

Open `index.html` in a browser. No package installation or build is required. On an uncached launch the application needs network access to load its existing CDN libraries. From the sign-in screen, use **Fill demo login** or **Fill admin demo login** to explore fictional data. The hosted and local copies use separate browser storage.

## Documentation

| Product | Development |
| --- | --- |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | [Technical documentation](docs/TECHNICAL_DOCUMENTATION.md) |
| [Customer guide](docs/USER_GUIDE.md) | [Contributing](CONTRIBUTING.md) |
| [Admin guide](docs/ADMIN_GUIDE.md) | [Security](SECURITY.md) |
| [Proposed commercial strategy](docs/PRODUCT_STRATEGY.md) | [Changelog](CHANGELOG.md) |
| [Known limitations](docs/KNOWN_LIMITATIONS.md) | [Roadmap](ROADMAP.md) |

**Status.** V0.2 is deployed for evaluation. Secure cloud accounts, verified clinic partners, live payment and wider veterinary content review are future work.

**Credits.** PetCare Product Development Team. Repository maintained by [Akash S Anil](https://github.com/SAkashAnil).
