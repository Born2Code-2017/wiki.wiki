# Come pubblicare su GitHub.io

Per la fine del corso, i progetti **devono** essere live su github.io **nella pagina dell'organizzazione**,
ovvero all'indirizzo:

`https://Born2Code-2017.github.io/<nome repository>/`

Di seguito le istruzioni su come fare.

## Istruzioni
- Creare il branch gh-pages, dal sito di GitHub o dall'applicazione desktop o da linea di comando:

   `git branch gh-pages`

- Installare il tool [angular-cli-ghpages](https://www.npmjs.com/package/angular-cli-ghpages):

   `npm i -g angular-cli-ghpages`

- Fare il build del progetto specificando il base href e caricarlo su github:

   `ng build --prod --base-href "https://Born2Code-2017.github.io/<nome repository>/"`

   `angular-cli-ghpages`

- DONE! Go to `https://Born2Code-2017.github.io/<nome repository>/` and check that everything is OK!
