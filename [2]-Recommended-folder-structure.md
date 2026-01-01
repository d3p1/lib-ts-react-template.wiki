## Introduction

The main goal of this section is to recommend an opinionated approach to structure your library development.

## Folder structure

My recommended folder structure looks as follows:

```bash
├── core
│   ├── app
│   ├── etc
│   ├── services
│   ├── types
│   └── utils
├── react
│   ├── components
│   ├── hooks
│   └── types
```

Here is a brief explanation:

- `core/`: This directory contains the vanilla version of the library.

    - `core/app/`: This folder encloses feature-level implementations that orchestrate components (could also work as a dependency injection manager - DI container) and services to deliver complete, reusable application features.

    - `core/etc/`: This folder is intended for constants and configuration objects.

    - `core/services/`: This folder encapsulates business logic, rules, and workflows.

    - `core/utils/`: This folder is intended to be used for generic, reusable helper functions.

    - `core/types/`: This folder contains type definitions.


- `react/`: This directory contains the React version of the library.

    - `react/components/`: This directory is intended to be used for reusable components.

    - `react/hooks/`: This directory is intended to be used for hooks. 

    - `react/types/`: This folder contains type definitions.

> [!NOTE]
> Examples of libraries that use this structure are [`img2pxl`](https://github.com/d3p1/img2pxl) and [`thr2pxl`](https://github.com/d3p1/thr2pxl).