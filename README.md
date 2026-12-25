# Travel Booking Interface — Next.js Application

**Next.js 12 · React · Firebase · SWR · Sass**

A travel-search and booking user-interface project exploring browsing, filtering, and booking flows across travel categories.

## What is in the repository

- React and Next.js pages for home, search results, and confirmation flows
- UI components for establishment listings, date selection, filters, banners, and cards
- Sample flight data and API routes
- Firebase integration and reusable UI elements
- Styling with Sass and toast-based feedback

This repository demonstrates the **application UI and supporting prototype logic**. It should not be represented as a production booking engine or as a connection to real airline ticketing systems.

## Run locally

```bash
git clone https://github.com/GokZ465/bookingApp.git
cd bookingApp
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Some features may depend on external services, configuration or legacy APIs.

## Implementation notes

- Uses Next.js 12 and React 17; modernizing these dependencies would be a valuable next step.
- Separate sample/mock results from live APIs in future iterations.
- Add integration tests for search, date selection and confirmation.
- Review Firebase authorization rules before using any real user information.

## Author

[Gokul Eswaran Sabapathy](https://github.com/GokZ465) · [Portfolio](https://gokz-portfolio.vercel.app/)
