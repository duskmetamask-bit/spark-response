# Spark Response — Build State

## Status: Planning → Ready for Reviewed

### What's Done
- Landing page: deployed at `https://spark-response.vercel.app` (HTTP 200)
- LP includes: hero, live call demo animation, how-it-works, pricing ($349/mo), CTA
- VAPI agent instructions: `vapi-agent/agent-prompt.md`
- Convex schema: `convex/SCHEMA.md`

### What Remains (for VAPI + Convex Integration)

| Item | Priority | Who | Status |
|------|----------|-----|--------|
| Deploy Convex schema | High | Dusk (needs browser auth for `npx convex dev`) | Not started |
| Create VAPI agent in dashboard | High | Dusk (retellai.com or vapi.ai dashboard) | Not started |
| Wire VAPI webhook → Convex | High | Cartz | Not started |
| Wire owner Telegram notification | Medium | Cartz | Not started |
| Wire SMS confirmation to caller | Medium | Cartz | Not started |
| Add Convex call-log dashboard page | Medium | Cartz | Not started |
| Set up Cal.com booking integration | Low | Cartz | Not started |
| Update pricing to Cal.com link | Low | Cartz | Not started |
| Connect real phone number | Low | Dusk/Client | Not started |

### VAPI Setup Commands

```bash
# When ready to wire VAPI to Convex:
# 1. Set webhook URL in VAPI dashboard to:
#    https://glad-camel-940.convex.cloud/api/mutations/vapi:process_call

# 2. Create convex/vapi.ts with the webhook handler
```

### Repo
- GitHub: `duskmetamask-bit/spark-response`
- Vercel: `spark-response.vercel.app`
- Convex: TBD (needs `npx convex dev` on local machine)
