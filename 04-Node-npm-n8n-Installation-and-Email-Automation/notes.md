# Class 4 Notes — Node.js, npm, n8n Installation, and Email Automation

## Session overview

The class installed Node.js, npm, and n8n, discussed why Node.js is used, and built a simple email workflow with two nodes: one to receive an email and one to send a reply.

- [Quick installation commands](installation.md)
- [Importable two-node email-reply workflow](workflows/simple-email-reply.json)

## Node.js and npm

- **JavaScript** is widely used in web browsers, but it is not limited to browsers.
- **Node.js** is a JavaScript runtime that lets JavaScript programs run in other environments, including a computer's command line or server.
- **npm** is the package manager commonly installed with Node.js. It can download and manage JavaScript packages.
- **n8n** can be installed and run using Node.js. The class discussed an npm-based installation and a manual installation route.

The important distinction is that Node.js provides a runtime for JavaScript, while npm manages packages. npm uses Node.js; installing npm is not the reason JavaScript can run outside a browser.

> The exact commands, Node.js version, and operating-system-specific steps were not recorded in the class materials available for these notes, so they are left out rather than guessed.

## Two-node email reply workflow

The simple automation connected two steps:

```text
Incoming email trigger → Send email reply
```

1. The receive-email/trigger node waits for a new email and supplies its data to the workflow.
2. The send-email node uses selected data from that message to send a reply.

This demonstrates a basic event-driven workflow: an incoming email starts the automation, then the next node performs an action. The sender, credentials, filters, and exact field mappings were not recorded, so this describes the flow without assuming a particular email provider or configuration.

## Practice and safety checklist

- Test with a mailbox and message you control before using a real inbox.
- Check the recipient, subject, and reply content mapping.
- Make sure the workflow cannot repeatedly reply to its own outgoing messages.
- Keep email credentials and tokens out of workflow screenshots, exported files, and public repositories.
- Review outgoing messages before enabling automatic replies for real correspondents.

## Key takeaways

- JavaScript runs in browsers and in other runtimes such as Node.js.
- Node.js provides a runtime; npm manages packages; n8n can be installed through the Node/npm ecosystem.
- The class's first email workflow was a trigger followed by a reply action.
