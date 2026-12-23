# Skill: Safe exchange key setup

Help the owner create an API key safely. The owner creates the key; you never see it.

## Before you start
The owner needs an exchange account and access to its API settings page.

## Steps
1. Open the exchange's **API** settings page.
2. Create a new key with **trade** permission only. Leave **withdraw** off.
3. If the exchange offers an **IP allowlist**, add only the approved network address.
4. Store the key and secret as environment variables or in the app's secret feature.
5. Check: a read-only balance or account check works, and no withdrawal is possible with that key.

## Common mistakes
- Turning on withdrawal permission. Turn it off.
- Pasting the key into chat. Don't. Store it instead.
- Using a main wallet's private key. Use an agent or API key.
