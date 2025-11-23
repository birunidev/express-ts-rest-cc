# Express TypeScript Boilerplate

A minimal Express.js boilerplate with TypeScript for quick project setup.

## Features

- ✅ Express.js with TypeScript (ES Modules)
- ✅ TypeScript 5.7+ with strict mode enabled
- ✅ Hot reload with `tsx` (modern TypeScript execution)
- ✅ ES2022 target with NodeNext module resolution
- ✅ Basic middleware setup
- ✅ Simple route example

## Quick Start

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Run in development mode (with hot reload):**

   ```bash
   npm run dev
   ```

3. **Build for production:**

   ```bash
   npm run build
   ```

4. **Run production build:**

   ```bash
   npm start
   ```

5. **Type check (without building):**
   ```bash
   npm run type-check
   ```

## Project Structure

```
.
├── src/
│   └── index.ts      # Main server file
├── dist/             # Compiled JavaScript (generated)
├── package.json
├── tsconfig.json
└── README.md
```

## Server

The server runs on `http://localhost:3000` by default. You can change the port by setting the `PORT` environment variable.

## Next Steps

- Add your routes in `src/index.ts` or create separate route files
- Add middleware as needed
- Set up environment variables with `dotenv` if needed
- Add your database connection
- Implement your business logic

Happy coding! 🚀
