# listDcaOrders

```typescript
import { listDcaOrders } from '@naviprotocol/astros-dca-sdk'

// Grouped by status
const grouped = await listDcaOrders()
// { active: [...], completed: [...], canceled: [...] }

// Filtered by status
const active = await listDcaOrders({ status: 'active', creator: userAddress })
```
