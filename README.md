# Nosana Support Assistant (Nosa) — Feedback Submission

**Bounty:** Provide Feedback on our new Support Assistant Nosa (Superteam Earn)
**Discord username:** hasan_1982

I asked Nosa three real questions in the Nosana Discord server (`#ask-nosa`), rated each answer with the "Rate Nosa" button, and wrote the feedback below. Screenshots of all three rated conversations are in this repo.

---

## Conversation 1 — Legacy staking unstake (rated 5/5)

**My question:** how to unstake from legacy staking now that rewards have ended.

**Feedback:** Perfect answer. It correctly stated that legacy staking rewards ended on November 28, 2026, cited the official NNP-1 update, explained that I must initiate the unstake myself, and that tokens stream back linearly over the chosen unstaking duration (not all at once). It also linked the staking dashboard and the docs. Accurate, current, and complete.

![Conversation 1 — legacy staking](screenshots/q1-staking.jpg)

---

## Conversation 2 — Running Ollama 24/7 (rated 5/5)

**My question:** how to run an Ollama model 24/7 on Nosana.

**Feedback:** Excellent answer. It correctly told me to use a deployment instead of a one-shot job, explained SIMPLE-EXTEND as the reliable strategy today and correctly noted INFINITE is still marked coming soon in the docs, explained how timeout works, how funding and the shared vault work, and added practical tips I did not ask about but needed: the health check on port 11434 and the up to 15-minute startup wait. Accurate, detailed, and well linked.

![Conversation 2 — Ollama 24/7 (1)](screenshots/q2-ollama-1.jpg)
![Conversation 2 — Ollama 24/7 (2)](screenshots/q2-ollama-2.jpg)
![Conversation 2 — Ollama 24/7 (3)](screenshots/q2-ollama-3.jpg)

---

## Conversation 3 — RTX 4090 host rig check (rated 4/5)

**My question:** does my RTX 4090 rig (16 GB RAM) qualify as a Nosana host?

**Feedback:** Very good answer. It correctly said the rig does not quite qualify, identified RAM as the only hard gap (16 GB vs 24 GB VRAM), and — most importantly — flagged that Nosana's own docs contradict each other: older docs list a flat 12 GB RAM and 256 GB storage minimum, while the current requirements are RAM equal to VRAM and 1 TB NVMe. It also correctly noted Windows/WSL2 is no longer supported and gave one clear upgrade. One gap: it called 100/50 Mbps 'exactly the absolute minimum', but the November 2026 blog sets 250 down / 100 up as the minimum for GPUs over 24 GB VRAM (rising to 500/200), so 100/50 is below the current bar for a 4090-class rig, not just tight. It also did not mention the onboarding benchmark or that passing it does not automatically grant Premium status.

![Conversation 3 — RTX 4090 rig (1)](screenshots/q3-rig-1.jpg)
![Conversation 3 — RTX 4090 rig (2)](screenshots/q3-rig-2.jpg)
