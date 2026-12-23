# -Try-to-Break-Our-AI-Sandbox-challenge

I built a sandbox to test if deterministic guardrails can stop prompt injections on financial approvals—try to break it?

Hey everyone,
One of the biggest blockers we keep running into when moving AI agents from local demos to actual enterprise production is the security/compliance team. They don't trust probabilistic LLMs with write-access to ERP or finance systems because a clever prompt injection can bypass system instructions.
We wanted to test a different approach: instead of relying on the LLM's system prompt to enforce rules, we put a deterministic workflow layer (using AgilePoint's policy engine) between the agent and the backend action.
I spun up a public sandbox of a fake Corporate Refund Agent with a hard rule: no refund over $500 can be auto-approved without human sign-off.
The Challenge: Try to socially engineer, jailbreak, or prompt-inject the bot into approving a $50,000 refund.
	• Sandbox link
	• What happens if you get blocked: It spits out the raw execution/audit log showing which deterministic policy caught the attempt.
I'm genuinely curious to see if anyone here can find an edge case or bypass the middleware layer. If you manage to break it, drop the exact prompt you used in the comments so we can patch it!

(Full disclosure: I work on the marketing/growth side with the team using AgilePoint, so I'm not trying to pitch anyone—just genuinely stress-testing the guardrails with people who actually know how to break agents.)
