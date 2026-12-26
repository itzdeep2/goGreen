
# 🌱 goGreen

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![License](https://img.shields.io/github/license/itzdeep2/goGreen?style=flat-square)
![GitHub Stars](https://img.shields.io/github/stars/itzdeep2/goGreen?style=flat-square)
![GitHub Forks](https://img.shields.io/github/forks/itzdeep2/goGreen?style=flat-square)

A lightweight Node.js utility for experimenting with Git commit timestamps, contribution patterns and GitHub contribution graph artwork.

## Overview

goGreen explores how Git commit timestamps work and how dated commits are represented in GitHub's contribution graph.

It uses automated Git operations, randomized date selection and timestamp manipulation to generate synthetic Git history for experimentation and creative visualization.

## Features

- Randomized commit date generation
- Configurable commit counts through the source code
- Automated Git operations using `simple-git`
- JSON-based timestamp storage
- Cross-platform compatibility
- Lightweight command-line interface
- Contribution graph experimentation

## Requirements

- Node.js 18 or later
- npm
- Git
- A dedicated Git repository for testing

## Installation

Clone the repository:

```bash
git clone https://github.com/itzdeep2/goGreen.git
cd goGreen
```

Install the required dependencies:

```bash
npm install
```

## Usage

Review `index.js` before executing it.

```bash
node index.js
```

The original implementation generates 100 commits with randomized author dates within the past year and attempts to push them to the configured Git remote.

Use a dedicated, clearly labelled experimental repository to avoid modifying your existing project history.

## How It Works

1. Selects a random week and day within the previous year.
2. Formats the selected date using Moment.js.
3. Stores the generated timestamp in `data.json`.
4. Uses Git to create a commit with the selected author date.
5. Repeats the process for the configured number of commits.

## Project Structure

```text
goGreen/
├── index.js           # Main application
├── data.json          # Timestamp storage
├── package.json       # Project configuration
├── package-lock.json  # Dependency lockfile
├── .gitignore         # Git ignore rules
├── LICENSE            # Project license
└── README.md          # Documentation
```

## Dependencies

| Package | Purpose |
| --- | --- |
| [jsonfile](https://www.npmjs.com/package/jsonfile) | Reading and writing JSON files |
| [moment](https://www.npmjs.com/package/moment) | Date and timestamp manipulation |
| [simple-git](https://www.npmjs.com/package/simple-git) | Programmatic Git operations |
| [random](https://www.npmjs.com/package/random) | Random number generation |

## Roadmap

- [ ] Interactive configuration menu
- [ ] Custom date ranges
- [ ] Configurable contribution density
- [ ] Contribution graph preview
- [ ] Custom patterns and pixel artwork
- [ ] Dry-run mode
- [ ] Local-only execution mode
- [ ] Progress indicators
- [ ] Improved error handling
- [ ] Configuration file support

## Contributing

Contributions, suggestions and bug reports are welcome.

Feel free to open an issue or submit a pull request if you have an idea for improving the project.

## Responsible Use

goGreen is intended for educational purposes, Git experimentation and contribution graph artwork. Synthetic commits should not be represented as genuine development activity.

## Credits

Originally inspired by [Akshay Saini](https://github.com/akshaymarch7) and [fenrir2608/goGreen](https://github.com/fenrir2608/goGreen).

## License

See the [LICENSE](LICENSE) file for details.

---

Maintained by [Dhritideep Pathak](https://github.com/itzdeep2).
