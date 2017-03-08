* Deploy Cycle
  * Auto update revisions
    * package.json
    * src/constants.js
    * .github/ISSUE_TEMPLATE.md
  * rebuild three.js: npm run build-uglify
  * git commit revision to dev : git commit -m "r84"
  * git merge dev to master: git checkout master & git merge dev 
  * Add new github release
    * add basic changelog based on commits: git log --pretty=oneline r83..r84
  * add npm release
  * add bower release
  * Auto update revisions to dev
    * package.json
    * src/constants.js
