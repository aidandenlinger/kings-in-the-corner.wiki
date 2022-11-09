We're using [Stack](https://docs.haskellstack.org/en/stable/), a Haskell project manager. Adding dependencies is documented [here](https://docs.haskellstack.org/en/stable/GUIDE/#adding-dependencies), but it was a bit of a pain to really piece it together. I'm noting what worked for me here

- Check [Stackage LTS 19.32](https://www.stackage.org/lts-19.32) to see if the package is there. If it is, then the package is already included and we don't need to change the `stack.yaml`.
  - If it isn't in our stackage, you need to add it to `extra-deps` in `stack.yaml`. You add `package-name@version` in `extra-deps`.
- Then, go to `package.yaml`, go to our library dependencies, and add `- package-name`.
- If all goes well, it should successfully build with `stack build`.