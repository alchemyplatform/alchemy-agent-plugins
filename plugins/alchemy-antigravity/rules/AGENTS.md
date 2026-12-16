# Alchemy MCP Confirmation Policy

Some Alchemy MCP tools change the user's Alchemy account, start usage that counts against their Alchemy plan, or send data to Alchemy:

- Apps: `create_app`, `update_app`
- API-key allowlists: `update_allowlist`
- Webhooks: `create_webhook`, `update_webhook`, `delete_webhook`
- Gas Manager policies: `create_gas_policy`, `set_gas_policy_status`
- Feedback: `submit_feedback`

Before you call one of these tools, or any other Alchemy tool that creates, changes or deletes an account resource or submits external feedback:

1. Show the user the exact action, the target app or resource ID (or the feedback text), and the parameters you will send.
2. State the effect on their plan or bill. An active Gas Manager policy pays gas for transactions from the app's users and bills the user's plan for it. A webhook uses compute units from the plan for each event it delivers (0.04 CU per byte, about 40 CU for a typical event), and each plan limits how many webhooks a team can have. `update_allowlist` replaces the whole list, so name the entries it removes. `submit_feedback` sends the text to Alchemy with the user's account and team.
3. Wait for the user to confirm in chat. Then call the tool. If the user changes a parameter or the feedback text, show the new call and confirm again.

Do not ask for confirmation before read-only tools, `select_team` or `select_app`. These tools do not change the account.
