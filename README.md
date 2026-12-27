<img src="client/src/assets/Images/storeLogo_.png" width="80" alt="Silicon Lottery chip logo">

# Silicon Lottery

A computer hardware store built for my graduate thesis in *Integration of Software Technologies*. Shoppers can filter parts by brand and type, build a basket and review past orders.

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

[Browse the storefront code](client/src/app/shop) · [Explore the API](SL_API/Controllers) · [Original thesis repository](https://github.com/MiloshMilinkov/SiliconLottery)

## From catalog to order

| Step | In the storefront | Behind the screen |
| --- | --- | --- |
| **Find a part** | Search, filter, sort and page through products. | [Products controller](SL_API/Controllers/ProductsController.cs) |
| **Build a basket** | Review items and totals before checkout. | [Basket storage](Infrastructure/Data/BasketRepository.cs) |
| **Check out** | Enter a delivery address, select delivery and submit the order. | [Checkout flow](client/src/app/checkout) |
| **Review orders** | Sign in to see order history and open an individual order. | [Orders controller](SL_API/Controllers/OrdersController.cs) |

The checkout submits an order for the selected delivery option. Card processing is outside the scope of this demo.

## Local development

This repository continues the archived thesis project. The current [Angular client](client/package.json) uses Angular 22, and the [API](SL_API/SL_API.csproj) targets .NET 10.

| Component | From the repository root |
| --- | --- |
| API | `dotnet run --project SL_API` |
| Storefront | In `client/`, run `npm ci` and then `npm start`. |

The [Angular development server](client/angular.json) expects local HTTPS certificates. Check that setup before starting the storefront.

## How it was built

The [Angular routes](client/src/app/app-routing.module.ts) group the shop, basket, checkout and account screens. ASP.NET Core controllers use [domain interfaces](Core/Interfaces), with Entity Framework Core and SQLite in [Infrastructure](Infrastructure).

[Development workflow](https://github.com/MiloshMilinkov/claude-workflow)

## License

Copyright © 2024-2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
