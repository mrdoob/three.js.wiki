* Deploy Cycle
  * Auto update revisions
    * package.json
    * src/constants.js
    * .github/ISSUE_TEMPLATE.md
  * rebuild three.js
  * git commit revision to dev
  * git merge dev to master 
  * Add new github release
    * add basic changelog based on commits: git log --pretty=oneline r83..r84
  * add npm release
  * add bower release
  * Auto update revisions to dev
    * package.json
    * src/constants.js
