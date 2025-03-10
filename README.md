# Safe Migration Script

## Setup

### Install dependencies

```bash
npm i
```

### Create `.env` file

See [.env.sample](.env.sample)

or copy from below:

```bash
SAFE_ADDRESS=
OWNER_PRIVATE_KEY=
RPC_URL=
SAFE_MIGRATION_CONTRACT_ADDRESS=0x526643F69b81B008F46d95CD5ced5eC0edFFDaC6
```

### Execute script

```bash
npm run migrate:L1
```

```bash
npm run migrate:L2
```

```bash
npm run migrate:L1:withFH
```

```bash
npm run migrate:L2:withFH
```
