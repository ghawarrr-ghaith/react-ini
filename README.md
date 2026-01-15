# React Ini - Automated React Project Setup

A comprehensive Bash script that automates the complete setup of a modern React development environment with Vite, TypeScript, Tailwind CSS v4, and shadcn/ui components including a pre-built dashboard template.

## What It Does

This script (`react-ini.sh`) creates a production-ready React application with:

- ⚡ **Vite** - Lightning-fast build tool
- ⚛️ **React 18** - Latest React with SWC for fast refresh
- 🔷 **TypeScript** - Type-safe development
- 🎨 **Tailwind CSS v4** - Modern utility-first CSS with new features
- 🧩 **shadcn/ui** - Beautiful, accessible component library
- 📊 **Dashboard Template** - Pre-configured dashboard-01 component
- 🎭 **Dark Mode** - Built-in light/dark theme support
- 🔧 **Path Aliases** - Configured `@/`, `@components/`, `@lib/`, `@hooks/`

## Prerequisites

- **Node.js** 18 or higher
- **npm** (comes with Node.js)
- **Git Bash** (Windows) or **WSL** (Windows Subsystem for Linux) or any Bash shell (macOS/Linux)

## Installation

1. **Download the script**:
   ```bash
   curl -O https://raw.githubusercontent.com/YOUR_USERNAME/react-ini/main/react-ini.sh
   ```

   Or clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/react-ini.git
   cd react-ini
   ```

2. **Make it executable**:
   ```bash
   chmod +x react-ini.sh
   ```

## Usage

Run the script and follow the prompt:

```bash
./react-ini.sh
```

When prompted, enter your desired project name (or press Enter for default `my-app`):

```
Project name (default: my-app): my-awesome-app
```

The script will automatically:

1. Create a new Vite project with React + TypeScript
2. Install all dependencies
3. Remove default CSS files
4. Set up Tailwind CSS v4 with custom theme
5. Configure TypeScript with path aliases
6. Initialize shadcn/ui
7. Install ALL shadcn/ui components
8. Add the dashboard-01 template
9. Create a custom global styles file with light/dark theme support

## What Gets Installed

### Core Stack

- **vite** - Build tool
- **react** & **react-dom** - UI library
- **typescript** - Type checking
- **@vitejs/plugin-react** - Vite React plugin

### Styling

- **tailwindcss** - Utility CSS framework
- **@tailwindcss/vite** - Tailwind Vite plugin
- **tw-animate-css** - Animation utilities

### UI Components

- **shadcn/ui** - All components including:
  - Accordion, Alert, Avatar, Badge, Button
  - Card, Checkbox, Dialog, Dropdown, Form
  - Input, Label, Select, Table, Tabs
  - Toast, Tooltip, and many more...
- **lucide-react** - Icon library
- **class-variance-authority** - Component variants
- **clsx** - Conditional classnames
- **tailwind-merge** - Tailwind class merging

### Templates

- **dashboard-01** - Pre-built dashboard component with sidebar, navigation, and data visualization

## Project Structure

After running the script, your project will have:

```
my-app/
├── src/
│   ├── components/     # shadcn/ui components
│   │   └── ui/
│   ├── lib/           # Utilities (cn, etc.)
│   ├── hooks/         # Custom React hooks
│   ├── styles/
│   │   └── globals.css # Global styles with theme
│   ├── data.json      # Sample data for dashboard
│   ├── App.tsx
│   └── main.tsx
├── vite.config.ts     # Vite configuration with aliases
├── tsconfig.json      # TypeScript configuration
├── package.json
└── .gitattributes
```

## Customization

### Change Default Project Name

Modify line 6 in the script:

```bash
PROJECT_NAME=${PROJECT_NAME:-my-app}  # Change 'my-app' to your default
```

### Modify Theme Colors

Edit the `globals.css` file that gets created in `src/styles/globals.css`. The theme uses CSS variables with OKLCH color space:

```css
:root {
  --background: oklch(1 0 0);
  --primary: oklch(0.205 0 0);
  /* ... more theme variables */
}
```

### Skip Certain Components

If you don't want ALL shadcn components, modify line 184:

```bash
# Remove --all flag to install components individually
npx shadcn@latest add button card input -y
```

## Running Your Project

After the script completes:

```bash
cd my-awesome-app
npm run dev
```

Your app will be available at `http://localhost:5173`

## Building for Production

```bash
npm run build
```

## Features

✅ **Zero Configuration** - Everything is set up automatically  
✅ **Modern Stack** - Latest versions of all tools  
✅ **Type Safe** - Full TypeScript support  
✅ **Path Aliases** - Clean imports with `@/` prefix  
✅ **Dark Mode** - Built-in theme switching  
✅ **Component Library** - 40+ pre-built components  
✅ **Dashboard Ready** - Start with a working dashboard  
✅ **Fast Refresh** - Instant HMR with Vite

## Troubleshooting

### Script Fails on Windows

- Make sure you're using **Git Bash** or **WSL**, not Command Prompt or PowerShell
- Verify Node.js and npm are installed: `node --version && npm --version`

### Permission Denied

Make the script executable:

```bash
chmod +x react-ini.sh
```

### shadcn Prompts Not Auto-Skipping

The script uses `-y` flags to auto-accept prompts. If you still see prompts, update to the latest shadcn CLI:

```bash
npm install -g shadcn@latest
```

## Use Cases

Perfect for:

- 🚀 Rapid prototyping
- 📱 Building admin dashboards
- 💼 Starting new client projects
- 🎓 Learning modern React development
- 🧪 Creating PoC applications

## Requirements File

Not applicable - this is a Bash script, not a package. Dependencies are managed by npm within created projects.

## License

This script is open source and available for free use.

## Contributing

Contributions welcome! Feel free to:

- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## Notes

- The script creates a `.gitattributes` file for consistent line endings
- Sample data (`data.json`) is included for the dashboard template
- All shadcn components are accessible via `@components/ui/`
- The global CSS includes both light and dark theme definitions

---

**Happy coding! 🎉**
