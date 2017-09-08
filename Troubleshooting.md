In general, if none of the advice below for specific issues helps, please [create an Issue](https://github.com/zendesk/zendesk_app_migrator/issues/new), including as much context as possible.  Use the "Bug" and "Help Wanted" labels for your Issue.

You should also check that you have the most up-to-date version of the Migration Helper.  To check, try `yarn global upgrade zendesk_app_migrator` or `npm -g update zendesk_app_migrator`, depending on how you installed the Migration Helper.

### My install failed altogether
Was there an error message? Were you using Yarn or NPM to install?  If one failed, first try using the install command for the other.

### I don’t have a global executable called app_migrator
Were you using Yarn?  NPM is currently a more stable approach to installing globally.

### The migrate command failed at phase __
Often the clue as to why the migrate command failed is logged as an error, and should be the first point of reference for understanding the problem.  Some general things to check might be:
- Is `--path` pointing to a valid v1 app?  Perhaps test your v1 app using `zat validate` and/or `zat server`
- 

