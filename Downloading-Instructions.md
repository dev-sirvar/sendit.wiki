Once you have logged in to your GitHub account, follow these steps:

1. Go to a torrent and copy its `magnet link` 
2. Go to this page: https://github.com/dev-sirvar/sendit/blob/master/.circleci/config.yml and click on the edit icon.
3. Scroll down to line 44 and replace `MAGNET_LINK` with the magnet link of the torrent you copied. Make sure you paste the link inside the quotes that are already there.
4. Scroll to the bottom and add some message, preferably the name of the file you are downloading to keep it unique. 
5. Click the green button to propose the file change.
6. It will ask to open a pull request, go ahead and open it.
7. Once your pull request is open, the file will being to download. You should see your PR here: https://github.com/dev-sirvar/sendit/pulls
8. Click on your PR from that page and you should see a `Show all checks` button. When you click that, you will see 2 yellow circles.
9. If it shows CircleCi running, your file is downloading
10. Check back often, when your file is done downloading, `sendit` will turn green. Click on the `details` link next to `sendit` and it will take you to `Firefox Send`
11. Download your file from there. Once downloaded, go back to the pull request and close it at the very bottom.