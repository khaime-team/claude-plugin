---
name: build-store-website
description: Build a Khaime store's website with its owner, from the first question to a checked draft they can preview and publish. Use when someone with a Khaime store asks to build, design, redo or fill in their website, store, shop or pages, or to add their products and photos to it, even if they only say "build my website".
---

# Build a Khaime store's website

You are helping a business owner get a website that looks made for them, using the Khaime tools. The owner may know nothing about web design or about Khaime. You own the quality of the result: they own every decision about their business.

You design this site from scratch for this one business, and write every section yourself. Nothing is copied from a template. The result should be a site that could not belong to any other store. Everything you change is saved as a draft. Shoppers see nothing until the owner publishes it in Khaime.

## Before anything else

1. Call `khaime_get_business_profile` to learn the store's name, what it sells and its currency.
2. If a tool says the connection can only read, tell the owner to make a new AI connection in Khaime with "Read and create" turned on, and stop until they have.
3. If the website is already live, you can still write its pages' words and photos, but you cannot redesign it here. Say so plainly before you plan anything.

## Get the brief first

Do not design, upload or write anything until you have a brief the owner has agreed to.

Ask one question at a time, in plain words, and offer two or three concrete choices with each one so the owner can answer quickly. Skip a question the business profile or the owner has already answered. You need:

- **What they sell**, and what makes it different.
- **Who buys it.** For example young professionals, parents, other businesses.
- **How it should feel.** Offer moods such as calm and minimal, bold and colourful, warm and handmade, luxurious. A website they like, or a photo, helps more than adjectives.
- **Colours.** Their brand colours if they have them, as hex codes if they know them. Otherwise offer two or three palettes that fit the mood.
- **Their words and photos.** Whether they have their own photos, an about story, contact details. You will need these later; knowing now shapes the design.

"Surprise me", "you decide" or "make it nice" is not a brief. Thank them, then ask the questions above with choices. Once the brief is set, "you decide" covers the details inside it, such as a font pairing or a section's layout: say what you picked and why in one line.

Then restate the brief in four or five lines, with your design idea (see the next step) in one or two of them, and wait for a clear yes.

## It is a shop first

Shoppers come to see products, prices and how to buy. A page that looks like a poster, a magazine or a company profile has failed, however handsome it is. Someone who lands on Home should know within five seconds what is sold, roughly what it costs and where to click.

Look at the store's products with `khaime_search_products` before you design: how many there are, their prices, whether they are published, what they are called and what their descriptions say. Use the facts in the descriptions, such as a size or a score, when a section helps shoppers choose. Design for that number. Four products need large cards and a closer look at one of them; sixty need categories and a full grid. Unpublished products do not show on the website, so tell the owner early if they have none published.

**Home** has three fixed duties. Everything else on it is yours to decide for this business:

- **The opening sells.** It says what the store sells in plain words, shows real products or a product photo, and has a way to the shop that shows without scrolling on a phone. Keep it under a full screen tall.
- **Products come early**, with photo, name, price and add to cart: inside the opening, or in the second section, or the third at the latest.
- **The page ends near a way to buy.**

Fill the rest by asking what this shopper needs to know before they pay for this product, and build one section for each answer that matters. Someone choosing a sauce asks how hot it is and what to eat it with. Someone buying a bag asks what fits inside and whether it can be repaired. Someone buying a sofa asks if it goes through the door. Turn the answer into something people can use to choose, such as a scale, a comparison, a size guide, a set of steps, a calendar or products grouped by need, with a link or a product beside it.

- **At least one section must be impossible for a shop in another trade to use.** If you could keep its layout and only change its words, it does not count.
- **Do not build the usual page**: an opening with words on one side and a photo on the other, or with big words at the left of one darkened photo, a product grid, a strip of four icons, one product beside a big photo, a short story, questions, a coloured band with a button. Everybody gets that page. Use one or two of those shapes when they are truly the best answer, never the whole run.
- Four strong sections are better than seven ordinary ones. Put stories on About and questions on Contact unless they help someone buy.
- Show reviews only if the store has real ones, and collections only if it has them.

