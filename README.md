# Custom Dropdown

A reusable custom dropdown component built with React, TypeScript, and CSS. This project was created as part of the [roadmap.sh Custom Dropdown project](https://roadmap.sh/projects/custom-dropdown).

## Overview

The Custom Dropdown provides an interactive alternative to the native HTML select element. It allows users to choose an option from a list through mouse or keyboard interaction.

The component supports placeholder, open, active, and selected states, as well as disabled options and accessibility attributes.

## Features

- Custom dropdown interface with a placeholder.
- Open and close interactions.
- Selected option highlighting.
- Controlled and uncontrolled component modes.
- Keyboard navigation.
- Disabled dropdown and individual disabled options.
- Outside-click handling.
- Accessibility support with ARIA attributes.
- Unique listbox IDs for multiple component instances.
- Unit and interaction tests.

## Tech Stack

- React
- TypeScript
- CSS
- Vite
- Vitest
- React Testing Library

## Getting Started

### Prerequisites

Make sure you have Node.js and npm installed.

### Installation

Clone the repository:

```bash
git clone https://github.com/mykytapilec/custom-dropdown.git
```

Navigate to the project directory:

```bash
cd custom-dropdown
```

Install dependencies:

```bash
npm install
```

### Development

Start the development server:

```bash
npm run dev
```

Vite will display the local URL in the terminal.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the development server. |
| `npm run build` | Runs TypeScript checks and creates a production build. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint` | Runs ESLint. |
| `npm test` | Runs the test suite once. |
| `npm run test:watch` | Runs tests in watch mode. |

## Component Usage

Import the component and its option type:

```tsx
import { useState } from 'react';
import {
  CustomDropdown,
  type DropdownOption,
} from './components/CustomDropdown/CustomDropdown';

const options: DropdownOption[] = [
  { label: 'React', value: 'react' },
  { label: 'Vue', value: 'vue' },
  { label: 'Angular', value: 'angular' },
];

function App() {
  const [selectedValue, setSelectedValue] = useState('');

  return (
    <CustomDropdown
      options={options}
      value={selectedValue}
      onChange={setSelectedValue}
      placeholder="Choose a framework"
      ariaLabel="Framework"
    />
  );
}
```

The example above uses the controlled component mode: the parent component manages the selected value through React state.

### Uncontrolled Usage

You can also use the component with `defaultValue` and let it manage its own selected value:

```tsx
<CustomDropdown
  options={options}
  defaultValue="react"
  placeholder="Choose a framework"
  ariaLabel="Framework"
/>
```

## Component Props

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `DropdownOption[]` | Required | List of available options. |
| `value` | `string` | `undefined` | Selected value for controlled usage. |
| `defaultValue` | `string` | `undefined` | Initial selected value for uncontrolled usage. |
| `onChange` | `(value: string) => void` | `undefined` | Callback invoked when an option is selected. |
| `placeholder` | `string` | `"Select an option"` | Text displayed when no option is selected. |
| `disabled` | `boolean` | `false` | Disables the dropdown. |
| `ariaLabel` | `string` | `"Select an option"` | Accessible label for the dropdown. |
| `id` | `string` | Generated ID | Optional ID used to identify the dropdown instance. |

### DropdownOption

Each option has the following structure:

```tsx
interface DropdownOption {
  label: string;
  value: string;
  disabled?: boolean;
}
```

- `label` — text displayed to the user.
- `value` — unique option value.
- `disabled` — prevents the option from being selected when set to `true`.

## Keyboard Navigation

The dropdown supports the following keyboard interactions:

| Key | Behavior |
| --- | --- |
| `ArrowDown` | Opens the dropdown or moves to the next enabled option. |
| `ArrowUp` | Opens the dropdown or moves to the previous enabled option. |
| `Home` | Moves to the first enabled option. |
| `End` | Moves to the last enabled option. |
| `Enter` | Opens the dropdown or selects the active option. |
| `Space` | Opens the dropdown or selects the active option. |
| `Escape` | Closes the dropdown and restores focus to the trigger. |
| `Tab` | Closes the dropdown. |

Disabled options are skipped during keyboard navigation.

## Accessibility

The component uses semantic and ARIA attributes to communicate its state:

- `aria-haspopup="listbox"` identifies the dropdown trigger.
- `aria-expanded` indicates whether the list is open.
- `aria-controls` associates the trigger with its listbox.
- `aria-activedescendant` identifies the currently active option.
- `aria-selected` identifies the selected option.
- `aria-disabled` identifies disabled options.

The component also supports a configurable accessible label through the `ariaLabel` prop.

## Project Structure

```text
custom-dropdown/
├── src/
│   ├── components/
│   │   └── CustomDropdown/
│   │       ├── CustomDropdown.tsx
│   │       ├── CustomDropdown.css
│   │       └── CustomDropdown.test.tsx
│   ├── test/
│   │   ├── setup.test.ts
│   │   └── setup.ts
│   ├── assets/
│   ├── App.tsx
│   ├── App.css
│   ├── index.css
│   └── main.tsx
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## Testing

Run the test suite:

```bash
npm test
```

The tests cover component rendering, selection behavior, keyboard interactions, disabled states, accessibility attributes, and dropdown interactions.

## Roadmap Project

This project was built as part of the roadmap.sh frontend development practice projects.

- [Custom Dropdown — Project Requirements](https://roadmap.sh/projects/custom-dropdown)
- [Community Solutions](https://roadmap.sh/projects/custom-dropdown/solutions)

## License

This project is available for educational and portfolio purposes.