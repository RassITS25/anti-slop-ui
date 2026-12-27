# Before & After: De-Slopifying Without Stripping Functional Signals

This example refactors a slop-laden invoice & reconciliation summary component (`InvoiceSummaryCard`). It removes AI visual/copy clichés while **explicitly preserving functional product signals**:
- The red left-border warning stripe on an active overdue alert (`invoice.isOverdue`).
- The state-driven status badge bound to real domain status (`PAID` / `OVERDUE` / `PENDING`).
- `font-mono tabular-nums` on the invoice reference ID and currency amount so columns and digits scan accurately.

---

## Before (AI Slop)

```tsx
// ANTI-PATTERN EXAMPLE: Indigo glow, fake live telemetry, boxes-inside-boxes,
// decorative left stripes, low-contrast thin heading, sparkle/noun-pile copy,
// and an invented benchmark claim.
export function InvoiceSummaryCard({
  invoice,
}: {
  invoice: {
    id: string;
    amount: number;
    status: 'PAID' | 'OVERDUE' | 'PENDING';
    isOverdue: boolean;
    daysOverdue?: number;
  };
}) {
  return (
    <div className="relative overflow-hidden rounded-2xl border border-indigo-500/30 bg-slate-950 p-6 shadow-[0_0_40px_rgba(99,102,241,0.25)]">
      {/* Slop: decorative glow orb */}
      <div className="pointer-events-none absolute -top-20 -right-20 h-48 w-48 rounded-full bg-purple-600/20 blur-3xl" />

      {/* Slop: fake live dot + uppercase eyebrow + meaningless NEW pill */}
      <div className="flex items-center gap-2 text-xs uppercase tracking-widest text-indigo-300">
        <span className="h-2 w-2 animate-pulse rounded-full bg-emerald-400" />
        <span>LIVE WORKSPACE TELEMETRY</span>
        <span className="rounded-full bg-indigo-500/20 px-2 py-0.5 text-[10px]">NEW</span>
      </div>

      {/* Slop: sparkle emoji + thin low-contrast noun-pile heading */}
      <h2 className="mt-2 text-2xl font-extralight text-white/70">
        ✨ Next-Gen Autonomous Financial Reconciliation Hub
      </h2>
      <p className="mt-1 text-xs text-slate-400">
        Trusted by 12,000+ finance teams to save ninety-four percent of close time.
      </p>

      {/* Slop: boxes-inside-boxes + arbitrary colored left stripes + monospace labels */}
      <div className="mt-4 grid grid-cols-3 gap-4">
        <div className="rounded-xl border border-slate-800 border-l-4 border-l-indigo-500 bg-slate-900 p-4">
          <span className="font-mono text-xs text-slate-400">INVOICE REF</span>
          <p className="mt-1 font-mono tabular-nums text-lg text-white">{invoice.id}</p>
        </div>
        <div className="rounded-xl border border-slate-800 border-l-4 border-l-purple-500 bg-slate-900 p-4">
          <span className="font-mono text-xs text-slate-400">AMOUNT DUE</span>
          <p className="mt-1 font-mono tabular-nums text-lg text-white">
            ${invoice.amount.toFixed(2)}
          </p>
        </div>
        <div className="rounded-xl border border-slate-800 bg-slate-900 p-4">
          <span className="font-mono text-xs text-slate-400">STATUS</span>
          <span className="mt-1 inline-block rounded bg-amber-500/20 px-2 py-0.5 text-xs font-medium text-amber-300">
            {invoice.status}
          </span>
        </div>
      </div>

      {/* Functional alert, though hardcoded to "14 days" */}
      {invoice.isOverdue && (
        <div className="mt-4 rounded-lg border border-red-500/40 border-l-4 border-l-red-500 bg-red-950/40 p-3 text-sm text-red-200">
          Action required: Payment is 14 days overdue.
        </div>
      )}
    </div>
  );
}
```

---

## After (De-Slopified, Functional Signals Intact)

