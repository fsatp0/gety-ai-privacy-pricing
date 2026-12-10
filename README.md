# Is Gety AI Safe? What Stays on Your Disk, What Reaches PostHog, and What an AI Tool You Authorize Can Actually Read (Plans, Prices, Refund Rules)

Gety's core work — indexing, full-text search, semantic search, OCR — runs on your own machine, and the company states that your file contents, file names and file paths never reach its servers. That claim is consistent across its privacy documentation, its FAQ, its terms of service and its privacy policy, and the offline behaviour is something you can test yourself in about two minutes.

The risk sits one step further out. When you connect an AI tool, three things decide whether your files stay put: which tool you connect, which sharing mode you chose the first time it asked, and whether that tool also has direct file access outside Gety.

Those are the three layers worth keeping apart, because "is Gety safe" has a different answer for each: the local core, the product telemetry that does leave your machine, and the AI integration boundary.

> **Short version for the decision-makers:** start on the free tier and let it index your disk before paying anything. Pro removes the monthly caps on file search, AI integrations and connectors, at roughly $6/month on annual billing (about $72/year) or $169 once for the lifetime licence. 👉 [Check Gety's current plans and start with the free tier](https://gety.ai/?via=li-wen)

## Plans and prices at a glance

Gety sells a free tier plus Pro on monthly, yearly and lifetime terms. The functional difference between free and Pro is volume, not features: the free tier caps file search, AI integrations and connectors each month, and the caps reset on a set date.

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Local indexing, full-text and semantic search, OCR, file preview; monthly caps on file search, AI integrations and connectors | $0 | — | [ Get the free tier](https://gety.ai/?via=li-wen) |
| **Pro, yearly** | Unlimited file search, AI integrations and connectors | ≈$6/month, about $72 per year | Auto-renews yearly | [ Start a yearly Pro plan](https://gety.ai/?via=li-wen) |
| **Pro, monthly** | Same as yearly, shorter commitment | Monthly rate shown at checkout | Auto-renews monthly | [ Check the monthly rate](https://gety.ai/?via=li-wen) |
| **Pro, lifetime** | Same features, one payment | $169 one-time | No renewal | [ Buy the lifetime licence](https://gety.ai/?via=li-wen) |

Prices are in US dollars. Confirm the live figure at checkout: Gety's terms say prices can change, and an existing subscription only sees the new price at its next renewal.

The lifetime maths is straightforward. At $169 against roughly $72 a year, the one-time licence breaks even around the 28-month mark. If you expect to still be using this in three years, lifetime is cheaper; if you're testing whether a local index fits your workflow at all, the free tier answers that for nothing.

## What stays on your computer

The indexing, the search queries and the OCR all run locally. Gety reads your PDFs, Word files, spreadsheets, slides, text and Markdown files and images on your own disk, stores the search index in a local database, and does not sync that index to a cloud account. You can search and index with the network off. The OCR engine is built in rather than a third-party API call, which matters if you scan contracts or invoices.

Two practical caveats. The local AI models behind OCR and semantic search download once and then work offline, so the first run needs a connection; cloud AI services and connector updates also need one. And system files and source code sit outside the index, so this is not a replacement for a developer search tool.

The claim that Gety doesn't phone home with your content is the vendor's own account. Nothing in the privacy policy, the FAQ or the terms points to an independent audit, and local index encryption isn't among the security measures the policy lists (it names HTTPS/TLS in transit, access controls, data minimisation and periodic infrastructure review). So verify the part you can verify: disconnect from Wi-Fi, search for a phrase you know is in a document, and watch whether results and previews still come back. If they do, the search pipeline really is local. Whether you trust the vendor beyond that is a judgement about Little Carved LLC, not a technical question.

## What does leave your machine

This is where most "100% local" summaries stop and where the useful detail starts. Three separate streams leave your computer.

### 1. Product telemetry that contains no file data

The desktop app sends usage events to PostHog: which features you open, session length, your Gety version, tied to your account. Crash reports and diagnostics go to Sentry and may include stack traces, error messages, the app state at the time and a small amount of context about what led to the error. The website uses Plausible, which sets no cookies and keeps only aggregate pageviews and referrer data. Payments run through Stripe, and Gety never sees or stores your card details; Stripe sends back billing country, amount and a transaction ID. The newsletter list sits with Brevo, and Discord only if you join the server.

Gety's privacy policy commits to a specific exclusion list: file contents, file names or paths, your search queries inside Gety, content delivered to AI tools you authorise plus those tools' responses, browsing history outside the site, and tracking cookies. If you'd rather not send product analytics at all, the policy says you can email and ask them to stop.

Retention is bounded: PostHog events and Sentry reports up to 12 months, support emails up to two years, billing records up to seven years because tax law requires it, account data until you delete the account and then removal or anonymisation within 30 days.

Worth knowing precisely because it's the kind of thing that makes people feel misled later: "no data uploaded anywhere" refers to files and searches. Usage counters and crash logs are a different category, and they exist.

### 2. Whatever the AI tool asks for, once you authorise it

Gety does not generate answers or summaries from your files, and says there are no plans to add that. To ask questions about your documents you connect an external tool over MCP: Claude, Cursor, ChatGPT or any MCP-compatible client. The interface is local.

Gety's own position is narrow and specific. It does not send your data to any AI provider, does not hold API keys for providers, does not act as a proxy or middleman, and does not store, log or retain the content of those requests on its servers. Its privacy policy states that AI providers such as Anthropic and OpenAI are not service providers it shares data with.

Once content leaves Gety for a tool you authorised, that tool's terms govern what happens next, including whether it forwards the content to its own model provider. Connect a model running on your own machine and nothing goes anywhere. Connect a cloud chatbot and the snippets enter that company's privacy policy.

### 3. The clause about full documents

Marketing material describes Gety returning "only the most relevant snippets". The terms of service are broader: an authorised tool can request "text excerpts, full documents, pages, or other extracts."

Both statements are true at once. Gety returns what the tool asks for, and a well-behaved client asking a narrow question gets narrow passages. But the permission you grant is not limited to snippets, and the terms say so. If your threat model is "no whole document ever leaves this laptop", the safeguard is not Gety's default behaviour — it's which tool you install and what that tool is coded to request.

## The two settings that decide the rest

The first time you connect an AI tool, Gety asks how you want to handle sharing. You can change it later under **Gety → Settings → AI Integrations**.

**Ask every time** fires a system notification on each request. You see the request, click Allow or Don't allow, and the snippets go out or don't. Keep Gety's system notification permission enabled or the prompt can't reach you.

**Always allow** shares without asking.

Always allow is where the honest risk assessment lives. It converts a per-request decision into a standing permission, and any tool you connected can then pull file content whenever it wants, including in the background while you're doing something else. For a locally hosted model the practical cost is zero. For a cloud model it means you've delegated the judgement call to software you didn't write.

There's a second boundary Gety itself admits. Gety can act as a filter: the agent asks Gety for context, Gety returns the relevant passages, and unrelated private material stays out of the model's context window. That filter breaks the moment the same agent also has direct file access on your machine. It can then read files without going through Gety at all, and Gety says plainly that it cannot control that access. If you want the filter, the agent gets Gety and nothing else.

Agents are also autonomous by design. Gety's FAQ notes that an agent may read material you didn't expect, and that if it's using a cloud model, that content may go to the cloud too. The question to ask before enabling one is not "is Gety safe" but "which files can this agent reach, and where does its model run".

👉 [Get Gety and connect it to a model running on your own machine](https://gety.ai/?via=li-wen)

## Where the practical risks actually sit

**Public internet access is not supported.** Gety doesn't allow direct access over the public internet, and its docs tell you not to expose the API or the MCP service to it. If you find a guide explaining how to port-forward Gety, that guide is describing something the vendor doesn't support.

**LAN access is a switch, not a default.** Connecting from a second device requires turning on **Allow LAN Access** under Settings → AI Integrations → Network Access. API and MCP connections both work over LAN, and both still need an API key. Turn it on for a home or office network you control, keep the key private, and leave it off on public Wi-Fi. Reaching Gety across networks is a Tailscale job, and Gety notes it takes some networking experience.

**Connectors widen what's in the index.** Adding Notion or another source means your searchable corpus now includes material governed by someone else's access rules, and each connector runs with the permissions you gave it. Indexing your own disk and indexing your company wiki are different trust decisions.

**Little Carved LLC is a US company.** The terms are governed by Wyoming law, disputes go to Wyoming state or federal courts, and there's a class-action waiver. Accounts require you to be 13 or older. For EU or UK readers, the privacy policy notes that the limited data collected may be processed in the US.

## Who this suits, and who should look elsewhere

It fits well if you run local models, or if your files are the kind you'd rather not paste into a chat window: case files, client contracts, financial models, research notes, medical records. Gety's own examples include building litigation strategy from case files and analysing multiple documents into a report, which tells you who the product is aimed at. The architecture also helps people whose documents are scattered across Desktop, Downloads and four years of project folders, since full-disk indexing is what makes the search useful.

It fits badly in three cases. You want answers and summaries inside the app itself; Gety doesn't generate them and says it won't. You want to search the same library from your phone or across devices through the cloud; there is no cloud search. Or you simply don't want a background indexing service on your machine at all, in which case a folder-scoped search tool will do the job with a smaller footprint.

One expectation to set: first indexing of a whole disk takes a while, depending on file count and hardware. File titles become searchable within about a minute, content and OCR fill in progressively, and you can search whatever has already been processed. Indexing modes let you throttle it to automatic, run at full speed overnight, or pause for an hour, the rest of the day, or until you resume. Once indexed, results typically return in under a second. On Windows, CUDA and Intel NPU acceleration are supported; Apple silicon Macs on macOS 13 or later accelerate automatically.

## Refunds, renewals and what you're actually committing to

Gety offers a **7-day money-back guarantee**, and it applies to new users on their first purchase only. Email within seven days of that purchase. Renewals are excluded. Plan changes are excluded, including moving from a subscription to the lifetime licence. Purchases by anyone who previously held an active licence are excluded. After the window, payments are non-refundable except where law requires otherwise.

Subscriptions auto-renew at the end of each billing period unless you cancel before the renewal date. You can cancel any time in account settings, and access runs to the end of the period you already paid for. A price change doesn't hit an existing subscription until it renews.

Also in the terms: the service is provided "as is", with no warranty that search results or AI outputs are accurate, and total liability is capped at the higher of the amount you paid in the 12 months before a claim or $100. AI output from connected tools is explicitly not legal, medical or financial advice and needs independent verification.

That refund structure is the reason to run the free tier first. Test your actual corpus and your actual hardware before money changes hands, and the seven-day window becomes a safety net rather than your only trial.

👉 [Buy Gety on the official site and use the 7-day first-purchase refund window if it doesn't fit](https://gety.ai/?via=li-wen)

## FAQ

**Does Gety need an internet connection?**
Not for searching or indexing. Local models for OCR and semantic search download once, after which those features work offline. Cloud AI services and connector updates need a connection.

**Do I need an account?**
Core local search doesn't require one. Some features, including paid plans, do require an account, so the two statements you'll see on Gety's site aren't in conflict.

**Can Gety see my search terms?**
The privacy policy says indexing and search happen on your machine and that the company does not see what you search for or which files you have, and lists your in-app search queries among the data it does not collect.

**Is connecting ChatGPT or Claude safe?**
The connection itself is local and Gety doesn't proxy or store the requests. What leaves your machine is what the tool requests, handled under that tool's privacy policy. With Ask every time you approve each transfer; with Always allow you don't. Connecting a model that runs on your computer keeps everything local.

**Who runs Gety?**
Little Carved LLC, a US company based in Wyoming, also behind the Listary file-search utility. Support runs through email and a Discord community.

## Before you install

Match the tool to your actual constraint. If your concern is "no document leaves this laptop", use the free tier, keep AI integrations off or pointed at a local model, and leave Always allow alone. If your concern is "I can't find anything and I want Claude to read it", the free tier will tell you within a day whether the index finds your files, and Pro is worth it only once the monthly caps start biting.

Three things to confirm at checkout: the current price for the tier you want, that you're buying your first licence rather than renewing (the refund only covers first purchases), and whether your workflow needs an agent with direct file access, because that single setting undoes most of the privacy filtering this app provides.

👉 [Start with Gety's free tier and test the local index on your own files](https://gety.ai/?via=li-wen)
