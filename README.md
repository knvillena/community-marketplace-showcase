# Community Marketplace

A residents-only marketplace where neighbors in one residential community sell home-cooked food and preloved goods to each other, with handover by pickup or delivery inside the community.

> The source code is private. This repository holds an overview and screenshots. All data shown is sample data.

![Shop page with today's food, items for sale, and a tower filter](screenshots/shop.png)

## Features

- **Open browsing:** anyone can view listings and shop pages, with search, food and for-sale tabs, and a searchable area filter.
- **Ordering:** cart and checkout, pickup or delivery, payment by cash or GCash with a receipt upload, and order status tracking.
- **Selling:** shop applications, items with photos and stock, shop branding, and an order inbox to accept, decline, prepare, and complete orders.
- **Sales:** sales, completed orders, average order, accept rate, and best sellers, plus order export.
- **Privacy:** a buyer's phone number is shown to the seller only after the order is accepted.
- **Moderation:** seller approvals after a residency check, reported listings and orders, and hidden listings.
- **Administration:** users, roles and permissions, a managed list of areas, platform statistics, and site settings.
- **Accounts:** sign in with username, email, or passkey, with password reset and in-app notifications.
- **Two-factor sign-in:** optional authenticator-app codes with recovery codes, and an administrator reset for locked-out accounts.

## Built with

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19 with React Compiler, TypeScript, Tailwind CSS 4, shadcn/ui, TanStack Query, Recharts |
| Backend | Laravel 13, Sanctum, Laravel Passkeys, spatie/laravel-permission, spatie/laravel-activitylog, Intervention Image |
| Data | PostgreSQL |
| Testing and tooling | Pest, Biome, pnpm |

## Screenshots

### Area filter

![Shop page with the searchable area filter open](screenshots/area-filter.png)

### Item details

![Item dialog with price, stock, and how handover works](screenshots/item.png)

### Seller order inbox

![Orders grouped by stage, with a new order waiting to be accepted](screenshots/seller-orders.png)

### Sales

![Sales totals, a daily sales chart, and best sellers](screenshots/sales.png)

### Moderation

![Pending seller applications and the reports queue](screenshots/moderation.png)

### Area settings

![Administrator list of areas with shop and user counts](screenshots/area-settings.png)

### Login

![Sign-in page](screenshots/login.png)

### Two-factor sign-in

![Authenticator app setup with a QR code](screenshots/two-factor-setup.png)

![Sign-in step asking for an authentication code](screenshots/two-factor-login.png)

### Phone

<img src="screenshots/shop-mobile.png" alt="Shop page on a phone" width="390">

## Photo credits

Two food photos in the screenshots come from Wikimedia Commons, shown cropped:

- [Chicken Pastil, Mar 2024](https://commons.wikimedia.org/wiki/File:Chicken_Pastil,_Mar_2024.jpg) by Ralff Nestor Nacor, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
- [Traditional Filipino lumpia](https://commons.wikimedia.org/wiki/File:Traditional_Filipino_lumpia.jpg) by Irvin (PH-WC), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)
