> [!IMPORTANT]
> **We are no longer accepting issues nor providing support for any of the old Qt-based releases of Jellyfin Desktop or Jellyfin Media Player.**
>
> The app is undergoing a complete rewrite due to an unfixable upstream bug in the Qt-based codebase (see [jellyfin-desktop-qt#1091](https://github.com/jellyfin-archive/jellyfin-desktop-qt/issues/1091)).
>
> | Version                                       | Supported              |
> |-----------------------------------------------|------------------------|
> | Jellyfin Media Player `1.12.1` or older       | :no_entry_sign: No     |
> | Jellyfin Desktop `2.0.0` or older             | :no_entry_sign: No     |
> | Jellyfin Desktop `3.0.0-dev+050f640` or newer | :white_check_mark: Yes |
>
> The latest `3.0.0-dev` builds can be found in our [project's README](https://github.com/jellyfin/jellyfin-desktop#downloads).

## Determining Your Version
Try the **Universal** method first. If it doesn't work, use the platform-specific method for your OS. If none of those work, you're not running a version we currently support.

- [Universal](#universal)
- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)

---

### Universal
The version can be checked within the app by:
1. right-clicking on empty space to open the browser context menu
2. selecting the `About` option

This will open a floating overlay which will show the app version.

| | |
|---|---|
| <img width="200" alt="any_1" src="https://github.com/user-attachments/assets/ff54729c-0ae9-4caa-aece-e84f711d28ce" /> | <img width="400" alt="any_2" src="https://github.com/user-attachments/assets/dea3eb1c-9629-40bf-aa1f-9cd244a6dcc1" /> |

---

### Linux
Run `jellyfin-desktop --version` in a terminal. For Flatpak installs, run `flatpak info org.jellyfin.JellyfinDesktop` instead.

| Native | Flatpak |
|---|---|
| <img width="400" alt="linux_1" src="https://github.com/user-attachments/assets/b8cfd71e-7105-4257-8257-e03be8c4001e" /> | <img width="400" alt="flatpak" src="https://github.com/user-attachments/assets/dce239fd-3f00-4c49-8add-f6bd8094b695" /> |

---

### macOS
Open Finder and right-click the `Jellyfin Desktop.app` application. Select **Get Info** and you will see the `Version` info.

| | |
|---|---|
| <img width="400" alt="macos_1" src="https://github.com/user-attachments/assets/b347616c-6dea-4eec-bd8a-b55de080495c" /> | <img width="400" alt="macos_2" src="https://github.com/user-attachments/assets/4cc38b7d-93fc-4025-8e06-01e50b8eed1a" /> |

---

### Windows
Right-click on the `jellyfin-desktop.exe` and select **Properties**. Navigate to the **Details** tab and you'll find the version under the `Product version` field.

| | |
|---|---|
| <img width="400" alt="windows_1" src="https://github.com/user-attachments/assets/42e63999-0c80-401b-855f-f405775190ce" /> | <img width="400" alt="windows_2" src="https://github.com/user-attachments/assets/614737bc-6807-4d86-9f0f-0acddee147f0" /> |
