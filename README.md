# Next.js Vercel App

This is a Next.js application designed for deployment on Vercel, utilizing the App Router feature. The project is structured to include various components, global styles, and API routes.

## Project Structure

```
nextjs-vercel-app
├── app
│   ├── api
│   │   └── hello
│   │       └── route.ts
│   ├── components
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── layout
│   │   │   └── index.tsx
│   │   └── ui
│   │       ├── button.tsx
│   │       └── card.tsx
│   ├── layout.tsx
│   ├── page.tsx
│   ├── metadata.ts
│   └── globals.css
├── lib
│   └── api.ts
├── types
│   └── index.d.ts
├── next.config.js
├── package.json
├── tsconfig.json
├── .eslintrc.json
├── .gitignore
├── vercel.json
└── README.md
```

## Features

- **API Route**: The application includes an API route at `/api/hello` that returns a simple JSON response.
- **Responsive Design**: The application detects the user's device type and renders appropriate views.
- **Reusable Components**: Components such as Header, Footer, Button, and Card are created for better code organization and reusability.
- **Global Styles**: The application applies global styles for a consistent look and feel.

## Getting Started

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd nextjs-vercel-app
   ```

3. Install dependencies:
   ```
   npm install
   ```

4. Run the development server:
   ```
   npm run dev
   ```

5. Open your browser and visit `http://localhost:3000`.

## Deployment

This application is configured for deployment on Vercel. To deploy, simply push your code to the connected Git repository, and Vercel will handle the deployment automatically.

## License

This project is licensed under the MIT License.