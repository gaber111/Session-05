# Session 05 – Links, Lists, Tables and Media

**One long page that uses the whole HTML toolbox from the first five sessions: links, lists, a table, embedded pages, video, audio and a form.**

![HTML5](https://img.shields.io/badge/HTML5-1f2937?style=flat-square)

🔗 **Live demo:** [https://gaber111.github.io/Session-05/](https://gaber111.github.io/Session-05/)

## 📖 1. Project Overview

Session 05 was the first page that put everything together instead of practising one tag at a time. It is a single document, built section by section:

- the six heading levels and a paragraph, as in the earlier sessions;
- a wallpaper section with two images sized by their `width` and `height` attributes;
- a navigation section with a link to a second page in the folder, plus links out to Google, Facebook, WhatsApp, Telegram, Messenger, an email address and a phone number;
- a table of names and favourite colours, where the shared last name is one cell merged down two rows with `rowspan`;
- an ordered list using letters (`type="a"`), and an unordered list;
- three embedded pages in `iframe`s: the Bootstrap site, a YouTube video and a Google Maps view of the Eiffel Tower;
- a local video with `controls loop preload`, and a local audio file with `controls`;
- a form inside a `fieldset`, with text, email and password inputs, radio buttons, checkboxes and a file input.

Two small practice pages, `About.html` and `Login.html` / `Register.html`, are kept in the folder as well.

## 📁 2. Project Structure

```text
📦 Session-05
 ┗ 📂 Session 05/
   ┣ 📜 index.html
   ┣ 📜 About.html
   ┣ 📜 Login.html
   ┣ 📜 Register.html
   ┣ 📂 image/
   ┃ ┗ 📜 image1 (1).jpg … image1 (4).jpg
   ┗ 📂 img/
     ┣ 📜 001 (1).jpg
     ┣ 📜 002.png
     ┣ 📜 003.jpg
     ┣ 📜 Ahmed Gaber (@ahmedd.gaberr).mp4
     ┗ 📜 سورة الفاتحة مشاري راشد العفاسي mp3.mp3
```

### File Description

| File / Folder | Description |
| --- | --- |
| `index.html` | The main page: every section listed above. |
| `About.html` | A short second page ("About Me"), reached from the navigation section. |
| `Login.html` / `Register.html` | Two small practice pages with just a heading each. |
| `img/` | The pictures, the video and the audio file the page loads. |
| `image/` | A second set of images kept with the page. |

## 🛠️ 3. Concepts Used

### 3.1 Lists

| Tag / Attribute | What it does here |
| --- | --- |
| `ol` | A numbered list. `type="a"` switches the markers to letters. |
| `ul` | A bulleted list, used for the names and the places. |
| `li` | One item in either list. |

```html
<ol type="a">
  <li>black</li>
  <li>red</li>
</ol>
```

### 3.2 Embedded pages with `iframe`

| Attribute | What it does here |
| --- | --- |
| `src` | The page that gets loaded inside this one — a site, a YouTube embed or a Maps embed. |
| `width` / `height` | The size of the frame. |
| `loading="lazy"` | On the map: it loads only when it comes into view. |
| `allowfullscreen` | Lets the YouTube player go full screen. |

### 3.3 Video and audio

| Attribute | What it does here |
| --- | --- |
| `controls` | Gives the player its play button, volume and timeline. |
| `loop` / `preload` | The video restarts by itself and is preloaded in the background. |
| `source src` | Points at the local `.mp4` and `.mp3` files inside `img/`. |

```html
<video controls loop preload="auto" width="600" height="400">
  <source src="img/Ahmed Gaber (@ahmedd.gaberr).mp4" />
</video>

<audio controls>
  <source src="img/سورة الفاتحة مشاري راشد العفاسي mp3.mp3" />
</audio>
```

### 3.4 A form

| Tag / Attribute | What it does here |
| --- | --- |
| `form method="get"` | The form is markup only: `get` would send the values in the address bar, and no server receives them. |
| `fieldset` / `legend` | Group the inputs under the heading "Personal Information". |
| `type="text" / "email" / "password"` | One-line inputs; the browser checks the email format and hides the password. |
| `type="radio"` | One choice out of a group — the gender field, with `required` on the first option. |
| `type="checkbox"` | Any number of choices — the sports field. |
| `type="file"` | Opens the file picker for a CV. |

## ▶️ 4. How to Run

Open `Session 05/index.html` in a browser and keep the `img`, `image` and the other `.html` files beside it. The page needs no server; the embedded sites and the YouTube player need an internet connection, the video and audio play from the local files.

## 📝 5. What I Learned

- `iframe` is a window onto another page: the page inside keeps its own scroll and its own content, and the frame needs a size or it collapses.
- Video and audio are only usable with `controls`; without it the browser shows nothing to press.
- A form on its own does nothing. `method` and `action` decide where the values go, and with `method="get"` they end up visible in the URL.
- A local folder ignores the difference between `About.html` and `about.html`, but a web server does not, so a link has to match the file name exactly.
