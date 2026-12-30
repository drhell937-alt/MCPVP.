# MCPVP — Minecraft 1.16.5 Fabric source

This is a starter source project, not a finished FastClient replacement.

## Included and implemented
- Client-side Fabric mod entrypoint
- Right Shift opens an MCPVP menu
- HUD overlay with live FPS, coordinates, facing direction, ping (when available), and Java heap usage
- Basic menu toggles for the HUD, FPS, coordinates, and direction
- Lightweight text-only rendering

## Not implemented yet
The larger requested list (CPS, keystrokes, armor, potion effects, target HUD, inventory preview, drag-and-drop editor, profiles, custom fonts, etc.) is not implemented in this starter. Those need additional event handling, GUI work, config serialization, and testing. No fake placeholders are included.

## Build
1. Install JDK 8 (or a compatible JDK supported by the chosen Gradle/Loom version).
2. Install Gradle, or add the Gradle wrapper from a compatible Fabric 1.16.5 template.
3. Open this folder in IntelliJ IDEA or run `gradle build`.
4. The output JAR should be in `build/libs/`.
5. Put the JAR in `.minecraft/mods` alongside Fabric Loader and Fabric API for 1.16.5.

## Notes
- The project uses Yarn 1.16.5+build.10 and Fabric API 0.42.0+1.16.
- Legacy Fabric/Loom toolchains can require dependency or Gradle-version adjustments.
- Test in a separate instance before using it in a main game profile.
