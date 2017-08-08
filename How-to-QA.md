⚠️ __Note: Running all of the migration steps takes some time, please be patient__ 🙏 ⚠️ 

### Installing dependencies

1. [Install `yarn`](https://yarnpkg.com/lang/en/docs/install/) (favour brew)
2. Install `ts-node`, and `typescript`: `yarn add global ts-node typescript`
3. Whilst developing, it's been easy to use the [demo_apps/v1/basic_ticket_sample_app for testing](https://github.com/zendesk/demo_apps/tree/master/v1/basic_ticket_sample_app).  I'd recommend using that for QA, as a starting point.
4. Clone the App Migrator to your laptop, like `git clone git@github.com:zendesk/zendesk_app_migrator.git`.  Easiest would be to put the working copy alongside other Zendesk projects. Typically, somewhere like `~/Code/zendesk/`. 
5. If you don't have the demo apps on your laptop, might as well clone those too, i.e. `git clone git@github.com:zendesk/demo_apps.git` so that they are in `~/Code/zendesk/demo_apps`.
6. In your Terminal, change to the migrator directory, like `cd ~/Code/zendesk/zendesk_app_migrator`
7. Run `yarn install`

### Running the migrator

Run the migrator, passing the path (on your laptop) to the demo_app (or whichever app is being migrated), like: `ts-node src/index.ts migrate --path ~/Code/zendesk/demo_apps/v1/basic_ticket_sample_app`.

Each time the migrator runs, it will create a new directory on the file system under `tmp`, the actual location of the directory will be logged out at the beginning of the migration.  The log entry will look something like:
```
App will be migrated from: /Users/svizzari/Code/zendesk/demo_apps/v1/basic_ticket_sample_app
App will be migrated to: /Users/svizzari/Code/zendesk/zendesk_app_migrator/tmp/y0ZrCV
```


