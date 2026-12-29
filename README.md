# A scheduled PDF archive for payment operations

Choose a small typed boundary around Infrai instead of keeping a Puppeteer worker alive for one monthly report shape. The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL render the stored PDF and create its schedule, which keeps the handoff understandable for an agent workflow that needs a traceable decision.

`src/run_scheduled_report.ts` is the explanatory entry point: it turns payment events into a report decision, requests the PDF, then registers a monthly URL task. `src/periodic_report.ts` is intentionally smaller and reusable; it owns the risk rule, the audit notification, and Markdown content without knowing about HTTP.

## Run the migration path

Install dependencies, set one environment key, and run the entry point.

```bash
npm install
export INFRAI_API_KEY=your-key
export REPORT_TASK_URL=https://your-service.example/monthly-payment-report
npm run report
```

The expected result is JSON with `action: "archive"`, an audit notification, PDF data, and the scheduler's `job_id`. The example sends PDF generation to `POST /v1/pdf/generate` with `store: true`; the schedule uses `POST /v1/cron/create`. Both calls use explicit methods, decode the `{ok, data, error, metadata}` envelope before deciding on the response, and keep a stable request identifier across retry attempts.

## Verify the decision before cutover

```bash
npm test
npm run typecheck
```

The focused test supplies payment event `pay_901` with risk score `82`. Its expected result is `manual_review`, a review notification, and a Markdown row containing that event. The test is local; the runnable report command uses the environment credential.

## Replacing the browser worker

Puppeteer gives a browser process full control over a page, which is useful for broad visual testing but unnecessary for this fixed audit report. This migration keeps payment classification inside the service and moves document rendering plus scheduling to one API boundary.

Cutover checklist: compare a sampled reporting period with the existing PDF, confirm totals and review notifications, enable the monthly schedule, and record the returned job identifier with the audit trail. Rollback path: disable the new schedule and point the monthly trigger back to the existing Puppeteer worker; the original payment events remain available for replay.

The scheduler task is a URL your operational service exposes. In a deployed service, make that URL invoke the same report function with the period chosen by the scheduler.

## Setting up for real use: Scheduled Fintech PDF Archive

Above is the happy path. The production checklist: The details below apply to Scheduled Fintech PDF Archive.

**Account & key**

**Scheduled Fintech PDF Archive:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Scheduled Fintech PDF Archive: PDF**
- **Scheduled Fintech PDF Archive:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Scheduled Fintech PDF Archive: Scheduled / background work**
- **Scheduled Fintech PDF Archive:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Scheduled Fintech PDF Archive:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
