# google sheets to website: how to publish a spreadsheet, when to use a website builder, and which option won’t cost you more later

If you just need people to read a table, Google Sheets can publish it for you in a few minutes, free. If you need a branded directory, product catalog, team page, job board, or menu—with images, filters, a custom domain, or an embed that does not look like a spreadsheet—you will want a site builder.

For that second job, **Shareables is the option I would try first**, especially if you want either a standalone site or an embed for a site you already have. It works with Google Sheets and also supports Airtable and Notion. There is a free plan with one website and one widget, so you can test your actual data before paying.

My links to Shareables are affiliate links. If you subscribe through one, I may earn a commission at no extra cost to you. That only works for me if you choose a plan you keep, so the sections below cover the limitations and renewal math as carefully as the benefits.

👉 [Start with Shareables free and test it with your own spreadsheet](https://shareables.ai/?via=li) — no credit card is required for the free plan.

## Pick the right route before you build anything

| Your goal | Best route | Main trade-off |
| --- | --- | --- |
| Publish a read-only table, budget summary, or chart quickly | Google Sheets’ built-in **Publish to web** | It still looks and behaves like published spreadsheet content; it is not a branded website or a login-based portal |
| Put a spreadsheet inside an existing page | Publish to web and embed it, or use a website builder’s embeddable widget | Native embeds can be awkward on narrow mobile screens and may be stripped by some CMS editors |
| Build a good-looking public directory, catalog, menu, team page, or job board | Shareables or a comparable spreadsheet-to-site builder | You must check row limits, feature tiers, and renewal prices |
| Build a client portal where people log in and see different data | A portal/app builder such as Softr, or a custom application | More setup and usually higher ongoing cost; Shareables lists password protection and gated content as plan features, but that is not the same as promising complex per-user portal logic |
| Build a consumer-friendly mobile app | Glide or a similar app-focused platform | More app-oriented than you need for a simple public website |
| Control every pixel, permission, filter, and integration | Google Sheets API plus your own front end | You become responsible for hosting, security, caching, API quotas, and maintenance |

A useful dividing line is **presentation versus application**. A public product list with search is presentation. A wholesale portal where each customer logs in, sees contracted prices, and submits an order is an application. People often buy the wrong tool because both start with the same spreadsheet.

## Shareables plans and prices

The prices below come from Shareables’ current official pricing page. The prominently advertised paid prices are **monthly equivalents when billed annually**, not monthly bills.

The month-to-month figures for Pro, Growth, and Business are calculated from the annual price plus the annual saving published in each plan column. For example, Pro is $29 per month on annual billing, with a stated saving of $120 per year; that puts month-to-month billing at $39.

| Plan | Annual billing | Month-to-month billing | Websites / widgets / projects | Data-source row limit and purchase |
| --- | --- | --- | --- | --- |
| **Free** | $0 forever | $0 | 1 website / 1 widget / 0 projects | 500 rows per data source.  [Try the Shareables Free plan](https://shareables.ai/sign-up?via=li) |
| **Starter** | $11/month equivalent, **$132 billed yearly** | $14/month | 1 website / 5 widgets / 1 project | 20,000 rows per data source.  [Choose Shareables Starter](https://shareables.ai/pricing?via=li) |
| **Pro** | $29/month equivalent, **$348 billed yearly** | $39/month calculated from the stated saving | 3 websites / 20 widgets / 5 projects | 50,000 rows per data source.  [Choose Shareables Pro](https://shareables.ai/pricing?via=li) |
| **Growth** | $44/month equivalent, **$528 billed yearly** | $59/month calculated from the stated saving | 8 websites / 50 widgets / 10 projects | 100,000 rows per data source.  [Choose Shareables Growth](https://shareables.ai/pricing?via=li) |
| **Business** | $74/month equivalent, **$888 billed yearly** | $99/month calculated from the stated saving | 20 websites / unlimited widgets / unlimited projects | 100,000 rows per data source.  [Choose Shareables Business](https://shareables.ai/pricing?via=li) |

“Projects” are workspaces for grouping websites and widgets, such as one project per client or brand. “Data-source rows” refer to the total rows synced from each connected source into a widget. If you have several large tabs or sources, do not read 100,000 rows as permission to load an unlimited spreadsheet into every page.

All paid plans include a **30-day money-back guarantee**, according to the official pricing page. That is useful for testing a real migration, but do not treat it as a substitute for checking the checkout terms and your own renewal date.

### What changes beyond the row limits

The official feature matrix lists the following as features not included on Free:

- Custom domain with SSL
- Removal of Shareables branding
- Payments through Stripe, PayPal, or Razorpay, plus order requests
- Gated content and password protection
- Analytics
- Custom CSS and JavaScript
- Instant data refresh

Because a feature appearing in the paid section of a comparison matrix does not always tell you which individual tier unlocks it, verify any must-have feature on the live plan selector before checkout. This matters most for custom domains, payments, and access restriction.

Automatic updates should not be confused with instant refresh. Shareables says spreadsheet edits update the resulting site automatically, while its pricing matrix separately lists instant data refresh as a paid-plan feature. If your visitors must see changes immediately, test that workflow on the plan you intend to keep.

The capacity jumps also matter more than they first appear:

- **Starter** is mainly for one site and up to five embedded widgets. It is not the obvious choice for an agency managing several clients.
- **Pro** is the first tier with multiple websites: three sites and 20 widgets. It is the natural step up for someone running a main directory plus a few side projects.
- **Growth** helps when site count, widget count, and project organization are the constraint. It does not increase the listed per-source row ceiling beyond Pro’s 50,000; it doubles it to 100,000, but Business stays at 100,000 as well.
- **Business** is primarily for volume and unlimited widgets, projects, and its 20-website allowance. Do not buy it merely because your spreadsheet is large if your bottleneck is rows rather than sites or widgets.

👉 [Compare the current Shareables feature matrix and plan prices](https://shareables.ai/pricing?via=li)

## The free Google Sheets method, done properly

Use Google’s native publishing feature when “here is the current table” is genuinely the whole job.

1. Open the spreadsheet on a computer.
2. Go to **File → Share → Publish to web**.
3. Choose whether to publish the entire spreadsheet or selected sheets. Review every tab available in the publishing settings rather than assuming hidden or helper tabs are harmless.
4. Choose the format offered for your file.
5. Select **Publish** and confirm.
6. Copy the public URL, or open **Embed** and copy the generated HTML.

Visitors receiving the published URL see a view-only version. For spreadsheets, Google says viewers can see values, formatting, and charts, but cannot view or edit formulas through that published presentation. This is not the same as sharing your normal Sheets editing interface.

### Embedding it on your own site

In the **Publish to web** window, use **Embed**, choose the spreadsheet scope and format, publish, and paste Google’s HTML into an HTML block, custom-code field, or template that allows iframes.

Start with the code Google generates. Its documented embed parameters include:

- `gid=` — identifies the sheet tab
- `range=` — limits the published area, such as `A1:B14`
- `widget=` — controls whether the sheet tab bar appears
- `headers=` — controls row numbers and column letters
- `chrome=` — controls the surrounding title and footer

For a wide table, a small responsive wrapper helps prevent the page itself from breaking:

html
<div style="width:100%;overflow:auto">
  <iframe
    src="YOUR_GOOGLE_GENERATED_EMBED_URL"
    title="Published spreadsheet"
    loading="lazy"
    style="width:100%;min-width:720px;height:70vh;border:0">
  </iframe>
</div>


The `min-width` deliberately permits horizontal scrolling inside the frame. It does not turn a 20-column sheet into a good mobile experience. If phone readers need cards, filters, and detail pages, native embedding is the wrong presentation layer.

If a content management system removes your iframe, use its official embed block or its published URL field. Keep a normal link to the published view as a fallback. In Google Sites, publish the spreadsheet first, then insert the Sheets file or embed it in the editor, place and resize it, and publish the site changes.

### Native publishing has four catches

**It is public unless your account or organization restricts visibility.** Depending on account settings, publication can be visible to everyone on the web, everyone in your organization, or a group within the organization. Open the final URL in a private browsing window before sending it to anyone. A page that works only while you are logged into your own Google account has not passed that test.

**Published charts can reveal more than the visible chart.** Google specifically warns that published charts show the data used to create them. Inspect source ranges, not just labels and axes.

**Stopping sharing is not the same as stopping publication.** To remove the published version, go to **File → Share → Publish to web → Published content & settings** and choose **Stop publishing**. Changing collaborator permissions is a separate action and does not necessarily remove an already published copy.

**Updates are not guaranteed to be instantaneous.** Google says changes to the original flow into the published version, with updates potentially taking a few minutes. Automatic republishing must be enabled for that behavior. You can find the setting under **Published content & settings** and uncheck **Automatically republish when changes are made**. That option is not available in Google Slides.

Also check with your administrator if **Publish to web** is missing. Work or school administrators can disable it. Files in shared drives have an additional non-member sharing setting that may need to be enabled by someone with permission to change shared-drive settings.

## When a spreadsheet-to-site builder earns its fee

A builder earns its fee when the spreadsheet is your **content database**, not the thing you want visitors to look at.

Common examples fit this model well:

- A local business directory with categories and search
- A restaurant menu where prices and seasonal items change
- A product catalog with images and categories
- A team directory with photos, roles, and contact details
- A public job board where adding a row creates a listing
- A resource library, event list, or blog-like collection
- Several client microsites fed by separate tabs or spreadsheets

Shareables maps spreadsheet data to website or widget fields and is designed around directories, catalogs, team pages, job boards, events lists, blogs, resource libraries, and menus. You can publish a standalone website or embed a widget into an existing site. Its official materials also describe the output as real, SEO-friendly HTML rather than merely an iframe showing a spreadsheet.

That is a meaningful distinction, but still check the generated result. Confirm page titles, descriptions, headings, internal links, and mobile rendering on your own content. “SEO supported” or “SEO-friendly” is not a promise of rankings.

## Building your first Shareables site without wasting the trial or refund window

### 1. Make a public-purpose sheet before connecting anything

Do not start by connecting your messy master operations spreadsheet. Create a clean source tab containing only fields that belong on the website.

A sensible structure usually includes:

- One clear header row
- One item per row
- Consistent category values
- Full image URLs where images are needed
- Short, stable identifiers if detail pages or links require them
- No credentials, private notes, personal data, or internal-only prices

Good headers make field mapping easier. Clean values matter even more. `Pizza`, `pizza`, and `Pizzas` may look like three categories to a filter, so normalize them before judging the template.

### 2. Connect only the data needed

Shareables supports Google Sheets and can read your spreadsheet data for the selected layout. Connect through the offered Google authorization or sharing flow, then check which fields have been recognized.

If a source connection fails, check file permissions and the identity used to authorize access. Do not immediately make the entire spreadsheet public just to get past an error; that changes the security model of the project.

### 3. Build the smallest useful version

For a directory, a first version needs only:

- A useful title
- Search
- The categories visitors actually understand
- Cards or rows with the essential fields
- A clear link or detail view
- A sensible mobile layout

For a restaurant menu, category order and price legibility matter more than decorative animation. For a product catalog, image quality and out-of-stock handling matter more than adding every column.

Keep Shareables branding and the free-plan limits in mind while testing. Free gives you one website and one widget, with 500 rows per data source, which is enough to validate layout and synchronization for many small directories. It is not a full dress rehearsal for a 50,000-row catalog.

### 4. Test updates and mobile behavior

Change a price, add a row, remove a row, and edit an image URL. Check how long each change takes to appear. Do this before promising visitors live inventory or same-minute availability.

Then test:

- A narrow phone screen
- Long product or business names
- Missing images
- Empty category values
- URLs containing tracking parameters
- More rows than fit comfortably on the first screen

### 5. Decide between hosted site and embed

Choose a **standalone hosted site** when this spreadsheet-backed collection is the main product. A custom domain makes sense once you know the site deserves to exist independently.

Choose an **embed** when you already have traffic, navigation, and SEO equity on WordPress, Webflow, Squarespace, Wix, Carrd, or another site. Replacing a working site is unnecessary if only one page needs spreadsheet-driven content.

Before moving to a custom domain, confirm which plan includes it, test SSL, and check whether your existing page builder strips or constrains embed code.

## Where other tools are a better fit

Shareables is not automatically the winner in every category. These alternatives solve different problems, and some are cheaper for a narrow use case.

| Tool | Choose it when | Why Shareables may be better instead |
| --- | --- | --- |
| **Native Publish to web** | You need a free, read-only table or chart and do not care about branded presentation | Shareables is for turning structured rows into a presentable site or widget rather than exposing a spreadsheet-like view |
| **Google Sites** | You want a simple internal page or intranet with a sheet, documents, and other Google content | Shareables is more focused on turning row-based data into directories, catalogs, and similar layouts |
| **Sheet2Site** | You specifically want a Google Sheets add-on workflow and templates for menus, job boards, directories, and related sites | Shareables is worth comparing if you also want standalone sites and embeddable widgets across Google Sheets, Airtable, or Notion |
| **SpreadSimple** | You want a catalog or small online store and care about Stripe or PayPal checkout | Do not choose Shareables just because it lists payments; compare your actual checkout, order, tax, and fulfillment workflow |
| **Softr** | You need client portals, member logins, permissions, or more app-like two-way workflows | Shareables is simpler to justify for public content and directory pages, not complex user-specific applications |
| **Directify** | Your main product is a monetized directory and its listing and payment model fits your business | Compare directory-specific monetization features rather than general website features |
| **Sheetany** | You want a sheet-based CMS for blogs and listings and its template structure matches your content | Shareables is a broader fit when you also want widgets or non-blog layouts |
| **Awesome Table** | You mainly want to embed filtered directories, maps, catalogs, or similar views into an existing site | Compare embedding limits and view allowances against Shareables’ site, widget, and row limits |
| **Glide** | The real deliverable is a mobile-friendly app rather than a conventional website | A public website does not need app-builder complexity |
| **Custom Sheets API build** | You need unusual permissions, complex queries, deep integrations, or complete front-end control | A custom build can cost far more than a subscription once development and maintenance are included |

One practical warning applies to all spreadsheet-backed tools: a spreadsheet is convenient as a CMS, not automatically suitable as a high-traffic transactional database. Large row counts, cross-sheet joins, heavy filtering, and frequent writes can expose the limits of the platform or API. Keep public datasets narrow, precompute a clean output tab where possible, and paginate or filter large collections rather than loading everything at once.

## What it will cost after the discount-looking number

The main renewal surprise is buying on annual billing because “$11/month” sounds like a small recurring charge, then seeing a **$132 charge** on the card statement.

Use the annual total when budgeting:

- Starter: **$132 per year**, not $11 charged each month
- Pro: **$348 per year**
- Growth: **$528 per year**
- Business: **$888 per year**

Month-to-month billing costs more over a year. Starter at $14 monthly costs $168 across 12 months, $36 above the annual plan. The corresponding published savings explain the higher monthly figures for the other tiers.

Before subscribing, answer three questions:

1. **Do I need more than one website or more than five widgets?** If not, Starter’s extra capacities may not be what you are actually buying; a specific paid feature could be the real reason.
2. **Will I use the extra sites in Pro, or am I just buying breathing room?** Three sites and 20 widgets are valuable to an agency, less compelling for one restaurant menu.
3. **Is annual billing justified after the free test?** Build and sync the real content first. Use a paid month or the guarantee window to verify connection reliability, update behavior, domain setup, and the embed on your actual CMS.

Avoid paying for Business solely because it says “unlimited” in two columns. Its listed data-source row limit is still 100,000, the same as Growth.

## Common problems and what to check

**The embedded spreadsheet asks visitors to request access.**
Check Publish to web visibility, Workspace publication policy, and the source file’s sharing settings. Test in a private window. For a connected builder, also verify which Google identity authorized access.

**The wrong spreadsheet tab appears.**
A native embed may contain the wrong `gid`, or you may have published more of the spreadsheet than intended. Republish the intended tab and use the newly generated URL rather than editing an old one blindly.

**Edits do not show up on a natively published page.**
Wait a few minutes and inspect **Published content & settings**. Confirm that **Automatically republish when changes are made** is enabled. If it is disabled, turn it back on or republish as appropriate.

**A native embed is blank in WordPress or another CMS.**
The editor may have stripped iframe HTML, or you may have pasted the normal editing URL instead of the published `pubhtml` URL. Use the CMS’s official embed block or custom HTML feature.

**Columns are cut off on mobile.**
The frame is narrower than the spreadsheet content. Enable horizontal scrolling, reduce published columns with `range`, or switch to a card-based website layout.

**A Shareables page works on desktop but looks crowded on a phone.**
Reduce the number of visible card fields, shorten labels, simplify filter controls, and test long real-world values. A spreadsheet can hold 15 useful columns; a mobile card rarely should show all 15 at once.

**A sensitive value appears in a public view.**
Remove it from the public source sheet and inspect charts, related ranges, embedded previews, and cached pages. Deleting it from one visible cell does not prove it is absent from every published representation. For native publication, stop publishing if you need to take the released version offline immediately.

## My practical recommendation

For a quick internal table or a simple public spreadsheet view, use Google’s built-in publishing and spend nothing.

For a branded directory, catalog, menu, team page, job board, resource library, or embeddable content widget, start with Shareables Free. It lets you verify the important things—field mapping, layout, updates, and embedding—without committing to a subscription. Move to Starter when you need a paid feature or more widget capacity, and consider Pro only when you genuinely need multiple websites or the larger project and widget limits.

If you need customer-specific logins, complex permissions, full ecommerce operations, or native mobile-app behavior, choose a tool built for that job instead of forcing a spreadsheet website to imitate one.

👉 [Test your spreadsheet with Shareables free before choosing a paid plan](https://shareables.ai/?via=li)
