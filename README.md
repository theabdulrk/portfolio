# ARK / Explore my world

Personal portfolio of **Abdul Rehaman Khan**, a BCA (AI / ML) student in Bengaluru exploring AI, machine learning and data.

## Features

- Six sections: World, Work, About, Lab, Contact and CV
- **Data Catcher**, a 30-second catch game
- Flashcard demo and sample chart (illustrative data)
- Orbiting skills view and a mini terminal
- Light / dark theme and Dev mode
- Contact form that opens the visitor's email app
- Résumé PDF viewer with open and download buttons
- Responsive layout with reduced-motion support

## Tech stack

HTML, CSS, JavaScript, Canvas, SVG and [GSAP](https://gsap.com/) 3.12.5. No build step.

## Project structure

```
.
├── ARK.html     # the whole site
├── resume.pdf   # your résumé (add this yourself)
└── README.md
```

## Run locally

1. Keep `ARK.html` and `resume.pdf` in the same folder. The PDF name must match exactly.
2. Open `ARK.html` in a browser.

GSAP and the fonts load from the internet. Offline, the site uses fallback fonts and skips GSAP animations.

## Controls

| Action | How |
|---|---|
| Move the game basket | Mouse, drag, on-screen buttons, `←` `→` or `A` `D` |
| Toggle theme | `◐` button |
| Toggle Dev mode | `</> Dev mode` button, or type `dev` outside a text field |
| List terminal commands | Type `help` in the Lab terminal |

Game scoring: tool chips give 1 point, `AI` gives 2, and `bug` takes away 1.

## Deploy with GitHub Pages

1. Rename `ARK.html` to `index.html`.
2. Upload `index.html`, `resume.pdf` and `README.md` to a repository.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

A published résumé is publicly visible, so remove any details you don't want to share.

## Contact

- Email: saitkhan460@gmail.com
- GitHub: [theabdulrk](https://github.com/theabdulrk)
- LinkedIn: [Abdul Rehman Khan](https://www.linkedin.com/in/abdul-rehman-khan-6a03443a4/)
