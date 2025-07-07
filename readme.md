# DWMC-BACKUP

! prototype, not ready for production use !

<em>Effortless backups, instant recovery.</em>

<!-- BADGES -->
<img src="https://img.shields.io/github/license/dontWatchMeCode/dwmc-backup?style=default&logo=opensourceinitiative&logoColor=white&color=0080ff" alt="license">
<img src="https://img.shields.io/github/last-commit/dontWatchMeCode/dwmc-backup?style=default&logo=git&logoColor=white&color=0080ff" alt="last-commit">
<img src="https://img.shields.io/github/languages/top/dontWatchMeCode/dwmc-backup?style=default&color=0080ff" alt="repo-top-language">

<!-- default option, no dependency badges. -->

<!-- default option, no dependency badges. -->

---

## Overview

`dwmc-backup` is a robust command-line utility designed for efficient incremental backups and restores, leveraging Deno and Docker for streamlined development and deployment.

**Why `dwmc-backup`?**

This project simplifies the backup and restore process, providing a reliable and efficient solution for managing data. The core features include:

- **💾 Incremental Backups:**  Saves storage space and time by only storing changes between backups.
- **⚙️ TOML Configuration:** Easily customize settings and manage configurations via a user-friendly TOML file.
- **🔎 fzf Integration:**  Quickly and intuitively select backup points using the powerful fzf fuzzy finder.
- **🐳 Dockerized Build:**  Ensures consistent builds across different development environments, leveraging Docker for dependency management and reproducibility.
- **🚀 Standalone Executable:**  Deploy and distribute easily without worrying about runtime dependencies.
- **🐞 Comprehensive Logging:**  Detailed logging facilitates debugging and troubleshooting.

### Project Index

<details open>
 <summary><b><code>DWMC-BACKUP/</code></b></summary>
 <!-- __root__ Submodule -->
 <details>
  <summary><b>__root__</b></summary>
  <blockquote>
   <div class='directory-path' style='padding: 8px 0; color: #666;'>
    <code><b>⦿ __root__</b></code>
   <table style='width: 100%; border-collapse: collapse;'>
   <thead>
    <tr style='background-color: #f8f9fa;'>
     <th style='width: 30%; text-align: left; padding: 8px;'>File Name</th>
     <th style='text-align: left; padding: 8px;'>Summary</th>
    </tr>
   </thead>
    <tr style='border-bottom: 1px solid #eee;'>
     <td style='padding: 8px;'><b><a href='https://github.com/dontWatchMeCode/dwmc-backup/blob/master/main.ts'>main.ts</a></b></td>
     <td style='padding: 8px;'>- Main.ts` implements a command-line utility for incremental backups and restores<br>- It configures itself using a TOML configuration file, verifies the existence of necessary external tools (pigz, tar, fzf), and performs either a backup or restore operation based on command-line arguments<br>- Backups are compressed and stored incrementally, while restores utilize fzf for user selection of a backup point<br>- Error handling and logging are included.</td>
    </tr>
    <tr style='border-bottom: 1px solid #eee;'>
     <td style='padding: 8px;'><b><a href='https://github.com/dontWatchMeCode/dwmc-backup/blob/master/deno.json'>deno.json</a></b></td>
     <td style='padding: 8px;'>- Deno.json<code> configures build and run tasks for the </code>dwmc-backup<code> project<br>- It defines a compilation task creating a standalone executable (</code>dwmc-backup.bin<code>) from </code>main.ts<code> and a run task executing </code>main.ts` directly<br>- Import mapping for the standard assertion library is also specified, ensuring consistent dependency management across the project<br>- The configuration streamlines the development workflow.</td>
    </tr>
   </table>
  </blockquote>
 </details>
 <!-- scripts Submodule -->
 <details>
  <summary><b>scripts</b></summary>
  <blockquote>
   <div class='directory-path' style='padding: 8px 0; color: #666;'>
    <code><b>⦿ scripts</b></code>
   <table style='width: 100%; border-collapse: collapse;'>
   <thead>
    <tr style='background-color: #f8f9fa;'>
     <th style='width: 30%; text-align: left; padding: 8px;'>File Name</th>
     <th style='text-align: left; padding: 8px;'>Summary</th>
    </tr>
   </thead>
    <tr style='border-bottom: 1px solid #eee;'>
     <td style='padding: 8px;'><b><a href='https://github.com/dontWatchMeCode/dwmc-backup/blob/master/scripts/docker-deno.sh'>docker-deno.sh</a></b></td>
     <td style='padding: 8px;'>- The script provides a Dockerized environment for executing Deno tasks<br>- It mounts the project directory, sets environment variables, and runs the Deno runtime with specified user permissions<br>- This allows developers to consistently execute Deno commands within a container, leveraging the benefits of Docker for dependency management and reproducibility across different systems<br>- The script integrates seamlessly into the projects build process.</td>
    </tr>
   </table>
  </blockquote>
 </details>
</details>

## License

Dwmc-backup is protected under the [LICENSE](https://choosealicense.com/licenses/mit) License. For more details, refer to the [LICENSE](https://choosealicense.com/licenses/) file.
