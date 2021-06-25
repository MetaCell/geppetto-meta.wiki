Remove geppetto-client dependency from geppetto-core

* [ ] GEPPETTO.Manager dependency to Model must be removed, `resolveImportValue`, `fetchVariables`, `resolveImportType`
* [ ] GEPPETTO.CommandController, purpose is logging so we can remove it without breaking anything
* [ ] GEPPETTO.Utility -> we already have `Utility.js` in geppetto-core, just have to use it instead of `GEPPETTO.Utility`
* [ ] GEPPETTO.SceneController
* [ ] GEPPETTO.MessageSocket use in `ProjectNode`
* [ ] GEPPETTO.SceneController, it's used but it was already removed!


Proposal: Removal of Project functionality?

Remove *pages/geppetto* completely, we can leave ejs template if we want to use it to copy paste to new project