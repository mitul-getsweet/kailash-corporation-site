# Kailash Corporation website

A one-page portfolio site for Kailash Corporation in a light theme. The opening scroll story layers real photos of a wooden spoon, fork, knife, straw, paper cup and plastic glass in front of and behind the gold logo and company name, racks focus between them, gathers them into a banded bundle, and pulls it apart in an exploded view. After that come the product catalogue, about and contact sections.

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

The product photos are free stock photos from [Pexels](https://www.pexels.com/license/), used until Kailash's own product photos are ready:

- Fork, knife, spoon and straw cutouts: https://www.pexels.com/photo/wooden-cutlery-and-tube-with-brush-on-marble-table-4397817/
- Paper cup: https://www.pexels.com/photo/a-coffee-cup-on-a-white-background-8015715/
- Clear cup with iced coffee: https://www.pexels.com/photo/refreshing-iced-coffee-with-milk-on-white-background-38519299/
- Ice cream stick: https://www.pexels.com/photo/chocolate-ice-cream-bar-with-chocolate-shavings-38321419/
- Toothpicks: https://www.pexels.com/photo/close-up-shot-of-toothpicks-12246685/
- Bamboo skewers: https://www.pexels.com/photo/a-delicious-assorted-grilled-food-on-stick-9200388/
- Straws: https://www.pexels.com/photo/close-up-photo-of-a-box-of-drinking-straws-9475306/
- Bouffant caps: https://www.pexels.com/photo/chefs-cooking-in-a-kitchen-while-wearing-face-masks-7488820/
- Gloves: https://www.pexels.com/photo/a-pair-of-blue-latex-gloves-7856715/

Still without a photo: wooden spork, ice cream spoon, wooden stirrer, magic tablet tissue and gold foil sweet tray.

## What's still a placeholder

- Address, phone, email and hours in the Contact section
- Sizes, materials and pack details for every product ("to confirm")
- The About text

## Built with

- [GSAP 3.12.5 + ScrollTrigger](https://gsap.com) for the scroll animation
- [Lenis 1.1.13](https://github.com/darkroomengineering/lenis) for smooth scrolling
