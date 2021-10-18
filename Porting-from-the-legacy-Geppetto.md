# Porting from the legacy Geppetto
Geppetto-Meta introduces several backwards uncompatible changes from the legacy Geppetto.

## High level changes
- Monorepo: all supported library components are included in the geppetto-meta git repository
- Only Python backend (PyGeppetto)
- The frontend is divided into three libraries:
  - @metacell/geppetto-meta-core: contains the model definitions and the model factory
  - @metacell/geppetto-meta-ui: collection of ui components for neuroscience applications. Depends on geppetto-meta-core
  - @metacell/geppetto-meta-client: evolution of the legacy geppetto-client. The new client still supports the websocket backend but it is less opinionated about application workflows. Uses Redux as messaging system and the application that uses Geppetto can add other layers of actions/reducers/middlewares. Has a new widget and layout system based on flexlayout.

## Porting the frontend
### Removed apis

### Deprecated apis