```tsx
interface Invoice {
  id: string;
  amount: number;
  status: 'PAID' | 'OVERDUE' | 'PENDING';
  isOverdue: boolean;
  daysOverdue?: number;
}

const STATUS_BADGE_CLASS: Record<Invoice['status'], string> = {
  PAID: 'bg-emerald-950 text-emerald-300 border-emerald-800',
  OVERDUE: 'bg-red-950 text-red-200 border-red-800',
  PENDING: 'bg-amber-950 text-amber-200 border-amber-800',
};

const currencyFormatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
});

export function InvoiceSummaryCard({ invoice }: { invoice: Invoice }) {
  const showOverdueAlert =
    invoice.status !== 'PAID' && (invoice.isOverdue || invoice.status === 'OVERDUE');

  return (
    <section className="rounded-lg border border-neutral-800 bg-neutral-950 p-6">
      <div className="flex flex-wrap items-baseline justify-between gap-2">
        <h2 className="text-lg font-semibold text-neutral-100">Invoice summary</h2>
        {/* Preserved: state-driven status badge mapped to real domain state */}
        <span
          className={`inline-flex items-center rounded border px-2 py-0.5 text-xs font-medium ${STATUS_BADGE_CLASS[invoice.status]}`}
        >
          {invoice.status}
        </span>
      </div>

      {/* Flattened: removed inner card boxes, colored decorative stripes, and monospace labels */}
      <dl className="mt-5 grid grid-cols-1 gap-4 border-t border-neutral-800 pt-5 sm:grid-cols-2">
        <div>
          <dt className="text-sm text-neutral-400">Invoice reference</dt>
          {/* Preserved: font-mono for machine/billing identifier */}
          <dd className="mt-1 font-mono text-base font-medium text-neutral-100">
            {invoice.id}
          </dd>
        </div>

        <div>
          <dt className="text-sm text-neutral-400">Amount due</dt>
          {/* Preserved: font-mono + tabular-nums for financial figure alignment */}
          <dd className="mt-1 font-mono text-base font-medium tabular-nums text-neutral-100">
            {currencyFormatter.format(invoice.amount)}
          </dd>
        </div>
      </dl>

      {/* Preserved: semantic red left-border stripe on active error/overdue alert */}
      {showOverdueAlert && (
        <div
          role="alert"
          className="mt-5 rounded-r-md border border-red-900/60 border-l-4 border-l-red-500 bg-red-950/40 px-3.5 py-2.5 text-sm text-red-200"
        >
          {typeof invoice.daysOverdue === 'number'
            ? `Action required: Payment is ${invoice.daysOverdue} days overdue.`
            : 'Action required: Payment is overdue.'}
        </div>
      )}
    </section>
  );
}
```

---

## Anti-Slop Audit Summary (Model Output)
1. **Removed / Avoided:**
   - Removed the indigo/purple glow orb (`blur-3xl`), indigo border shadow, and decorative `border-l-indigo-500` / `border-l-purple-500` card stripes.
   - Removed the fake `animate-pulse` dot, `LIVE WORKSPACE TELEMETRY` eyebrow caps, and static `NEW` pill.
   - Flattened the 3 nested bordered boxes into a single `<dl>` strip separated by spacing and a hairline divider.
   - Replaced the `✨` thin low-contrast noun-pile heading (`font-extralight text-white/70`) with a plain high-contrast heading (`font-semibold text-neutral-100`).
   - Removed the fabricated *"12,000+ finance teams / ninety-four percent"* proof claim and the hardcoded `"14 days"` figure when `daysOverdue` is absent.
   - Switched labels (`Invoice reference`, `Amount due`) from `font-mono` uppercase to readable UI sans-serif.
2. **Preserved Functional Signals:**
   - Kept `border-l-4 border-l-red-500` on the conditional `showOverdueAlert` banner (`role="alert"`) because it signals an actionable overdue error state.
   - Kept state-driven `{invoice.status}` badge styling mapped cleanly to `'PAID' | 'OVERDUE' | 'PENDING'`.
   - Kept `font-mono` on `invoice.id` and `font-mono tabular-nums` on formatted currency so IDs and figures scan cleanly.
3. **Asset & Data Gaps:**
   - None for this component once `daysOverdue?: number` is wired from the API; no external social proof or imagery is required here.
