# Kailash Corporation website

A one-page portfolio site for Kailash Corporation in a light theme. The opening scroll story starts with a 3D corrugated Kailash carton: its taped flaps fold open, real photos of a wooden fork, spoon, knife, straw, paper cup and plastic glass rise out one by one and orbit the gold logo and company name, passing in front of and behind it, then land in a labelled exploded line-up. After that come the product catalogue, about and contact sections. `concepts/` holds the three animation previews the opening was chosen from.

## Files

- `index.html`: the whole page (HTML, CSS and JavaScript)
- `img/`: product cutouts (sharp and soft-focus versions), product photos and the logo
- `assets/`: the original logo files

## Run it on your computer

The page loads GSAP and Lenis from public CDNs, so you need an internet connection.

**Quickest:** double-click `index.html` to open it in Chrome or Edge.

**With a local server** (recommended, behaves like a real website). Install [Node.js](https://nodejs.org), then in this folder run:

```
npx serve .
```

and open the address it prints (usually http://localhost:3000).

To get the latest version after an update, run `git pull` in this folder.

## Photos

The paper cup and plastic glass photos are Kailash's own. The other product photos are free stock photos from [Pexels](https://www.pexels.com/license/), used until Kailash's own product photos are ready:

- Fork, knife, spoon and straw cutouts: https://www.pexels.com/photo/wooden-cutlery-and-tube-with-brush-on-marble-table-4397817/
- Ice cream stick: https://www.pexels.com/photo/chocolate-ice-cream-bar-with-chocolate-shavings-38321419/
- Toothpicks: https://www.pexels.com/photo/close-up-shot-of-toothpicks-12246685/
- Bamboo skewers: https://www.pexels.com/photo/a-delicious-assorted-grilled-food-on-stick-9200388/
- Straws: https://www.pexels.com/photo/close-up-photo-of-a-box-of-drinking-straws-9475306/
- Bouffant caps: https://www.pexels.com/photo/chefs-cooking-in-a-kitchen-while-wearing-face-masks-7488820/
- Gloves: https://www.pexels.com/photo/a-pair-of-blue-latex-gloves-7856715/
- Carton texture: https://www.pexels.com/photo/close-up-of-cardboard-canvas-surface-16549277/ and https://pexels.com/photo/brown-cardboard-close-up-corrugated-479450

Still without a photo: wooden spork, ice cream spoon, wooden stirrer, magic tablet tissue and gold foil sweet tray.

## What's still a placeholder

- Address, phone, email and hours in the Contact section
- Sizes, materials and pack details for every product ("to confirm")
- The About text

## Built with

- [GSAP 3.12.5 + ScrollTrigger](https://gsap.com) for the scroll animation
- [Lenis 1.1.13](https://github.com/darkroomengineering/lenis) for smooth scrolling
