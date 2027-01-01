# Kailash Corporation website

A one-page 3D portfolio site for Kailash Corporation: a scroll story (hero spoon with the logo and name in the scene, straws, an exploded view of a cutlery and straw bundle) followed by the product catalogue, about and contact sections.

Everything is in `index.html`. The 3D models and product pictures are drawn in the browser with Three.js, and the logo is built into the page, so there are no other files to load. The `assets` folder keeps the logo files for reference.

## Run it on your computer

The page loads Three.js, GSAP and Lenis from public CDNs, so you need an internet connection.

**Quickest:** double-click `index.html` to open it in Chrome or Edge.

**With a local server** (recommended, behaves like a real website). Install [Node.js](https://nodejs.org), then in this folder run:

```
npx serve .
```

and open the address it prints (usually http://localhost:3000).

## What's still a placeholder

- Address, phone, email and hours in the Contact section
- Sizes, materials and pack details for every product ("to confirm")
- The About text

## Built with

- [Three.js r128](https://threejs.org) with BokehPass for depth of field
- [GSAP 3.12.5 + ScrollTrigger](https://gsap.com) for scroll animation
- [Lenis 1.1.13](https://github.com/darkroomengineering/lenis) for smooth scrolling
