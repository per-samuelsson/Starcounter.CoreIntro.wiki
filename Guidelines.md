## Structure and init inspiration
Try not to diverge from [this guide](
https://dotnet.github.io/docs/scenarios/solution-authoring/cli-golden-path.html). If we need to, document why.

## NuGet
A single `NuGet.config` in repo root. Clear all inherited feeds. Only **default feed** added.

## Projects
Only `project.json` and repo root single `global.json`.

## IDE and debugger
Are you sure? Read [this](https://github.com/per-samuelsson/Starcounter.CoreIntro/wiki/Debugging-and-IDE).

## Starcounter single host auto starter
Don't allow any Starcounter process to run at startup; hint about `staradmin kill all`. The start **pnext** backend processes in concert, after first assuring the database is created. Include optional "AutoCreateDatabase"; create the database in %repo root%\db. Make that ignored.
