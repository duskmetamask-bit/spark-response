# Spark Response — Convex Schema

This schema sits in EMVY's main Convex project (`emvy` at dashboard.convex.dev) or can be deployed as a standalone project for this build.

## Schema (convex/schema.ts)

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // Inbound calls handled by the VAPI phone agent
  calls: defineTable({
    vapiCallId: v.string(),                   // VAPI call ID
    callerName: v.string(),                   // Captured name
    callerPhone: v.string(),                  // Captured phone
    jobAddress: v.string(),                   // Street address of the job
    problemDescription: v.string(),           // What's wrong
    timing: v.union(
      v.literal("emergency"),
      v.literal("today"),
      v.literal("this_week"),
      v.literal("flexible")
    ),                                        // When they need it
    source: v.string(),                       // How they heard about the business
    outcome: v.union(
      v.literal("lead_captured"),
      v.literal("caller_hung_up"),
      v.literal("voicemail"),
      v.literal("wrong_number"),
      v.literal("unqualified")
    ),                                        // Call outcome
    durationSeconds: v.number(),              // Call duration
    transcript: v.string(),                   // Full transcript
    recordingUrl: v.optional(v.string()),     // Recording URL from VAPI
    smsSent: v.boolean(),                     // Was confirmation SMS sent?
    ownerNotified: v.boolean(),               // Was owner notified via Telegram?
    createdAt: v.number(),                    // Unix timestamp ms
  })
    .index("by_created_at", ["createdAt"])
    .index("by_phone", ["callerPhone"])
    .index("by_outcome", ["outcome"]),

  // SMS/Telegram notifications sent
  notifications: defineTable({
    callId: v.id("calls"),
    channel: v.union(v.literal("sms"), v.literal("telegram")),
    recipient: v.string(),                    // Phone number or Telegram chat ID
    messageBody: v.string(),                  // What was sent
    delivered: v.boolean(),                   // Did it deliver?
    createdAt: v.number(),
  })
    .index("by_call", ["callId"])
    .index("by_created_at", ["createdAt"]),
});
```

## Usage

This enables:
1. All calls logged with full details
2. Quick lookup by phone number (returning customer detection)
3. Dashboard queries filtered by outcome (missed vs captured)
4. Notification delivery tracking

## Deploy

On your authenticated machine (not VPS — needs browser auth):
```bash
cd /path/to/project
npx convex dev
```

The Convex deployment URL will be printed after setup. Add it as:
- `NEXT_PUBLIC_CONVEX_URL=<url>` for the dashboard frontend
- `CONVEX_DEPLOYMENT_URL=<url>` for VAPI webhook integration