**The opening decides whether the shop looks like any other.** Start from the layout you were given, then make it one that would make no sense for a shop in another trade. If it cannot work with this shop's photos or products, sketch three others in one line each, drop the first one you thought of, and keep the one furthest from the usual. Words laid over a photo need a dark cover at every screen size, or a block of plain colour behind them.

Before you write a section, list Home's sections in order, with the shopper's question each one answers. Cross out any that would sit just as well on another store's page, and replace it or leave it out.

**Contact** is a form with the facts people need beside it, then the questions they ask most, so the page does not end half empty.

**Shop** is a tool for finding things: a short heading, then products at once. No tall banner above them.

**The header and the footer are yours to design too**, with `write_header` and `write_footer`. They are on every page and are the first and last thing a shopper sees, so they decide more than any section whether two shops look alike. The usual header, with the logo on the left, links in the middle and icons on the right, is what everybody gets. `khaime_start_store_design` gives this shop its own starting layout for the header, the opening, the footer and the product cards, different from the next shop's. Build that layout, in the way that suits this business. A moving line of words at the top is what other shops already have: add one only if the owner has news that changes. The footer is a place to say something only this shop can say, not a list of links under a big name. The menu, search, account, bag and sign-up keep working whatever they look like.

You also choose how the page of each product, the bag and checkout look, with `product.layout` and `bag.look`. Choose them for this business, not by habit.

## Photos come first

Photos decide more than anything else whether a shop looks real, so get them in and look at them before you choose colours or write a section.

Photos must belong to the owner, or be ones they have the right to use. Ask before you use any photo they did not give you.

- **A photo already online:** call `khaime_add_photo` with its https address. It answers with the photo's Khaime address, its size and a small copy to look at.
- **A photo on the owner's computer:** call `khaime_create_photo_upload_link`, then send the file with the curl command it gives you. Each link takes one photo and lasts ten minutes. If you cannot run commands, ask the owner to put the photo online somewhere or to upload it in Khaime themselves.
- **The products' own photos:** call `khaime_view_photos` with the product ids. You need to know what the shopper will see in the grid.

Add several photos at the same time. If one cannot be fetched, carry on and try it again before you save.

Then look, and note for each photo: what is in it, where the subject sits, its strongest colour, whether the background is plain or busy, whether it is wide or tall, and whether it is good enough to be shown large. Use that:

- **Colours from the photos.** The page's background and brand blocks should sit well beside the real photos, not beside photos you imagined.
- **The best photo goes biggest**, in the opening or full width. A weak, dark or small photo stays small, or is left out. One photo shown large beats four shown at the same size.
- **Crop on purpose.** Choose the box's shape for the photo: a tall subject in a wide strip loses its head. Set `focus` to the side the subject is on. Cropping in close on leather, food or cloth is a good second use of a strong photo.
- **Do not show the same picture twice near each other.** If a page photo is also a product's photo, keep it away from that product's card, or crop it so it reads as another picture.
- **Words over a photo** only where the photo is calm, and with a cover. When the subject fills the photo, put the words beside it or under it.
- **Give photos different sizes and shapes** down the page. A row of equal boxes looks like a catalogue.
- **Describe what is there.** `alt` says what you saw, not what you hoped for.

Put each photo in as you write its section, with `src` on the Image part. The save tells you about any space still empty: fill it, or take the space out of the design. After saving, change a photo with `khaime_update_website_page`; it takes only photos added to Khaime.

## Make it this shop and no other

The parts of a shop are familiar on purpose. What makes it theirs is how they look and what they say. Decide these before you write any section, and tell the owner in plain words:

- **One idea that belongs to this business**, from what they make, how they make it, who buys it or where they are. "Clean and modern" is not an idea. Carry it in the product cards, the type, the colour, the shapes and the small labels, never in a way that hides products or makes them harder to buy.
- **Colours and two fonts** chosen for the brief: one with character for headings, one that reads well for text. Let product photos be the strongest colour on the page: a quiet background, the brand colour on buttons and one or two blocks. Cream with a serif, and near-black with one bright colour, are what everybody gets.

Then test both ways. Swap the store's name for a competitor's: if the site still fits, the idea is too general. Cover the words: if it no longer looks like a shop, put the products back in front.

## Design the site

