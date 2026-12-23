# Khaime for Claude

Build and run your Khaime store by talking to Claude. Ask "build my website" and Claude asks about your business, designs a website of its own for your store, writes every page in your words, adds your photos and products, checks the design, and saves it all as drafts. You preview it and publish it in Khaime when you are happy.

Claude can also answer questions about your store: orders, products, customers, sales and visitors.

You need a Khaime store. Building your website and adding products work on every plan. Questions about sales, orders, customers and visitors need the Premium plan or higher.

## Install in Claude Code

1. Add the plugin:

   ```
   /plugin marketplace add khaime-team/claude-plugin
   /plugin install khaime@khaime
   ```

2. Connect your store: run `/mcp`, choose **khaime**, then **Authenticate**. Your browser opens Khaime. Sign in if asked, choose what Claude may do and for how long, and press **Allow**.

3. Ask Claude: "Build my website".

## Use it in the Claude app

1. In Claude, open **Settings**, **Connectors**, **Add custom connector**.
2. Name it Khaime and use this address: `https://api.khaime.com/api/v1/mcp`
3. Press **Connect**, then sign in to Khaime and press **Allow**.

## What Claude can and cannot do

- **Read only** lets Claude read your orders, products, customers, sales and visitors. It cannot change anything.
- **Read and create** also lets Claude add products, design your website and write its pages. Products are created unpublished, and every website change is a draft. Nothing reaches your shoppers until you publish it in Khaime.
- A connection lasts for the time you chose, up to 90 days. Then Claude asks you to connect again.
- You can see and disconnect every connection in Khaime, in **Settings**, **AI Assistants**.

## Photos

Claude can add a photo that is already online from its web address. In Claude Code, it can also upload a photo from your computer. In the Claude app, upload photos in Khaime first, or give Claude a web address for them.

## Help

Questions or problems: support@khaime.ai
