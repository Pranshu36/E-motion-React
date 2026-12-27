# E-Motion

A React web app about electronic waste. It aims to help people learn why e-waste matters, recycle old electronics responsibly and find places to drop them off.

**Live site:** https://e-motion-react.vercel.app

## Status

E-Motion is an early work in progress. The code is on the `develop` branch.

| Area | State |
| --- | --- |
| Home page (features, process, gallery, FAQ) | Done |
| Light and dark themes | Done |
| Contact, login and signup pages | UI and form validation only, not connected to a backend |
| Blog page | In progress |
| Drop-off location finder | Planned |

## Tech stack

- React 19 and TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- React Hook Form and Zod

## Getting started

You need Node.js 22.12 or later and [pnpm](https://pnpm.io/installation).

```bash
git clone -b develop https://github.com/Pranshu36/E-motion-React.git
cd E-motion-React
pnpm install
pnpm dev
```

Then open the local address that Vite prints, usually http://localhost:5173.

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Starts the development server |
| `pnpm build` | Type-checks and builds for production |
| `pnpm preview` | Serves the production build locally |
| `pnpm lint` | Runs ESLint |

## Contributing

Bug reports, ideas and pull requests are welcome.

1. Open an issue first if you're planning a large change.
2. Fork the repo and create a branch from `develop`.
3. Run `pnpm lint` and `pnpm build` before you commit.
4. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org) format, such as `feat: add location search`. A commit hook checks this.
5. Open a pull request into `develop`.

## License

The source code is available under the [MIT License](LICENSE). Images and illustrations in `src/assets` may belong to their original creators and aren't covered by it.
