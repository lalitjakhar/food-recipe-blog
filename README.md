![Recipe blog screenshot](https://github.com/jakharzyneto/blogs-ui/assets/158440099/358ea2bf-b25d-48b3-950f-3ae3f01b7e0b)

# Food Recipe Blog

A responsive recipe blog built with Next.js (App Router) and Material UI. Pages for blogs, about us, contact and orders, with a reusable component library.

**Live demo:** https://food-recipe-blog-lime.vercel.app

## Features

- App Router pages: home, blogs, about us, contact us and orders
- Reusable components: navbar, footer, hero sections and FAQ
- Carousel built with react-slick and slick-carousel
- Responsive layout with Material UI and Emotion

## Tech stack

Next.js · React · Material UI · Emotion · react-slick

## Getting started

```bash
git clone https://github.com/lalitjakhar/food-recipe-blog.git
cd food-recipe-blog
npm install
npm run dev
```

Open http://localhost:3000.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
app/
  page.js              # home
  blogs/               # blog listing
  about-us/            # about page
  contact-us/          # contact page
  orders/              # orders page
  components/          # shared and page components
```
