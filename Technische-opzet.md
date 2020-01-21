## Technical notes

### Build process
The app gets build after you run `npm run generate`. After it runs the `pregenerate` script (which rewrites the csv files to JSON and cleanes it (more on that later)) it builds out the app and serves all in the `dist` folder which leaves you with just an index.html for every page and all static assets. The dist folder is also the folder that gets served on Netlify.

> We chose to clean the data pre-build so it doesn't have to happen on page load and therefore our website is faster than yours. - Kris Kuiper

### Libraries and frameworks used

#### Nuxt
This project is built using [http://nuxtjs.org/](Nuxt). Nuxt uses Vue components to build out your web application. With Nuxt you get server-side rendering out of the box. The first page view gets server-side rendered, therefore the user doesn't see an empty page before all JavaScript kicks in as you can see when you go to our live version.

#### Vuex
For handling app-wide state we use [https://vuex.vuejs.org/guide/](Vuex), which comes built in with Nuxt. Using such a store (you can think of it as Redux, but for Vue) makes handling state very easy. You can commit mutations to the store and map component state to store state by using `mapGetters` or `mapState`.

#### ChartJS


### Hosting
The application is proudly hosted on [https://www.netlify.com/](Netlify). We can do this because Nuxt serves out a static site when running `nuxt generate`.