Hexo is a framework for building static websites/blogs and we can write posts with markdown.

- Prerequisite
   * `Node`
   * `Git`

- Installation
  * npm install -g hexo-cli
  * (👆 may have authority issues on mac)  sudo npm install -g -unsafe-perm hexo-cli

- Development
  * hexo generate --watch // watch the changes in real time
  * hexo server // run a local server: localhost:4000 by default

- Deployment
  * hexo clean // clean the cache
  * hexo g -d // compile files and then deploy the website, be careful about the deployment before making sure the changes are good

if deploy not working saying "git not found", need to install `npm install hexo-deployer-git --save`