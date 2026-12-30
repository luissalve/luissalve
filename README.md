<img src="./assets/miami.jpg" width="100%" alt="A sound wave merges into the Miami skyline, reflected in the water at night.">

<h1 align="center">Luis Monsalve</h1>

<p align="center">
  <strong>Frontier Software Development Engineer</strong><br>
  AI Agents, Developer Tools &amp; Enterprise Platforms<br>
  <a href="https://www.linkedin.com/in/luissalve/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://novaiflow.com/">NovAIFlow</a> &nbsp;·&nbsp;
  English &amp; Spanish
</p>

I build **enterprise platforms, AI agents and developer tools**. I work directly with operations teams from the first design decisions through deployment and production support.

As an **AI Engineer at Xerographic USA**, I connect customer conversations with service records across voice, messaging and email. I also lead **NovAIFlow**, my independent engineering practice in Miami.

## Engineering case studies

These five cases explain design decisions I made in production, how I tested them and what the results tell us. Figures are rounded and client details are omitted.

[Portfolio in English](https://lmonsalveservices.com/#proof) · [Leer en español](https://lmonsalveservices.com/es/#proof)

<table>
  <tr>
    <td width="36%"><a href="./cases/manufacturing.md"><img width="100%" src="./assets/cases/manufacturing.webp" alt="Work Order Drawings case study"></a></td>
    <td width="64%"><strong><a href="./cases/manufacturing.md">Expanding drawing coverage in manufacturing</a></strong><br>I extended the parser to handle inconsistent dimension formats. On the same 1,000+ work order lines, drawing coverage rose from <strong>73% to 94%</strong>.</td>
  </tr>
  <tr>
    <td width="36%"><a href="./cases/migration.md"><img width="100%" src="./assets/cases/migration.webp" alt="Customer Matching case study"></a></td>
    <td width="64%"><strong><a href="./cases/migration.md">Resolving customer identities during migration</a></strong><br>Names, aliases and similarity search linked <strong>about 90%</strong> of historical customer records to companies. Human review and directory updates brought coverage <strong>above 99%</strong>.</td>
  </tr>
  <tr>
    <td width="36%"><a href="./cases/freight.md"><img width="100%" src="./assets/cases/freight.webp" alt="Freight Verification case study"></a></td>
    <td width="64%"><strong><a href="./cases/freight.md">Verifying data integrity in a freight migration</a></strong><br>I checked relationships between shipments, references and trading partners across <strong>hundreds of imported records</strong>. I kept uncertain directory matches separate for review.</td>
  </tr>
  <tr>
    <td width="36%"><a href="./cases/documents.md"><img width="100%" src="./assets/cases/documents.webp" alt="Document OCR case study"></a></td>
    <td width="64%"><strong><a href="./cases/documents.md">Evaluating OCR for operational documents</a></strong><br>I compared five OCR configurations against the same source documents. The fastest option omitted required text, so field completeness drove the selection.</td>
  </tr>
  <tr>
    <td width="36%"><a href="./cases/voice.md"><img width="100%" src="./assets/cases/voice.webp" alt="Voice Handoffs case study"></a></td>
    <td width="64%"><strong><a href="./cases/voice.md">Auditing voice agent reliability</a></strong><br>I compared what agents said with the results their tools returned. Of <strong>1,000+ transcribed calls</strong>, about 1 in 100 had an interruption in at least one tool action.</td>
  </tr>
</table>

## What I build

**Enterprise software** · I design multi-tenant ERP and logistics platforms. In air cargo, I brought reservations, warehouse receiving and billing by air waybill into one system. In manufacturing, I linked estimates to engineering revisions so teams can account for the cost of design changes.

**AI agents and integrations** · I build bilingual voice agents and connect assistants to business systems through the Model Context Protocol (MCP). I use OAuth and application permissions to limit data access to each user’s role. I test call routing and handoffs against the phone system’s responses.

**Engineering tools** · I build tools that give coding agents shared project context and link review decisions to the code revision and test results behind them.

`Python` `TypeScript` `React` `Node.js` `PostgreSQL` `Docker` `AWS` `GitHub Actions`

## Interactive demos

Seven browser demos isolate engineering decisions from larger systems. They use sample data and run without credentials.

<table>
  <tr>
    <td width="42%"><a href="https://luissalve.github.io/agent-review-lab/"><img width="100%" src="https://raw.githubusercontent.com/luissalve/agent-review-lab/main/assets/cover.png" alt="Agent Review Lab. Two branches converge on one approval."></a></td>
    <td width="58%"><strong><a href="https://luissalve.github.io/agent-review-lab/">Agent Review Lab</a></strong><br>Coordinate two simulated coding agents and run real tests in the browser. A late edit makes the previous test run and approval stale, even when the new code behaves the same.<br><br><a href="https://luissalve.github.io/agent-review-lab/">Try the review workflow</a> · <a href="https://github.com/luissalve/agent-review-lab">JavaScript source</a> · EN / ES</td>
  </tr>
</table>

| [Multi-Agent MCP](https://luissalve.github.io/multi-agent-mcp/) | [AI Engineering Cookbook](https://luissalve.github.io/ai-engineering-cookbook/) |
| --- | --- |
| [![A router selects a lookup before sending a note to the writer](https://raw.githubusercontent.com/luissalve/multi-agent-mcp/main/docs/preview.png)](https://luissalve.github.io/multi-agent-mcp/) | [![Compare three sample answers with the terms used to grade them](https://raw.githubusercontent.com/luissalve/ai-engineering-cookbook/main/docs/preview.png)](https://luissalve.github.io/ai-engineering-cookbook/) |
| The router proposes a path. The orchestrator controls tool execution and the context passed to the writer. | Compare scoring rules that can accept incomplete answers, and examine how passage boundaries affect retrieval. |
| [Trace a request](https://luissalve.github.io/multi-agent-mcp/) · [TypeScript source](https://github.com/luissalve/multi-agent-mcp) | [Try the recipes](https://luissalve.github.io/ai-engineering-cookbook/) · [Python and TypeScript source](https://github.com/luissalve/ai-engineering-cookbook) |

| [Quote Revision Lab](https://luissalve.github.io/quote-revision-lab/) | [Voice Handoff Lab](https://luissalve.github.io/voice-handoff-lab/) |
| --- | --- |
| [![Quote Revision Lab interactive demo](https://raw.githubusercontent.com/luissalve/quote-revision-lab/main/assets/preview.png)](https://luissalve.github.io/quote-revision-lab/) | [![Voice Handoff Lab interactive demo](https://raw.githubusercontent.com/luissalve/voice-handoff-lab/main/assets/preview.png)](https://luissalve.github.io/voice-handoff-lab/) |
| Trace cost changes to drawing revisions, rates and quantities. A revised estimate requires a fresh review while the original approval stays intact. | Reviewers can trace each handoff detail to an English or Spanish sample call. Editing the handoff invalidates its approval. |
| [Compare drawings](https://luissalve.github.io/quote-revision-lab/) · [JavaScript source](https://github.com/luissalve/quote-revision-lab) | [Listen to a call](https://luissalve.github.io/voice-handoff-lab/) · [JavaScript source](https://github.com/luissalve/voice-handoff-lab) |

| [Cargo Receiving Lab](https://luissalve.github.io/cargo-receiving-lab/) | [Invoice Match Lab](https://luissalve.github.io/invoice-match-lab/) |
| --- | --- |
| [![Warehouse receiving register and event history](https://raw.githubusercontent.com/luissalve/cargo-receiving-lab/main/assets/preview.png)](https://luissalve.github.io/cargo-receiving-lab/) | [![Payment review showing why a transfer needs a second look](https://raw.githubusercontent.com/luissalve/invoice-match-lab/main/assets/preview.png)](https://luissalve.github.io/invoice-match-lab/) |
| A separate event log lets reviewers reconstruct inventory discrepancies while preserving accepted quantities. | Batch reconciliation flags competing claims on an invoice before proposing any matches. The result stays consistent when rows are reordered. |
| [Explore inventory controls](https://luissalve.github.io/cargo-receiving-lab/) · [JavaScript source](https://github.com/luissalve/cargo-receiving-lab) | [Review payments](https://luissalve.github.io/invoice-match-lab/) · [Python source](https://github.com/luissalve/invoice-match-lab) |

## Motion Studies

<table>
  <tr>
    <th width="50%"><a href="https://luissalve.github.io/motion-studies/halden-peaks/">Halden Peaks</a></th>
    <th width="50%"><a href="https://luissalve.github.io/motion-studies/pelagic/">Pelagic</a></th>
  </tr>
  <tr>
    <td><a href="https://luissalve.github.io/motion-studies/halden-peaks/"><img width="100%" src="https://raw.githubusercontent.com/luissalve/motion-studies/main/docs/assets/halden.webp" alt="A glass tower above a snow-covered valley"></a></td>
    <td><a href="https://luissalve.github.io/motion-studies/pelagic/"><img width="100%" src="https://raw.githubusercontent.com/luissalve/motion-studies/main/docs/assets/pelagic.png" alt="A translucent jellyfish in the sunlit ocean"></a></td>
  </tr>
  <tr>
    <td>Scroll position controls video playback in both directions through an alpine tower.</td>
    <td>A depth-based animation coordinates the scene, lighting and navigation through an underwater descent.</td>
  </tr>
  <tr>
    <td><a href="https://luissalve.github.io/motion-studies/halden-peaks/">Ride to the roof</a> · <a href="https://github.com/luissalve/motion-studies/tree/main/alpine-src">Source</a></td>
    <td><a href="https://luissalve.github.io/motion-studies/pelagic/">Start the dive</a> · <a href="https://github.com/luissalve/motion-studies/tree/main/docs/pelagic">Source</a></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%"><a href="https://luissalve.github.io/motion-studies/synthora/">Synthora</a></th>
    <th width="50%"><a href="https://luissalve.github.io/motion-studies/energy-fibres/">Ambrel Grid</a></th>
  </tr>
  <tr>
    <td><a href="https://luissalve.github.io/motion-studies/synthora/"><img width="100%" src="https://raw.githubusercontent.com/luissalve/motion-studies/main/docs/assets/synthora.webp" alt="An orange plasma ring beside Synthora’s call workflow"></a></td>
    <td><a href="https://luissalve.github.io/motion-studies/energy-fibres/"><img width="100%" src="https://raw.githubusercontent.com/luissalve/motion-studies/main/docs/assets/energy-fibres.webp" alt="Golden fibres trace the flow of solar power in Ambrel Grid"></a></td>
  </tr>
  <tr>
    <td>An interactive voice workflow connects a scheduling conversation to the resulting work order.</td>
    <td>An energy model visualizes how solar production and battery storage affect demand on the grid.</td>
  </tr>
  <tr>
    <td><a href="https://luissalve.github.io/motion-studies/synthora/">Review a call</a> · <a href="https://github.com/luissalve/motion-studies/tree/main/docs/synthora">Source</a></td>
    <td><a href="https://luissalve.github.io/motion-studies/energy-fibres/">Try the model</a> · <a href="https://github.com/luissalve/motion-studies/tree/main/docs/energy-fibres">Source</a></td>
  </tr>
</table>

[Browse the full gallery](https://luissalve.github.io/motion-studies/)

## Inside the code

### [Multi-Agent MCP](https://github.com/luissalve/multi-agent-mcp) · `TypeScript`

The TypeScript implementation separates routing from execution. Tests compare browser routing with the TypeScript parser and replay tool calls against an in-memory MCP server. Search is simulated and notes are held in memory.

[Architecture](https://github.com/luissalve/multi-agent-mcp/blob/main/ARCHITECTURE.md) · [Routing tests](https://github.com/luissalve/multi-agent-mcp/blob/main/tests/orchestrator.test.ts)

### [AI Engineering Cookbook](https://github.com/luissalve/ai-engineering-cookbook/tree/main/eval-harness) · `Python`

Fixed responses make grading rules reproducible. The tests show which failures each rule can detect.

[Evaluation loop](https://github.com/luissalve/ai-engineering-cookbook/blob/main/eval-harness/eval.py) · [Evaluation tests](https://github.com/luissalve/ai-engineering-cookbook/blob/main/eval-harness/tests/test_eval.py)

*These examples are independent of my client projects. Production code and customer data stay private.*
