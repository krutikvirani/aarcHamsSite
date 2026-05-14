# AARC Hams Website

Official website of the Ahmedabad Amateur Radio Club, built as a static site for deployment on Cloudflare Pages.

---

## How to Update the Website

This guide is written for anyone on the team, no technical background required. All updates are made by editing simple text files called **JSON files**. Think of them like a structured notepad.

The three files you will ever need to edit are:

- `data/posts.json` — News and updates shown on the Home page
- `data/hams.json` — The list of licensed Ham operators shown on the Hams page
- `data/gallery.json` — Photos shown on the Gallery page

Open any of these files in a basic text editor (Notepad on Windows, TextEdit on Mac). Do not use Word or any document editor.

---

### Adding a News Post (Home page)

Open `data/posts.json`. You will see entries that look like this:

```json
[
  {
    "id": 2,
    "title": "AARC at Vibrant Gujarat 2022",
    "date": "2022-01-12",
    "body": "Our team introduced students to the world of Amateur Radio at Vibrant Gujarat 2022.",
    "image": ""
  }
]
```

To add a new post, copy one of the existing entries (from `{` to `}`) and paste it at the **top** of the list, right after the opening `[`. Then edit the fields:

- `"id"` — Give it the next number in sequence (e.g. 3, 4, 5...)
- `"title"` — The headline of your post
- `"date"` — The date in YYYY-MM-DD format (e.g. `"2025-06-15"`)
- `"body"` — The text of the post
- `"image"` — Leave this as `""` if there is no photo, or put the filename like `"images/event.jpg"` if you have one

Make sure every entry except the last one has a comma `,` after its closing `}`. The last entry should have no comma. Save the file when done.

**Example of a correctly formatted file with two posts:**

```json
[
  {
    "id": 3,
    "title": "Field Day 2025",
    "date": "2025-06-15",
    "body": "We held our annual Field Day event with over 20 operators participating.",
    "image": ""
  },
  {
    "id": 2,
    "title": "AARC at Vibrant Gujarat 2022",
    "date": "2022-01-12",
    "body": "Our team introduced students to the world of Amateur Radio.",
    "image": ""
  }
]
```

---

### Adding a Ham Operator (Hams page)

Open `data/hams.json`. Each operator looks like this:

```json
{
  "name": "Rupesh Vasani",
  "callsign": "VU2SZJ",
  "city": "Ahmedabad",
  "email": "vu2szj@aarchams.org"
}
```

To add a new operator, copy one of these entries and paste it anywhere in the list (inside the `[` and `]`). Fill in the correct details. Remember the comma rule: all entries except the last one need a comma after the closing `}`.

---

### Adding Gallery Photos (Gallery page)

**Step 1:** Copy your photo file into a folder called `images/` inside the website folder. If the `images/` folder does not exist, create it. Use simple filenames with no spaces (e.g. `field-day-2025.jpg`).

**Step 2:** Open `data/gallery.json`. Add an entry for your photo:

```json
[
  {
    "src": "images/field-day-2025.jpg",
    "caption": "Field Day 2025 - Operating from the hilltop station"
  }
]
```

- `"src"` — The path to the image file (always starts with `images/`)
- `"caption"` — A short description of the photo

Photos are shown in the order they appear in the file. Add new entries at the top of the list to show them first.

---

### Setting Up the Contact Form

The contact form uses a free service called **Formspree** so that messages from the website arrive in your email inbox without needing a server.

1. Go to [formspree.io](https://formspree.io) and sign up for a free account
2. Click "New Form" and give it a name (e.g. "AARC Contact Form")
3. Copy the form endpoint URL — it will look like `https://formspree.io/f/abcdefgh`
4. Open `contact.html` in a text editor and find this line:

   ```
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```

5. Replace `YOUR_FORM_ID` with the ID from your Formspree URL (the part after `/f/`)
6. Save the file

The free Formspree plan allows up to 50 messages per month.

---

## Deploying to Cloudflare Pages

### First-time setup

1. Log in to [Cloudflare](https://cloudflare.com) and go to **Workers and Pages**
2. Click **Create** then **Pages**
3. Choose **Upload assets** (drag and drop, no build step needed)
4. Drag the entire website folder into the upload area
5. Give the project a name (e.g. `aarchams`) and click **Deploy**

Your site will be live at `aarchams.pages.dev` instantly.

### Updating the site after changes

Each time you make changes to any files (JSON data, HTML, images), repeat the upload:

1. Go to your Cloudflare Pages project
2. Click **Create new deployment**
3. Drag and drop the updated folder

Changes go live in under a minute.

### Using a custom domain

Once the site is deployed, go to the project's **Custom domains** tab and add `aarchams.org` (or whatever domain you own). Cloudflare will handle the DNS setup automatically if your domain is already on Cloudflare.

---

## File Structure Reference

```
/
├── index.html        Home page
├── about.html        About the club
├── hams.html         Licensed operators list
├── repeater.html     Repeater details
├── gallery.html      Photo gallery
├── contact.html      Contact form
├── styles.css        All visual styling (do not edit unless you know CSS)
├── nav.js            Mobile menu behaviour (do not edit)
├── favicon.svg       Browser tab icon
├── data/
│   ├── posts.json    Home page news posts  <-- edit this to add news
│   ├── hams.json     Operators list        <-- edit this to add operators
│   └── gallery.json  Gallery photos        <-- edit this to add photos
├── images/           Put gallery photos here (create this folder if needed)
└── oldHamSite/       Original site files for reference only, not part of the live site
```
