# Fesbeth Academy website

## Put it online with GitHub Pages
**First unzip this file on your computer.** GitHub cannot unpack a zip, so upload the files inside it, not the zip itself.

1. On github.com, create a new public repository, for example `fesbeth-academy`.
2. Click **Add file > Upload files**, drag in everything from the unzipped folder (`index.html`, `posts.json`, `README.md`, `.nojekyll`, and the `images` and `uploads` folders), then **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/fesbeth-academy/`.

## Add an announcement or report
1. Upload any picture or PDF into the `uploads` folder (**Add file > Upload files**). Use simple file names, for example `term-3-report.pdf`.
2. Open `posts.json`, click the pencil icon, and add an entry like this (separate entries with commas):

```json
[
  {
    "type": "announcement",
    "title": "Term 1 opening day",
    "date": "2027-01-04",
    "text": "Learners report back on Monday 4 January.",
    "img": "uploads/opening-day.jpg",
    "doc": "uploads/term-1-letter.pdf",
    "docName": "Term 1 letter"
  }
]
```
`type` is `announcement` or `report`. `img`, `doc` and `docName` are optional. Documents must be PDFs. Click **Commit changes**, and the post appears within a minute.

## Change other text
Open `index.html`, click the pencil icon, and edit the text (phone numbers, interview dates, and so on).

## Before launch
Confirm permission to use the photos (some came from Google Maps contributors) and the school's approval to show learners' pictures.
