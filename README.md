# Ondřej Dudáček — Photography Portfolio

<p align="center">
  <img src="src/imgs/cover2560.webp" alt="Photography portfolio cover" width="100%">
</p>

<p align="center">
  A photography portfolio and showcase website, created as a second-year school project
  for the Web Applications course (WBA).
</p>

<p align="center">
  <a href="https://dudacek.eu/">Live website</a> ·
  <a href="https://github.com/OndrejDudacek/WBA-zaverecna-prace-2024">Source code</a>
</p>

## About

This project is a personal portfolio for photographer **Ondřej Dudáček**, showcasing his work and creative interests. It brings together a curated photo gallery, information about the photographer and his equipment, and a way for visitors to get in touch.

The site was built as a final project for **Web Applications (WBA)** at Smíchov Secondary Technical School and Grammar School. Its interface and portfolio content are currently in Czech.

## Highlights

- **Photography gallery** with filters for portraits, film, marketing and street photography.
- **Photo viewer** that opens full-size images and displays available camera and exposure details.
- **About page** covering the photographer, his equipment and creative motivation, with an embedded CV.
- **Contact form** connected to Web3Forms.
- **Reusable navigation** built with native JavaScript Web Components.
- **Responsive layouts** for smaller screens.
- Custom photography, visual design and page content.

## Built with

- Semantic **HTML**
- **CSS** for layout, styling and responsive breakpoints
- **Vanilla JavaScript** and native Web Components
- **JSON** for the gallery image data
- **Web3Forms** for contact form submissions

No frontend framework or package installation is needed to run the website. The optional helper scripts in `src/scripts/` use Node.js packages for image processing and file tasks.

## Run locally

Serve `src/` over HTTP so that JavaScript modules and gallery data load correctly:

```bash
python3 -m http.server 8000 --directory src
```

Then open [http://localhost:8000](http://localhost:8000). Stop the server with `Ctrl+C`.

## Project structure

```text
src/
├── index.html                 # Home page
├── photography.html           # Filterable photo gallery
├── about.html                 # Photographer profile and CV
├── contact.html               # Contact form
├── imgs/                      # Site and gallery photography
├── js/
│   ├── components/            # Shared header and footer components
│   ├── images-array.JSON      # Gallery image paths and metadata
│   └── index.js               # Shared page interactions
├── styles/                    # Reset and site styles
└── scripts/                   # Optional Node.js helper scripts
```

## Project documentation

- [Original project brief](src/Zadani.md)
- [Figma design](https://www.figma.com/file/Trk8xx6SlYzlZiK37pFJ4R/Str%C3%A1nka?type=design&node-id=64%3A34&mode=design&t=QbPBhsK6DalvpGrz-1)

---

Created by **Ondřej Dudáček** · School project, 2024
