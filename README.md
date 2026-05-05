# thesaurex

Corporate treasury cash-concentration & liquidity management batch.
COBOL (IBM Enterprise COBOL for z/OS, 6.3) + DB2 + VSAM.

## Scope

Operates the bank-side back office for corporate treasury structures:

* **Account hierarchy** — header / sub / participant accounts, multi-tier.
* **ZBA / Target Balance sweeps** — end-of-day movement to/from header,
  configurable target & threshold, multi-currency.
* **Notional pooling** — interest re-allocation over a pool without
  physical movement of funds, BoD/EoD snapshots, benefit redistribution.
* **Intraday liquidity monitor** — peak/floor positions, throughput,
  BCBS 248 indicators (LCR-adjacent, not full LCR).
* **FX revaluation** — pool member balances re-expressed in pool ccy
  for notional interest computation; daily M2M of FX legs.
* **GL hand-off** — double-entry journal feed to general-ledger
  (interest, fees, FX P&L), one batch per pool per business day.
* **Audit & SOX log** — append-only trail of every sweep instruction,
  rate fix, override and operator action.

## Layout

```
src/    COBOL programs            (CBL)
copy/   copybooks                 (CPY)
jcl/    JCL job streams           (JCL)
sql/    DB2 DDL & static SQL      (SQL)
tests/  unit / batch test inputs
docs/   functional notes
```

## Programs

| Program  | Purpose                                                |
|----------|--------------------------------------------------------|
| TXMAIN   | Daily batch driver                                     |
| TXACCT   | Account master maintenance                             |
| TXSWEEP  | ZBA / Target Balance sweep engine                      |
| TXPOOL   | Notional-pooling interest allocator                    |
| TXFXREV  | Multi-currency revaluation                             |
| TXLIQMON | Intraday liquidity indicators                          |
| TXGLPOST | GL journal builder & extract                           |
| TXAUDIT  | Audit-trail writer (VSAM KSDS)                         |
| TXDATE   | Calendar / business-day utility                        |
| TXRATE   | Interest-rate fixing & day-count                       |

## Build

```
JCL/COMPLINK.JCL   compile + link-edit, target = LOADLIB(THESAUR)
JCL/RUNDLY.JCL     daily run (calls TXMAIN)
JCL/RUNEOM.JCL     month-end (fees, GL roll)
```

## Conventions

* Copybooks numeric: `PIC S9(13)V99 COMP-3` for monetary amounts in
  minor-currency units; `PIC S9(7)V9(7) COMP-3` for rates.
* Dates: ISO `YYYYMMDD` PIC X(8) on every record.
* Day-count basis is held per leg: A360, A365, 30/360.
* All monetary rounding is banker's rounding (half-to-even) on the
  smallest minor-currency unit of the leg.
* Multi-currency: ISO 4217 alpha-3, JPY/HUF/CLP carry zero decimals.

## Status

Internal. Not for external distribution.
