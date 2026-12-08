---
name: d3store
description: "d3yii2/d3store noliktavas modulis: transakciju (store_transactions Load/Move/Unload, remain_quantity), plūsmas (store_transaction_flow), korekciju (store_fixes), norakstīšanas (store_woff) un papildu atlikumu (store_tran_add) datu modelis, invarianti, repository\\Transactions un Fix API, diagnostikas SQL. Use when writing or debugging code that moves, loads, unloads, writes off or fixes store quantities, or when store balances/transactions look wrong."
---

# d3store — noliktavas transakcijas

Vispārīgās zināšanas par moduli `d3yii2/d3store`. Projekta specifika (kuri objekti glabājas, projekta loģikas klases,
zināmie gadījumi) ir projekta skill, piem. Cewood — `cewood-store`.

## Datu modelis

- **Noliktava / aile:** `store_store` (`company_id`), `store_stack` (`store_id`, `type`, `active`).
- **Atsauces tips:** `store_ref` (`id`, `name`, `class_name`) — kāds objekts glabājas noliktavā.
  Transakcijā `ref_id` → `store_ref.id`, `ref_record_id` → objekta id. `add_ref_id` / `add_ref_record_id` — papildu
  sasaiste (piem., dokuments vai uzdevums, ar kuru veikta darbība). Konkrētās vērtības nosaka projekts.
- **Transakcijas:** `store_transactions` (`d3yii2\d3store\models\StoreTransactions`, konstantes `ACTION_LOAD`,
  `ACTION_MOVE`, `ACTION_UNLOAD`):

  | action   | stack_from | stack_to | quantity        | remain_quantity |
  |----------|------------|----------|-----------------|-----------------|
  | `Load`   | null       | aile     | ievestais       | cik vēl ir šajā ailē no šīs transakcijas |
  | `Move`   | aile       | aile     | pārvietotais    | cik vēl ir mērķa ailē no šīs transakcijas |
  | `Unload` | aile       | **null** | izvestais       | **vienmēr 0** |

  Atlikums ailē = `SUM(remain_quantity) WHERE stack_to = aile` (`Transactions::getStackBalance()`).
- **Plūsma:** `store_transaction_flow` (`prev_tran_id` → `next_tran_id`, `quantity`) — no kuras transakcijas
  atlikuma radās `Move`. Pa `prev` ķēdi var aiziet līdz `Load`.
- **Norakstīšana:** `store_woff` (`load_tran_id` = avota transakcija, `unload_tran_id`, `quantity`) — no kurām
  transakcijām `Unload` paņēma daudzumu.
- **Korekcijas:** `store_fixes` (`transaction_id`, `time`, `user_id`, `quantity` = starpība, `ref_model_id` +
  `ref_model_record_id` = objekts, kam veikta korekcija).
- **Papildu atlikumi:** `store_tran_add` (`transactions_id`, `type_id` → `store_tran_add_type`, `quantity`,
  `remain_quantity`, `ref_record_id`).
- Shēma: `doc/DbSchema.png`.

## Invarianti

1. `Unload`: `stack_to IS NULL`, `remain_quantity = 0`. Atlikumu drīkst mainīt tikai transakcijai ar `stack_to`.
2. `Load`/`Move`: `stack_to IS NOT NULL`, `0 <= remain_quantity <= quantity` (ja nav korekciju).
3. Katram `Move` ir `store_transaction_flow` ieraksti ar `next_tran_id` = šī transakcija; to `quantity` summa parasti =
   `Move.quantity` (sastopami vēsturiski izņēmumi, piem. pēc `moveTransactionAdd` — neuzskati par kļūdu bez citām pazīmēm).
4. Katram `Unload` ir `store_woff` ieraksti; to `quantity` summa = `Unload.quantity` (daži vēsturiski `Unload` bez woff ir).
5. Avota transakcijas `remain_quantity` samazinās tieši par to, kas aizgāja pa flow / woff (un otrādi, dzēšot).
6. Visas darbības ar vairākām tabulām — vienā DB transakcijā (to atver izsaucējs, parasti kontrolieris).

## API (`repository/`)

`d3yii2\d3store\repository\Transactions` (statiskas metodes):

- `load(...)` — `Load` transakcija; `deleteLoad($refId, $refRecordId)`.
- `moveTransaction($time, $stackToId, StoreTransactions $rT, $qty, ...)` — `Move` no konkrētas avota transakcijas
  (samazina `$rT->remain_quantity`, raksta flow). Ja `$rT->stack_to` ir null → `Exception`.
- `moveTransactionAdd(...)` — pievieno daudzumu esošai `Move` transakcijai.
- `moveFifo(...)`, `transactionsMoveFifo(...)` — pārvieto daudzumu no ailes FIFO secībā pa transakcijām ar atlikumu.
- `unLoadFifo(...)`, `unLoadLifo(...)`, `unLoadFifoByTranId(...)`, `writeOff($type, ...)` — izved daudzumu no ailes
  (pa transakcijām ar `stack_to` = aile un atlikumu); `writeOffTran(...)` — viena `Unload` + `store_woff`.
- Dzēšana (atjauno avota atlikumu): `deleteMoveTransaction`, `deleteMoveTransactionByTran` (tikai ja no tās nav
  tālākas plūsmas), `deleteUnload`, `deleteWoffTransactionByTran`.
- `getStackBalance($stackId, ...)`, `getAllStacksBalance()`; `getLoadTran/getMoveTran/getUnLoadTran(...)`.

`d3yii2\d3store\repository\Fix` — `new Fix($transaction)` → `register($qnt, $userId, $refModel)`: uzliek transakcijai
`remain_quantity = $qnt` un ieraksta starpību `store_fixes`. **Nepārbauda** transakcijas tipu — izsaucējam jānodrošina,
ka transakcija ir ar aili (1. invariants).

## Diagnostika

```sql
-- objekta transakciju vēsture
SELECT id, action, tran_time, stack_from, stack_to, quantity, remain_quantity, add_ref_id, add_ref_record_id
FROM store_transactions WHERE ref_id = :refId AND ref_record_id = :id ORDER BY tran_time, id;

-- pārskats pēc tipa (1./2. invarianta pārkāpumi redzami uzreiz) + datu svaigums
SELECT action, stack_to IS NULL no_stack, remain_quantity > 0 has_remain, COUNT(*), MAX(tran_time)
FROM store_transactions GROUP BY 1, 2, 3;

-- Unload ar atlikumu (1. invariants)
SELECT * FROM store_transactions WHERE action = 'Unload' AND remain_quantity <> 0;

-- Move bez plūsmas (3. invariants)
SELECT t.id FROM store_transactions t LEFT JOIN store_transaction_flow f ON f.next_tran_id = t.id
WHERE t.action = 'Move' AND f.id IS NULL;

-- plūsma, norakstīšana un korekcijas ap transakciju
SELECT * FROM store_transaction_flow WHERE prev_tran_id = :id OR next_tran_id = :id;
SELECT * FROM store_woff WHERE load_tran_id = :id OR unload_tran_id = :id;
SELECT * FROM store_fixes WHERE transaction_id = :id;
```

Bojātus datus nelabo ar tiešu SQL — datu migrācija caur modeļiem (skill `yii2-data-migration`), saskaņojot ar lietotāju.

## Papildināšana

Vispārīgus faktus par d3store papildini šajā failā (`vendor/d3yii2/d3store/claude/skills/d3store/SKILL.md`),
projekta gadījumus — projekta skill. Kopiju `.claude/skills/d3store/` atjauno instalators pēc `composer update d3yii2/d3store`.
