# 🗃️ Conventions

This page describes the different conventions used in project development. 

## 🪟 Framework

The project uses the following frameworks:

| Framework                  | Description                                                                                                          |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [React][react]             | A JavaScript library for building user interfaces.                                                                   |
| [Storybook][storybook]     | An open-source tool for building UI components and pages in isolation.                                               | 
| [Tailwindcss][tailwindcss] | A utility-first CSS framework packed with classes that can be composed to build any design, directly in your markup. |
| [D3.js][d3js]              | A JavaScript library for manipulating documents based on data; used for building interactive data visualizations.    |  
## 📁 Components

The Web UI consists of a set of components stored in the [./src/components][components] folder.

Each component has multiple files that are stored in a folder with the same name as the component;
for example, the `Button` component's files are stored in the `./src/components/Button` folder.

The component's folder contains the following files (where `[Component]` is replaced by the 
component's name):

| File Name                  | Description                                                |
| -------------------------- | ---------------------------------------------------------- |
| `[Component].tsx`          | The component's main source file.                          |
| `[Component].module.scss`  | The style sheet used to style the component's elements.    |
| `[Component].stories.tsx`  | The storybook associated file for designing the component. |
| `index.tsx`                | The index file that exports the component.                 |



[react]: https://reactjs.org/
[storybook]: https://storybook.js.org/
[tailwindcss]: https://tailwindcss.com/
[d3js]: https://d3js.org/
[components]: https://github.com/Infominer-JSI/web-ui/tree/main/src/components