# Car Marketplace

An online marketplace for listing, browsing and managing car listings. Built with React + Vite and styled with Tailwind CSS. This README documents how to run the project locally, the technologies used, folder layout, and contribution guidelines.

**Demo**

- **Local (recommended):** Run the app locally (see Getting started). After installing dependencies start the dev server and open `http://localhost:5173`.
- **Deployed:** Live demo is available at `https://carmarketplacewebappmain.vercel.app` (deployed on Vercel; project contains `vercel.json`).

**Features**

- **List cars**: Add new car listings with images and details.
- **Search & Filters**: Browse and search listings by category or attributes.
- **Listing details**: Rich listing pages with image gallery, specifications, pricing and owner details.
- **User profile**: Manage your listings and view messages/inbox.
- **Image upload**: Upload and preview listing images before submitting.
- **Auth & Chat (integrations)**: Uses Clerk for authentication and Sendbird UI kit for chat (optional/replaceable).
- **Responsive UI**: Components built with Tailwind CSS and responsive utilities.

**Technologies Used**

- **Frontend**: React, Vite, Tailwind CSS, Radix UI primitives, React Router, Embla Carousel, Sonner (toasts), React Icons.
- **State & UI helpers**: `clsx`, `class-variance-authority`, `tailwind-merge`.
- **Authentication & Chat**: `@clerk/clerk-react`, `@sendbird/uikit-react` (used where integrated).
- **Media & utilities**: `firebase` (for uploads or other Firebase services), `moment`.
- **Backend / Data**: `drizzle-orm`, `drizzle-kit` and `@neondatabase/serverless` are included for database migrations and serverless DB (if you use Neon/Drizzle for a backend).
- **HTTP & utils**: `axios`, `dotenv`.

You can find the full dependency list in `package.json`.

**Project Structure**

Top-level layout (key files/folders):

- `src/` - Application source code.
	- `main.jsx` - App entry.
	- `home.jsx`, `contact.jsx` - Main pages.
	- `add-listing/` - Pages and components for adding listings.
	- `listing-details/` - Dynamic route for listing detail pages.
	- `profile/` - User profile and listing management.
	- `search/` - Search and category pages.
	- `Shared/` - Shared components, fake data and utilities.
	- `components/` - Reusable UI components (Header, Footer, Hero, etc.).

- `configs/` - Configuration files (example: `firebaseConfig.js`, `schema.js`).
- `public/` - Static public assets.
- `drizzle.config.js` - Drizzle ORM configuration for DB (if used).
- `vite.config.js` - Vite configuration.

Detailed folder explanation (high level)

- `src/add-listing/` - Contains the add-listing page (`index.jsx`) and local form components like `InputField.jsx`, `UploadImages.jsx`, `DropdownField.jsx` used to create listings.
- `src/listing-details/` - Per-listing pages under `[id]/index.jsx` and supporting components such as `ImageGallery.jsx`, `Pricing.jsx`, `Specification.jsx`, and `OwnersDetail.jsx`.
- `src/profile/` - User dashboard and pages to manage your listings and see inbox messages.
- `src/search/` - Search UI including category pages.
- `src/Shared/` - Shared JSON data (`carDetails.json`, `features.json`) and helper components like `CarSpecification.jsx`.
- `src/lib/utils.js` - Utility functions used across the app.

**Getting Started (Local Development)**

Prerequisites:

- Node.js (v18+ recommended) and `npm` or `pnpm`/`yarn`.

Steps:

1. Clone the repo:

```bash
git clone https://github.com/durgendra-11/Car_Marketplace.git
cd Car_Marketplace/Car_Marketplace
```

2. Install dependencies:

```bash
npm install
# or `pnpm install` / `yarn`
```

3. Create environment variables.

- Copy or create a `.env` file at project root and set values required by the app (for example `VITE_FIREBASE_API_KEY`, Clerk keys, Neon DB URL, etc.). Some config is visible in `configs/firebaseConfig.js` and `drizzle.config.js`.

4. Start the dev server:

```bash
npm run dev
```

5. Open the app in your browser at `http://localhost:5173`.

Build for production and preview:

```bash
npm run build
npm run preview
```

Database / migrations (optional):

- Drizzle / Neon helpers are present. Use `npm run db:push` to push schema changes and `npm run db:studio` to run Drizzle Studio (if configured and you have DB credentials set in environment variables).

**Environment variables & secrets**

- This project expects env variables for services like Clerk, Firebase, and the database. Check `configs/` for examples and add a local `.env` with `VITE_*` prefixed keys for client-safe variables.

**Contributing**

- Fork the repo and open a pull request with a clear description.
- Run `npm run lint` and ensure no lint errors before submitting.
- If you add features, include or update README sections and minimal tests or usage notes.

Suggested workflow:

```bash
git checkout -b feat/your-feature
# implement changes
npm install
npm run dev
# open PR when ready
```

**License**

This project is licensed under the MIT License — see the `LICENSE` file at the repository root for the full text.

**Author**

- Repository owner: `durgendra-11` (update author details as desired).

---
