# App icon

- `AppIcon.icns`: the icon in the light look (every macOS; `CFBundleIconFile`).
- `AppIcon.icon`: Icon Composer file, light and dark look (one full-bleed picture per look on the app colour).
- `Assets.car`: `AppIcon.icon` compiled for the app bundle (`CFBundleIconName`); macOS 26 shows the dark
  look in dark mode, older macOS uses the flat pictures inside.

The pictures come from the uyarid.com characters (Design-Lead's app-icon set, 2026-12-12). After changing
`AppIcon.icon`, recompile with Xcode installed:

```sh
xcrun actool Resources/AppIcon/AppIcon.icon --compile /tmp/appicon --platform macosx \
  --minimum-deployment-target 11.0 --app-icon AppIcon --output-partial-info-plist /tmp/appicon/p.plist
cp /tmp/appicon/Assets.car Resources/AppIcon/
```
