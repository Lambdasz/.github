# Lambdasz

Lambdasz builds the **Aerial Analytics Platform**: a desktop application that processes and analyses RGB aerial imagery from standard drones. It runs offline, keeps all data on the user's machine, and grows through plugins, so a new analysis never needs a change to the core app.

<p align="center">
  <img src="./assets/thumbnail.webp" alt="Aerial photograph of a park with the caption Every flight captures the ground" width="100%">
</p>

[![Aerial Analytics Platform](https://img.shields.io/badge/Aerial%20Analytics%20Platform-v2.12.11-8B0000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Tauri](https://img.shields.io/badge/Tauri-2-D2691E?style=for-the-badge&logo=tauri&logoColor=white)](https://v2.tauri.app/)
[![React](https://img.shields.io/badge/React-19-8B0000?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Rust](https://img.shields.io/badge/Rust-2021-D2691E?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![Plugins](https://img.shields.io/badge/Plugins-6-8B0000?style=for-the-badge&logo=codefactor&logoColor=white)](https://github.com/orgs/Lambdasz/repositories?q=Aerial-Plugin)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-D2691E?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform/blob/main/LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [Lambdasz](#lambdasz)
  * [Table of Contents](#table-of-contents)
  * [The Platform](#the-platform)
  * [Plugins](#plugins)
  * [Screenshots](#screenshots)
  * [Repositories](#repositories)
  * [Contributors](#contributors)
  * [Socials](#socials)
  * [License](#license)
<!-- TOC -->
<!-- prettier-ignore-end -->

## The Platform

Import drone photos into projects and flight sessions, explore them on a map, draw an area of interest, run an analysis plugin on it, and read the results in a dashboard or an HTML report. No account, no server, no upload: the whole workflow stays on the desktop.

The platform has eleven modules: image and project management, the plugin system, the map explorer, plot analytics, temporal change, the dashboard and report, and five analysis plugins.

[**Open the platform repository →**](https://github.com/Lambdasz/Aerial-Analytics-Platform)

## Plugins

Every plugin is its own repository and publishes an installable ZIP in its GitHub releases. In the app, open the **Plugin Manager**, choose **Install plugin**, and pick the ZIP for your system; the app can then enable, configure and run it without a code change. Model weights are downloaded separately, after you confirm the download.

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

Earlier module prototypes stay public for reference: [Module-5-Vegetation-Coverage-Analytics-Disco](https://github.com/Lambdasz/Module-5-Vegetation-Coverage-Analytics-Disco), [Module-6-Experiment](https://github.com/Lambdasz/Module-6-Experiment), [Module-7-Potencial-Men](https://github.com/Lambdasz/Module-7-Potencial-Men), [Module-8-Alpha-Omega](https://github.com/Lambdasz/Module-8-Alpha-Omega), [Module-10-Simple-Temporal-Change-Analysis](https://github.com/Lambdasz/Module-10-Simple-Temporal-Change-Analysis) and [Test_Dashboard_Aerial](https://github.com/Lambdasz/Test_Dashboard_Aerial).

## Contributors

Thanks to the 31 people who built the platform, its plugins and the prototypes before them, across every Lambdasz repository. Avatars are ordered by commits and link to each profile.

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
  <a href="https://github.com/ZAZW27" title="ZAZW27"><img src="https://avatars.githubusercontent.com/u/83214694?s=64&v=4" width="48" height="48" alt="ZAZW27"></a>
  <a href="https://github.com/perhanjay" title="perhanjay"><img src="https://avatars.githubusercontent.com/u/190119618?s=64&v=4" width="48" height="48" alt="perhanjay"></a>
  <a href="https://github.com/uprcs-voyager" title="uprcs-voyager"><img src="https://avatars.githubusercontent.com/u/175426224?s=64&v=4" width="48" height="48" alt="uprcs-voyager"></a>
  <a href="https://github.com/nplrahman922" title="nplrahman922"><img src="https://avatars.githubusercontent.com/u/71004159?s=64&v=4" width="48" height="48" alt="nplrahman922"></a>
  <a href="https://github.com/andinaufal120" title="andinaufal120"><img src="https://avatars.githubusercontent.com/u/111062395?s=64&v=4" width="48" height="48" alt="andinaufal120"></a>
  <a href="https://github.com/N1Coder" title="N1Coder"><img src="https://avatars.githubusercontent.com/u/91111055?s=64&v=4" width="48" height="48" alt="N1Coder"></a>
  <a href="https://github.com/Leaqmin-raptorgate" title="Leaqmin-raptorgate"><img src="https://avatars.githubusercontent.com/u/203925807?s=64&v=4" width="48" height="48" alt="Leaqmin-raptorgate"></a>
  <a href="https://github.com/XTheGreat" title="XTheGreat"><img src="https://avatars.githubusercontent.com/u/243139175?s=64&v=4" width="48" height="48" alt="XTheGreat"></a>
  <a href="https://github.com/Sulthan-eng" title="Sulthan-eng"><img src="https://avatars.githubusercontent.com/u/197575485?s=64&v=4" width="48" height="48" alt="Sulthan-eng"></a>
  <a href="https://github.com/Yoga141" title="Yoga141"><img src="https://avatars.githubusercontent.com/u/145885631?s=64&v=4" width="48" height="48" alt="Yoga141"></a>
  <a href="https://github.com/Daburbf" title="Daburbf"><img src="https://avatars.githubusercontent.com/u/210204036?s=64&v=4" width="48" height="48" alt="Daburbf"></a>
  <a href="https://github.com/ymnaaz" title="ymnaaz"><img src="https://avatars.githubusercontent.com/u/189946307?s=64&v=4" width="48" height="48" alt="ymnaaz"></a>
  <a href="https://github.com/Drawing-pen" title="Drawing-pen"><img src="https://avatars.githubusercontent.com/u/194772539?s=64&v=4" width="48" height="48" alt="Drawing-pen"></a>
  <a href="https://github.com/CrispySpinach" title="CrispySpinach"><img src="https://avatars.githubusercontent.com/u/138289355?s=64&v=4" width="48" height="48" alt="CrispySpinach"></a>
  <a href="https://github.com/jxmineee" title="jxmineee"><img src="https://avatars.githubusercontent.com/u/210214122?s=64&v=4" width="48" height="48" alt="jxmineee"></a>
  <a href="https://github.com/daedara007" title="daedara007"><img src="https://avatars.githubusercontent.com/u/187511153?s=64&v=4" width="48" height="48" alt="daedara007"></a>
  <a href="https://github.com/dvazaa" title="dvazaa"><img src="https://avatars.githubusercontent.com/u/325186719?s=64&v=4" width="48" height="48" alt="dvazaa"></a>
  <a href="https://github.com/Sansc0lD" title="Sansc0lD"><img src="https://avatars.githubusercontent.com/u/148742241?s=64&v=4" width="48" height="48" alt="Sansc0lD"></a>
  <a href="https://github.com/ferdiTRG" title="ferdiTRG"><img src="https://avatars.githubusercontent.com/u/210204190?s=64&v=4" width="48" height="48" alt="ferdiTRG"></a>
  <a href="https://github.com/fiturbra438-art" title="fiturbra438-art"><img src="https://avatars.githubusercontent.com/u/289725756?s=64&v=4" width="48" height="48" alt="fiturbra438-art"></a>
  <a href="https://github.com/NathanaelPrasetyo2006" title="NathanaelPrasetyo2006"><img src="https://avatars.githubusercontent.com/u/210200046?s=64&v=4" width="48" height="48" alt="NathanaelPrasetyo2006"></a>
  <a href="https://github.com/TerranoJF" title="TerranoJF"><img src="https://avatars.githubusercontent.com/u/114379240?s=64&v=4" width="48" height="48" alt="TerranoJF"></a>
  <a href="https://github.com/amalyeAa" title="amalyeAa"><img src="https://avatars.githubusercontent.com/u/210213954?s=64&v=4" width="48" height="48" alt="amalyeAa"></a>
  <a href="https://github.com/alishh97" title="alishh97"><img src="https://avatars.githubusercontent.com/u/209610739?s=64&v=4" width="48" height="48" alt="alishh97"></a>
  <a href="https://github.com/dvaanf" title="dvaanf"><img src="https://avatars.githubusercontent.com/u/210203682?s=64&v=4" width="48" height="48" alt="dvaanf"></a>
  <a href="https://github.com/V1ncensius" title="V1ncensius"><img src="https://avatars.githubusercontent.com/u/214342323?s=64&v=4" width="48" height="48" alt="V1ncensius"></a>
  <a href="https://github.com/Aldreno263" title="Aldreno263"><img src="https://avatars.githubusercontent.com/u/210209211?s=64&v=4" width="48" height="48" alt="Aldreno263"></a>
  <a href="https://github.com/HyWicakkkkk" title="HyWicakkkkk"><img src="https://avatars.githubusercontent.com/u/210204027?s=64&v=4" width="48" height="48" alt="HyWicakkkkk"></a>
  <a href="https://github.com/NabilArif1422" title="NabilArif1422"><img src="https://avatars.githubusercontent.com/u/210203869?s=64&v=4" width="48" height="48" alt="NabilArif1422"></a>
  <a href="https://github.com/Reiyya10" title="Reiyya10"><img src="https://avatars.githubusercontent.com/u/187687430?s=64&v=4" width="48" height="48" alt="Reiyya10"></a>
</p>

<details>
<summary><b>Who worked on which repository</b></summary>

| Repository | Part | Contributors |
| :--------- | :--- | :----------- |
| [Aerial-Analytics-Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) | Application | [muhammadzaini213](https://github.com/muhammadzaini213), [perhanjay](https://github.com/perhanjay), [andinaufal120](https://github.com/andinaufal120), [nplrahman922](https://github.com/nplrahman922), [ZAZW27](https://github.com/ZAZW27), [Leaqmin-raptorgate](https://github.com/Leaqmin-raptorgate), [XTheGreat](https://github.com/XTheGreat), [Sulthan-eng](https://github.com/Sulthan-eng), [Yoga141](https://github.com/Yoga141), [Drawing-pen](https://github.com/Drawing-pen), [daedara007](https://github.com/daedara007), [Daburbf](https://github.com/Daburbf), [dvazaa](https://github.com/dvazaa), [Sansc0lD](https://github.com/Sansc0lD), [ferdiTRG](https://github.com/ferdiTRG), [fiturbra438-art](https://github.com/fiturbra438-art), [N1Coder](https://github.com/N1Coder), [NathanaelPrasetyo2006](https://github.com/NathanaelPrasetyo2006), [TerranoJF](https://github.com/TerranoJF), [Aldreno263](https://github.com/Aldreno263), [alishh97](https://github.com/alishh97), [amalyeAa](https://github.com/amalyeAa), [CrispySpinach](https://github.com/CrispySpinach), [HyWicakkkkk](https://github.com/HyWicakkkkk), [NabilArif1422](https://github.com/NabilArif1422), [uprcs-voyager](https://github.com/uprcs-voyager), [ymnaaz](https://github.com/ymnaaz) |
| [Aerial-Plugin-RGB-Vegetation-Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection) | Plugin, Module 4 | [muhammadzaini213](https://github.com/muhammadzaini213), [alishh97](https://github.com/alishh97) |
| [Aerial-Plugin-Vegetation-Coverage-Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics) | Plugin, Module 5 | [muhammadzaini213](https://github.com/muhammadzaini213), [uprcs-voyager](https://github.com/uprcs-voyager) |
| [Aerial-Plugin-Vegetation-Condition-Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis) | Plugin, Module 6 | [muhammadzaini213](https://github.com/muhammadzaini213) |
| [Aerial-Plugin-Tree-Detection](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection) | Plugin, Module 7 | [muhammadzaini213](https://github.com/muhammadzaini213) |
| [Aerial-Plugin-RGB-Landcover-Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification) | Plugin, Module 8 | [muhammadzaini213](https://github.com/muhammadzaini213), [CrispySpinach](https://github.com/CrispySpinach), [ferdiTRG](https://github.com/ferdiTRG), [Reiyya10](https://github.com/Reiyya10) |
| [Aerial-Plugin-Template](https://github.com/Lambdasz/Aerial-Plugin-Template) | Plugin template | [muhammadzaini213](https://github.com/muhammadzaini213) |
| [homebrew-tap](https://github.com/Lambdasz/homebrew-tap) | Packaging | [muhammadzaini213](https://github.com/muhammadzaini213) |
| [Module-5-Vegetation-Coverage-Analytics-Disco](https://github.com/Lambdasz/Module-5-Vegetation-Coverage-Analytics-Disco) | Prototype, Module 5 | [uprcs-voyager](https://github.com/uprcs-voyager) |
| [Module-6-Experiment](https://github.com/Lambdasz/Module-6-Experiment) | Prototype, Module 6 | [N1Coder](https://github.com/N1Coder) |
| [Module-7-Potencial-Men](https://github.com/Lambdasz/Module-7-Potencial-Men) | Prototype, Module 7 | [Daburbf](https://github.com/Daburbf), [V1ncensius](https://github.com/V1ncensius) |
| [Module-8-Alpha-Omega](https://github.com/Lambdasz/Module-8-Alpha-Omega) | Prototype, Module 8 | [CrispySpinach](https://github.com/CrispySpinach), [muhammadzaini213](https://github.com/muhammadzaini213) |
| [Module-10-Simple-Temporal-Change-Analysis](https://github.com/Lambdasz/Module-10-Simple-Temporal-Change-Analysis) | Prototype, Module 10 | [ymnaaz](https://github.com/ymnaaz), [jxmineee](https://github.com/jxmineee), [dvaanf](https://github.com/dvaanf), [amalyeAa](https://github.com/amalyeAa) |
| [Test_Dashboard_Aerial](https://github.com/Lambdasz/Test_Dashboard_Aerial) | Prototype, Module 11 | [ZAZW27](https://github.com/ZAZW27) |

</details>

Counts come from each repository's [contributors graph](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors), which lists commits made with an email linked to a GitHub account; work merged under another name or done outside commits (reviews, testing, design, reports) does not show here.

## Socials

[![HuggingFace](https://img.shields.io/badge/HuggingFace-lambdaz-8B0000?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/lambdaz2404)

## License

The platform and every plugin are licensed under the GNU General Public License v3.0 or later.

Copyright © 2026 Lambdaz.
