* Always make your contributions for the latest `dev` branch, not `master`.
* Create separate branches per patch or feature.
* Once done with a patch / feature do not add more commits to a feature branch (pull requests are not repository state snapshots, any change you do in that branch will be included in the pull request).
* If you add a new feature it's good to add also an example (both for showing how it's used and for testing it still works after eventual refactorings).
* If you add some assets for the examples (like textures, models, sounds, etc), make sure they have a proper license allowing for their use here (less restrictive the better).
* If you modify existing code (refactoring / optimization / bug fix), run relevant examples to check they didn't break or that there wasn't some performance regress.
* Watch out for Closure compiler warnings when building the libs, there should not be any.
* If some [GitHub issue](https://github.com/mrdoob/three.js/issues) is relevant to patch / feature, it's good to mention issue number with hash (e.g. `#2774`) in a commit message to get cross-reference in GitHub web interface.
* Format whitespace consistently with the rest of code base. See the Wiki article [Mr.doob's-Code-Style™](http://github.com/mrdoob/three.js/wiki/Mr.doob%27s-Code-Style™), and the online [mrdoobapproves](http://zz85.github.io/mrdoobapproves/) code beautifier. It is highly recommended to use an editor such as [Atom](https://atom.io/) in conjunction with an [ESLint plugin](https://atom.io/packages/linter-eslint).
* Don't include build files in Pull Requests.
* If you modify JavaScript files of the `examples` directory, then always perform your changes in the `js` directory, not `jsm`. These modules are auto-generated via `node utils/modularize.js`.