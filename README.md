# IEEE RAS INSAT logistics

The robotics chapter of IEEE INSAT lends boards, motors and sensors to its members. This site replaces the messages and spreadsheets: members ask for what they need, the logistics team hands it over and always knows where each piece is.

![The catalogue: boards, motors and other parts](docs/images/catalogue.webp)

## How a loan goes

```mermaid
flowchart LR
  a[Request] --> b[Review]
  b --> c[Set aside for 48 hours]
  c --> d[Handed over]
  d --> e[Returned and checked]
```

People stay in charge: nothing is lent or returned until someone from the team confirms it at the desk.

- **Members** browse the catalogue without an account, and give their name, email and phone to send a request.
- **The Board** reviews requests, hands over and takes back equipment, manages the stock, the projects, the people and the penalties, and runs inventory audits.
- **Some equipment is restricted.** Only two classes can be requested online. The others go through the team.
- **The numbers always add up**: total = available + set aside + borrowed + damaged + in repair + lost. Valuable items also have one record per unit.

![Requests waiting to be handed over](docs/images/requests.webp)

## Run it

You need Node.js 20 or newer.

```bash
npm install
npm run dev            # the pages only
```

With the server, copy `.env.example` to `.env.local`, fill it in, create the tables with `npm run db:migrate`, and run `npm run dev:vercel`.

```bash
npm run format:check && npm run lint && npm run typecheck
npm run test
npm run test:e2e
npm run build
```

Putting it online is explained in [docs/production/deployment.md](docs/production/deployment.md).

## Where things are

| Folder          | Content                                             |
| --------------- | --------------------------------------------------- |
| `src/worker/`   | the server: accounts, permissions, loans, inventory |
| `src/features/` | the pages, one folder per subject                   |
| `drizzle/`      | the changes of the database, in order               |
| `scripts/`      | first administrator, migrations, inventory          |

Built with React, TypeScript, Hono, Turso and Better Auth, on Vercel.
