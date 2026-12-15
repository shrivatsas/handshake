# Handshake

A take-home project from Upwright for the full-stack engineering role. You build two small pieces of software that have to agree with each other, then walk us through them on a 90-minute call with both co-founders.

The name is the point: the interesting part is the contract at the boundary between the pieces, not either piece alone.

## The scenario

You are building for the head of operations at a fund administrator. Each quarter her team receives partner capital account statements from many sources, in inconsistent formats. She wants the key figures in structured form, with the source page or cell for every figure, and a person reviewing anything doubtful before it is relied on.

She is not technical. You will explain your work to her at the end.

## What you build

Two pieces. Each runs on its own, and they talk to each other through a contract you design.

**Piece 1: Extraction service** (Python back end, any framework)

- Accepts an uploaded document and returns commitment, contributions, distributions and NAV.
- Every fact carries a normalised value and unit, a citation (page, or sheet and cell), a confidence, and flags for conflicts between documents and for anything suspicious.
- Stores each reviewer decision.

**Piece 2: Review desk** (web front end; React suggested, any stack is fine)

- Uploads a document through the service.
- Shows each value beside its citation, and surfaces flagged and conflicting values.
- Lets a person accept or correct a value. The decision is posted back to the service, and the desk then shows the stored state.

**The contract between them**

- Write it first (OpenAPI or a JSON schema) and commit it before the code.
- Keep it in sync as you build.
- Include at least one automated test that crosses the boundary, for example: upload, extract, correct, read back.
- Each piece must run on its own. Your README gives one command to run both together.
- Any datastore is fine, including a JSON file or SQLite.

AI coding tools and any LLM API are allowed. We are testing whether you understand what you ship.

## Inputs

Two synthetic documents in [`samples/`](samples/), with the same underlying data in different templates:

- `Capital_Account_Statement_Q3_2026.pdf`
- `Investor_Report_Q3_2026.xlsx`

All data is synthetic. Treat the documents the way you would treat real client documents.

## Timeline

- **48 hours** from the email that sent you this link. We expect **about four to five hours** of work. Submitting less is fine; we score judgement on what you left out and why.
- **About hour 24**, we email a change request from the client. Reply with your questions or stated assumptions, and say which piece and which part of the contract would change. You do not have to build it before the call, but we will ask you to build it live on the call. We notice whether you reply without being chased.
- Clarifying questions about this brief are welcome by email at any time.

## One outreach step

Message one working practitioner (analyst, associate or fund operations professional at a private-markets firm) and ask what they check first when a capital account statement arrives. Put their reply, or a log of your attempts, in your write-up.

## What to hand in

Reply to the email that sent you this link with:

1. A repository link (or links) with both pieces and the contract.
2. A **3-minute screen recording** explaining the build to a non-engineer.
3. A **one-page write-up** (a template is in [`SUBMISSION.md`](SUBMISSION.md)): what broke, what you would do next, which parts the AI wrote, how you checked the output, what broke at the boundary between the pieces, and the outreach result.

## Not asked for

Visual polish, sign-in, deployment. Deployment is a bonus.

## API costs

We reimburse model API spend up to INR 2,000. Send a usage screenshot with your submission.

## What happens next

A 90-minute call with both co-founders. Expect to demo your work to someone playing the client, defend a few decisions in your code, change your own code live, and talk about what you want from the next two years.

## What we look at

Correctness on the documents, how well the two pieces agree on a contract and keep to it, whether every value links back to its source, how you handle the change request, the evidence that you checked your own output, how clearly you explain it to a non-engineer, and the outreach attempt.

## Licence

[MIT](LICENSE). The sample documents are synthetic and describe no real fund, investor or agreement.