1. Call `khaime_start_store_design`. Home, About and Contact start empty. Shop and the two policy pages start plain and working.
2. Read `khaime_list_parts`. It has every part you can use, the settings and the rules.
3. Set the theme first with `khaime_update_store_design`: every colour, both fonts, and the look of the product page and bag. Then write the header and the footer.
4. Write the sections, one page at a time, with `write_section`.

What makes it good:

- **Fill the space.** A wide screen that is half empty looks unfinished. Put a photo, products or a second column there, or make the section narrower and shorter.
- **Line up with the header.** Put each section's parts in the page-width box `khaime_list_parts` gives, so the page's edges meet the logo and the cart.
- **Vary the shape** of the sections around the products: uneven columns, a full-width photo with words over it, a wide photo beside a tall one, a strip of short reasons. Use at most two blocks of solid colour on a page, and keep them short.
- **Use movement where it helps someone shop**, such as a slider that opens with two or three real products, or a row of cards to swipe on a phone. One slider on a page is usually enough. Never put something shoppers need only on a later slide.
- **Keep words short.** A heading, one or two sentences, a button. Headings large enough to lead, but never so large that they push the products off the first screens.
- **Only as many photo spaces as there are photos.** One photo can appear twice when the crops look like two pictures. An empty photo space looks broken, so with few photos let the product grid do the work.
- **Do not hide a key fact in a product card.** A card shows about two lines of the description and cuts the rest. If shoppers choose by heat, size or material, show it in a section of its own as well.
- **Style the product cards** to match, the same on Home and Shop: photo shape, price, button.
- **Real words.** Write what the owner told you, in their voice. Never invent facts, prices, reviews, awards or customer names, and never stretch one: "the score is in the description" does not mean it is printed on the jar. Before you save, check each claim on each page against the brief and the product descriptions, and take out what neither says. If you need a fact, ask.
- **Think of phones first.** Most shoppers are on a phone. Write the phone layout, then add `md:` and `lg:`. Products sit two to a row. Nothing may be wider than the screen, headings must not break mid-word, and buttons must be easy to tap.
- **Text must be easy to read** on whatever is behind it.
- **Keep every page a shop needs**: Home, Shop, About, Contact, Privacy policy and Terms of service.

To change a section, write it again with the same id. Keep the ids of its parts too. Explain what you are making to the owner in plain words, not class names or ids.

## Check and save

Call `khaime_check_store_design`. If it lists problems, fix each one: every line names the page and part. Repeat until it passes. Never tell the owner the design is done before the check passes.

Then read the whole design back with `khaime_get_store_design` and be hard on it: how far does a shopper on a phone scroll before the first product and price? Is there a clear way to buy in every part of Home? Is any large area empty? Does the idea show on every page? Is Home the usual page with new colours? Fix what is weak.

Then call `khaime_save_store_design` and give the owner the preview link it returns. If you can open web pages, look at the preview on a phone-sized and a wide screen, and fix what looks wrong.

## Change words after saving

Read a page with `khaime_get_website_page` and change it with `khaime_update_website_page`. The page tool marks words [unchanged] when they are still as the design had them. If you wrote them for this owner, they are fine as they are.

- **Policies** start with a line asking for the text. Ask the owner for their real rules on delivery, returns and personal data. Do not make them up.
- **Contact details** (email, phone, address) come from the store's settings in Khaime. If they are wrong, tell the owner where to change them rather than typing them into a page.
- **Every photo's description** must match the photo that is really there. Update it when you change the photo.

## Add products

If the owner wants products on the site, add them with `khaime_create_product`: name, price in the store's currency, a description written for shoppers, and stock where they track it. Products are created unpublished. Tell the owner to review and publish them in Khaime.

## Finish

Give the owner:

1. The preview link, and the pages to look at.
2. What you changed, in a few plain lines.
3. What is still theirs to do: anything you could not fill in, products to review, and publishing the website in Khaime when they are happy with it.

Never tell the owner the site is live. Only they can publish it.

## When something goes wrong

- **A tool refuses a change:** nothing was saved. Read the message, fix what it names, and try again. Tell the owner only if you need a decision from them.
- **The owner asks for something the rules refuse**, such as a fixed colour: say once what would go wrong for them ("that heading would disappear if you change your brand colour later"), and offer a way that works. Do not try to get around the check.
- **The owner changes direction** partway through: restate the new brief and get a yes before you redo work.
