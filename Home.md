* [Bugs / Workarounds](Bugs)
* [Cookbook](Cookbook)
* [To Do](TODO)


# Notes
* When running system tests on linux (including in Docker), you need to use this command:
  `xvfb-run --auto-servernum --server-args='-screen 0 1920x1080x24' npm run test`