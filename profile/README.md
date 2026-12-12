# Lambdasz

Lambdasz builds the **Aerial Analytics Platform**: a desktop application that processes and analyses RGB aerial imagery from standard drones. It runs offline, keeps all data on the user's machine, and grows through plugins, so a new analysis never needs a change to the core app.

<p align="center">
  <img src="./assets/thumbnail.webp" alt="Aerial photograph of a park with the caption Every flight captures the ground" width="100%">
</p>

[![Aerial Analytics Platform](https://img.shields.io/badge/Aerial%20Analytics%20Platform-v1.0.0-8B0000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Tauri](https://img.shields.io/badge/Tauri-2-D2691E?style=for-the-badge&logo=tauri&logoColor=white)](https://v2.tauri.app/)
[![React](https://img.shields.io/badge/React-19-8B0000?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Rust](https://img.shields.io/badge/Rust-2021-D2691E?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![Plugins](https://img.shields.io/badge/Plugins-6-8B0000?style=for-the-badge&logo=codefactor&logoColor=white)](https://github.com/orgs/Lambdasz/repositories?q=Aerial-Plugin)
[![License](https://img.shields.io/badge/Platform%20MIT%20%C2%B7%20Plugins%20GPL--3.0-D2691E?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform/blob/main/LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [Lambdasz](#lambdasz)
  * [Table of Contents](#table-of-contents)
  * [The Platform](#the-platform)
  * [Plugins](#plugins)
  * [Screenshots](#screenshots)
  * [Repositories](#repositories)
  * [License](#license)
<!-- TOC -->
<!-- prettier-ignore-end -->

## The Platform

Import drone photos into projects and flight sessions, explore them on a map, draw an area of interest, run an analysis plugin on it, and read the results in a dashboard or an HTML report. No account, no server, no upload: the whole workflow stays on the desktop.

The platform has eleven modules: image and project management, the plugin system, the map explorer, plot analytics, temporal change, the dashboard and report, and five analysis plugins.

[**Open the platform repository →**](https://github.com/Lambdasz/Aerial-Analytics-Platform)

## Plugins

Every plugin is its own repository. Download the ZIP from the repository page, or clone it. Each plugin follows the same `plugin.yaml` contract, so the app can install it without a code change.

| Plugin | Module | What it does | Source |
| :----- | :----: | :----------- | :----- |
| RGB Vegetation Detection | 4 | ExG, ExR and VARI vegetation masks and coverage | [repo](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection) |
| Vegetation Coverage Analytics | 5 | Coverage percentage, zonation grid, plot comparison | [repo](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics) |
| Vegetation Condition Analysis | 6 | Vigour classes, yellowing and browning percentages | [repo](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis) |
| Tree Detection & Counting | 7 | Tree crowns, count and density with DeepForest | [repo](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection) |
| RGB Land-Cover Classification | 8 | Land-cover classes with DeepLabV3+ | [repo](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification) |
| Plugin Template | 2 | Starter template for a new plugin | [repo](https://github.com/Lambdasz/Aerial-Plugin-Template) |

## Screenshots

Screenshots use six photographs of Aukerman Park, Ohio, from the public OpenDroneMap [`odm_data_aukerman`](https://github.com/OpenDroneMap/odm_data_aukerman) dataset. Map data © OpenStreetMap contributors.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/projects-sessions.webp" alt="Flight sessions page with project summary tiles">
      <p><b>Projects and flight sessions</b> (Module 1). Import drone photos into a project and a session; metadata, GPS and blur scores are read on import.</p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/plugin-manager.webp" alt="Plugin Manager listing the installed analysis plugins">
      <p><b>Plugin Manager</b> (Module 2). Health-check, enable, configure and run the analysis plugins.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/map-explorer.webp" alt="Map Explorer with aerial imagery, layers and the AOI menu">
      <p><b>Map Explorer</b> (Module 3). Draw an area of interest and run any plugin on the photo or orthomosaic that covers it best.</p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/vegetation-condition.webp" alt="A photo with its condition-class map and yellowing and browning masks">
      <p><b>Vegetation condition</b> (Module 6). Vigour and stress classes, yellowing and browning, from RGB colour alone.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/tree-detection.webp" alt="Drone photo with a box drawn around each detected tree crown">
      <p><b>Tree detection and counting</b> (Module 7). DeepForest finds individual crowns and reports the count and density.</p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/dashboard.webp" alt="Dashboard with session statistics, plot comparison and charts">
      <p><b>Dashboard and report</b> (Module 11). Session statistics, plot comparison, exports and an HTML report.</p>
    </td>
  </tr>
</table>

## Repositories

| Repository | Kind | Description |
| :--------- | :--- | :---------- |
| [Aerial-Analytics-Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) | Application | Tauri 2 and React desktop app, Rust backend, SQLite |
| [Aerial-Plugin-RGB-Vegetation-Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection) | Plugin | Module 4: RGB vegetation detection |
| [Aerial-Plugin-Vegetation-Coverage-Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics) | Plugin | Module 5: vegetation coverage and zonation |
| [Aerial-Plugin-Vegetation-Condition-Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis) | Plugin | Module 6: vegetation condition |
| [Aerial-Plugin-Tree-Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection) | Plugin | Module 7: tree detection and counting |
| [Aerial-Plugin-RGB-Landcover-Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification) | Plugin | Module 8: RGB land-cover classification |
| [Aerial-Plugin-Template](https://github.com/Lambdasz/Aerial-Plugin-Template) | Plugin | Starter template for a new plugin |
| [Website](https://github.com/Lambdasz/Website) | Site | Official Lambdasz landing page |

Earlier module prototypes stay public for reference: [Module-5-Vegetation-Coverage-Analytics-Disco](https://github.com/Lambdasz/Module-5-Vegetation-Coverage-Analytics-Disco), [Module-6-Experiment](https://github.com/Lambdasz/Module-6-Experiment), [Module-7-Potencial-Men](https://github.com/Lambdasz/Module-7-Potencial-Men), [Module-8-Alpha-Omega](https://github.com/Lambdasz/Module-8-Alpha-Omega), [Module-10-Simple-Temporal-Change-Analysis](https://github.com/Lambdasz/Module-10-Simple-Temporal-Change-Analysis) and [Test_Dashboard_Aerial](https://github.com/Lambdasz/Test_Dashboard_Aerial).

## License

The platform is licensed under the MIT License. Each plugin is licensed under the GNU General Public License v3.0.

Copyright © 2026 Lambdaz.
