# WP Plugin React Boilerplate

A starter boilerplate for building WordPress plugins with a React frontend.

## Features

- Modern React setup (Vite/CRA)
- WordPress plugin structure
- Hot reloading for development
- Easy build and deployment scripts

## Getting Started

1. **Clone the repository:**
    ```bash
    git clone https://github.com/sabeehmurtaza9/wp-plugin-react-boilerplate.git
    cd wp-plugin-react-boilerplate
    ```

2. **Setup Plugin:**
    - Rename ```plugin-name``` folder according to your plugin name
    - Rename files containing ```plugin_name``` or ```plugin-name``` with your plugin name but preserve word casing in whole project.
    - change information of plugin in ```plugin-name.php```

3. **Install dependencies:**
    ```bash
    cd plugin-name/app
    npm install
    ```

4. **Start development server:**
    ```bash
    cd plugin-name/app
    npm start
    ```

5. **Build for production:**
    ```bash
    cd plugin-name/app
    npm run build:prod
    ```

6. **Copy plugin to your WordPress plugins directory.**

## Folder Structure

```
wp-plugin-react-boilerplate/
├── plugin-name/
│   ├── app/
│   │   ├── src/
│   │   │   └── ... (React app files)
│   │   ├── public/
│   │   ├── package.json
│   │   └── ... (other frontend files)
│   ├── build/
│   ├── plugin-name.php
│   └── ... (other PHP/WordPress files)
└── README.md
```

## License

MIT