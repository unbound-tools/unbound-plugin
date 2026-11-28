# Unbound Plugin

This plugin lets an AI assistant answer questions about your own messages, conversations, contacts, calendar, documents, and attachments in your Unbound, such as "When is dinner with Sam?" or "What did Riley send me about the lease?".

Unbound runs on LifeDB, so the assistant's Unbound tools, and the pages that it opens to sign in, may call it LifeDB.

It works with Claude Code, Codex, and Gemini CLI, the assistants that run in a terminal on your computer. It was tested with Claude Code 2.1.319, Codex 0.166.0, and Gemini CLI 0.71.1.

## Before You Start

You need three things:

- Claude Code, Codex, or Gemini CLI, installed on your computer, and signed in to your account with its maker. Gemini CLI works only with a Gemini Enterprise licence or a paid Gemini API key.
- An Unbound account. Whoever runs your Unbound invites you to it.
- Your Unbound address for assistants. In Unbound, open **Agents**. Under **Connect your assistant**, or **Connect another assistant**, choose **Show the steps** beside Claude Code, Codex, or Gemini CLI, and copy the address for assistants that the steps show. It starts with `https://` and ends in `/mcp`.

In each command below that holds `<your Unbound address>`, replace it with that address, and keep the quotes around it. The plugin cannot check the address for you, so use only the one that Unbound shows.

Before you connect, know that what the assistant reads from Unbound becomes part of your conversation with it, which the assistant's maker processes. [Where Your Data Lives](#where-your-data-lives) says more.

## Install in Claude Code

Paste this into your terminal as one line:

```sh
claude plugin install unbound --marketplace unbound-tools/unbound-plugin --config unbound_url="<your Unbound address>" && claude mcp login plugin:unbound:unbound
```

Your browser opens on an Unbound page. Check that the address in the browser's address bar is your Unbound's, then sign in, check what the assistant may see, and choose **Allow**. Then start Claude Code and ask it a question about your messages or calendar.

If the browser does not open, copy the address that the command prints into your browser. If the command is not found or does not accept these options, update Claude Code first.

## Install in Codex

If you connected Unbound to Codex before under the name `unbound`, the last command replaces that connection.

Paste this into your terminal as one line:

```sh
codex plugin marketplace add unbound-tools/unbound-plugin && codex plugin add unbound@unbound && codex mcp add unbound --url "<your Unbound address>"
```

Your browser opens on an Unbound page. Check that the address in the browser's address bar is your Unbound's, then sign in, check what the assistant may see, and choose **Allow**. Then start Codex and ask it a question about your messages or calendar.

If the browser does not open, copy the address that the command prints into your browser. If signing in fails, or to sign in again later, run `codex mcp login unbound`.

The plugin gives Codex the instructions for using Unbound. The last command tells Codex your Unbound address, because a Codex plugin cannot ask for it.

## Install in Gemini CLI

Paste this into your terminal:

```sh
gemini extensions install https://github.com/unbound-tools/unbound-plugin
```

When it asks for the Unbound address, paste your Unbound address for assistants. Then start Gemini CLI and run `/mcp auth unbound`. Your browser opens on an Unbound page. Check that the address in the browser's address bar is your Unbound's, then sign in, check what the assistant may see, and choose **Allow**. Then ask Gemini CLI a question about your messages or calendar.

To change the address later, run `gemini extensions config unbound UNBOUND_URL`.

## What It Does

The plugin holds two things, and nothing else:

- Instructions that tell the assistant how to search your Unbound, how to cite what it finds, and how to keep your data safe.
- The setting that connects the assistant to your Unbound address.

When you ask a question, the assistant searches your Unbound and answers with links to the items that it used, so you can open them in Unbound.

The assistant only reads unless Unbound gives it write access or a power to manage your sources or access, and you ask it for that change: to save a note, correct an item, say which person an address belongs to, or manage your sources and access. What it writes becomes part of your data in Unbound, labelled with the assistant that wrote it.

## What It Never Does

- It changes nothing in your Unbound unless two things are true: you gave this assistant write access, or the power to manage your sources or your access, in Unbound, and you ask it for that change in your conversation. An assistant that signs in through your browser, as the steps above set up, gets read access only.
- With the power to manage sources or access, it can only narrow or take away access, start an import, or remove a source, whose imported data stays in Unbound. Anything that gives more access or connects a source is only a proposal: nothing changes until you confirm it in Unbound.
- It never removes an item from your Unbound. No Unbound tool that the assistant uses can do that.
- It never reads more than you allowed. Unbound decides what each assistant may see, and the **Agents** page in Unbound shows and changes it.
- It runs no program on your computer. The plugin is only the text files in this repository: no scripts, no programs, and no background tasks.
- It holds no password, key, or address of its own. You sign in through your browser, and your assistant keeps that sign-in on your computer.

## Where Your Data Lives

Your data is stored in your Unbound. The plugin sends the assistant's questions only to the Unbound address that you gave it.

What the assistant reads from Unbound becomes part of your conversation with it. The assistant's maker processes that conversation, as it does everything else that you ask: Anthropic for Claude Code, OpenAI for Codex, and Google for Gemini CLI. Their own terms and settings apply to it.

## Remove It

First, in Unbound, open **Agents**, open the assistant, choose **Revoke**, and then **Revoke agent**. Unbound ends its access within five minutes, unless whoever runs your Unbound set another time, even on a computer that you no longer have. A file that the assistant is reading at that moment may take as long again to finish.

Then remove the plugin from your computer. From Claude Code, paste these lines:

```sh
claude mcp logout plugin:unbound:unbound
claude plugin uninstall unbound@unbound
claude plugin marketplace remove unbound
```

From Codex, paste these lines:

```sh
codex mcp logout unbound
codex mcp remove unbound
codex plugin remove unbound@unbound
codex plugin marketplace remove unbound
```

From Gemini CLI, paste this line:

```sh
gemini extensions uninstall unbound
```

Revoking access does not remove what the assistant already read into your past conversations with it. Delete those conversations in the assistant if you want them gone.

## Security

To report a security problem, read [SECURITY.md](SECURITY.md).

## Licence

The plugin is available under the MIT licence, in [LICENSE](LICENSE). It comes without warranty.

Claude Code belongs to Anthropic, Codex belongs to OpenAI, and Gemini CLI belongs to Google. None of them makes or endorses this plugin.
