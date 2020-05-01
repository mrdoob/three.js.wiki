* Always make your contributions for the latest `dev` branch, not `master`.
* Don't include build files in Pull Requests.
* If you add a new feature it's good to add also an example and screenshot for it, for showing how it's used and for end-to-end testing.
* If you modify existing code, run relevant examples to check they didn't break and there wasn't performance regress.
* If you add some assets for the examples (models, textures, sounds, etc), make sure they have a proper license allowing for their use here, less restrictive the better.
* If some [issue](https://github.com/mrdoob/three.js/issues) is relevant to patch / feature, please mention it with hash (e.g. `#2774`) in a commit message to get cross-reference in GitHub web interface.
* Format whitespace consistently with the rest of code base. See the an article [Mr.doob's-Code-Style™](http://github.com/mrdoob/three.js/wiki/Mr.doob%27s-Code-Style™), and the online [code beautifier](http://zz85.github.io/mrdoobapproves/). It is highly recommended to use ESLint plugin and appropriate settings in your code editor.
* If you modify examples files in `examples/js` directory, then add auto-generated changes in the directory `examples/jsm` via `node utils/modularize.js`. This workflow may be changed in the future, the main idea is to keep this folders in sync.
* If end-to-end test failed in Travis and you are sure that all is correct, make a new screenshots with `npm run make-screenshot <example_1_name> ... <example_N_name>` .
* Watch out for Closure compiler warnings when building the libs, there should not be any.
* Once done with a patch / feature do not add more commits to a feature branch
* Create separate branches per patch or feature.