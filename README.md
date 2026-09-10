# Sovereign Claw — AEGIS-7 Deployment Agent

**Build:** SOV-OW-001 | **Principal:** shalominattii-us | **Protocol:** Overwatch

Claw is the delegated-authority deployment agent for the Sovereign stack.
Claw proposes. The principal approves or denies. No action happens without authorization — this is not automation, it is delegated authority with veto power.

## Authorization Tiers

| Tier | Claw Action | Principal Role | Example |
|------|-------------|----------------|---------|
| GREEN | Autonomous | None — Claw executes | Log rotation, status checks, ping tests |
| YELLOW | Proposed | Approve with keyword | `EXECUTE` — Claw proceeds |
| RED | Locked | Biometric + spoken passphrase | `SOVEREIGN MANDATE` — overrides all |
| BLACK | Forbidden | NULL only | Financial disbursement, treaty dissolution, sanctions |

Full protocol: [Sovereign_Claw_Overwatch_Protocol.md](Sovereign_Claw_Overwatch_Protocol.md)

## Package Contents

| Path | Purpose |
|------|---------|
| `claw-brain/system_prompt.txt` | Agent system prompt — grants Claw deployment authority |
| `claw-brain/memory.json` | Persistent agent memory seed |
| `deploy-scripts/AEGIS7-Deploy.ps1` | AEGIS-7 deployment script (Windows / ROG Ally X) |
| `instructions/DEPLOY.md` | Full deployment guide for bot integration |

## Deploy

See [instructions/DEPLOY.md](instructions/DEPLOY.md). Speak. Claw executes. You authorize. Claw deploys.
