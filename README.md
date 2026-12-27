[README.md](https://github.com/user-attachments/files/36894366/README.md)
# Albin Sayyid Agnar: portfolio

The portfolio website of Albin Sayyid Agnar (Asa), a content strategist, copywriter and content writer working in Indonesian and English.

It is a single static page: plain HTML, CSS and JavaScript, with no framework, dependencies or build step.

## What's on the site

- Three case studies: Lokersurabayatop, Waris Sampoerna Gold and Bank Neo Commerce
- A full version and a 30-second version of each case study
- An Indonesian/English switch for the copy in the Waris and Bank Neo case studies
- Light and dark mode, which follows the visitor's device until they choose
- Contact by WhatsApp, email and LinkedIn
- Layouts for phones, tablets and computers, and no animation for visitors who turn on reduced motion

## Files

```
index.html   the whole site: content, styles and scripts
img/         photos, project images and client logos
README.md    this file
```

Keep `index.html` and `img/` together, or the images won't load.

## View it on your computer

Download the files and open `index.html` in a browser. The fonts (Inter Tight and Newsreader) load from Google Fonts, so you need an internet connection to see them.

## Edit it

Open `index.html` in a text editor and search for the text in the second column.

| To change | Search for |
| --- | --- |
| Name, email and WhatsApp number | `const SITE` |
| Main headline | `<section class="hero"` |
| Services ("What do you need?") | `const needs` |
| Moving client logos | `Client logos` |
| Speed of the logos | `animation:slide` (a lower number of seconds is faster) |
| Case studies | `id="case-loker"`, `id="case-waris"`, `id="case-neo"` |
| Colours and fonts | `:root{` |

Write the WhatsApp number with the country code first and digits only. Leave it empty to hide every WhatsApp link.

## Put it online

Any static host works.

**Vercel:** choose **Add New → Project**, import this repository, set the framework preset to **Other**, leave the build settings empty and deploy. After that, every push to `main` updates the live site.

## Rights

The text and design belong to Albin Sayyid Agnar. Client names, logos and campaign images belong to their owners and are shown here as examples of work. Please don't reuse them without permission.
