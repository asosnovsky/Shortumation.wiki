# Folder Structure

This repo is a monorepo that contains both frontend and backend code.

Anything not documented below is subject to be deprecated in the near future.

```bash
.
├── api # contains API code
│   ├── Makefile # commands specific to the development of the backend
│   ├── pyproject.toml 
│   ├── setup.py
│   ├── src # source code for backend
│   └── tests # tests for backend
├── webapp # contains the frontend
│   ├── public
│   ├── src
│   ├── tsconfig.json
│   ├── package.json
│   └── yarn.lock
├── docker # contains docker related scripts
├── example 
├── notes # contains development notes (to be deprecated)
├── sample_config # example config to run this locally
├── docker-compose.build.yaml # minimal docker-compose requirement to build the project locally
├── docker-compose.test.yaml # minimal docker-compose requirement to test the project locally
├── Dockerfile # base image for the addon
└── Makefile # helper commands for building/running the project locally
```

## Prequesites

I am currently using [VSCode](https://code.visualstudio.com/) for development of both the backend and frontend. This repo has some configurations that make using this editor nicer to use. (But feel free to use whatever you want!). 

In general you do need the following installed:

- https://nodejs.org/en/
- https://yarnpkg.com/
- https://www.python.org/
- https://www.docker.com/

## Backend (API)

Currently the API is written with [Python 3.9+](https://python.org/) using the [FastAPI](https://fastapi.tiangolo.com/) framework. The project utilises [pytest](https://docs.pytest.org/en/7.1.x/) as the framework for testing and relies heavily on [python optional typing system](https://www.pythonsheets.com/notes/python-typing.html) for correctness.

### Setup Local Development

I would suggest opening the project from the `./api` folder rather than the root level of the project. While in the `./api` folder run the command `make setup`. This will configure a python virtual environment with all of the required dependencies for local development. To see other commands read the [api readme](https://github.com/asosnovsky/Shortumation/blob/main/api/README.md).

## Frontend 

The frontend is created using [`create-react-app`](https://create-react-app.dev/docs/getting-started/) we use the following:

- [React](https://reactjs.org/) as the overall framework
- [Typescript](https://www.typescriptlang.org/) as the language
- [React-Flow](https://reactflow.dev/) for graphing the automations
- [MUI](https://mui.com/) for most base components
- [Storybook](https://storybook.js.org/) for prototyping components
- [Yarn](https://yarnpkg.com/) as the package manager

### Setup Local Development

While in the `./webapp` folder run the following `yarn` to get set up. Next run `yarn storybook` to spin up the prototyping dashboards and get coding or run `yarn start` to host the actual UI locally. 

Please note that in this mode the websocket will not work unless you run the backend locally using `cd ../api && make run-local`. 