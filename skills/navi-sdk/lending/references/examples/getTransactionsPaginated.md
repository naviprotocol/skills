# getTransactions — Cursor-Based Pagination

Fetch transaction history with cursor-based pagination for loading more results.

```typescript
import { getTransactions } from '@naviprotocol/lending'

// First page
const { data: transactions, cursor } = await getTransactions(userAddress)

console.log(`Found ${transactions.length} transactions`)

// Load next page using cursor
if (cursor) {
  const { data: nextPage, cursor: nextCursor } = await getTransactions(userAddress, { cursor })
  console.log(`Next page: ${nextPage.length} transactions`)
}
```
