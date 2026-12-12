# GD Discord Bridge (App Android + Discord Social SDK)

Esta app funciona en segundo plano como puente entre el **Mod de Geode** y el **Discord Social SDK oficial**.

## Antes de compilar en GitHub
1. Crea tu app en [Discord Developer Portal](https://discord.com/developers/applications) y nómbrala **Geometry Dash** (o el nombre que quieras que salga en Discord).
2. Ve a **Discord Social SDK** dentro de tu app y descarga el paquete para **Android**.
3. Extrae `discord_partner_sdk.aar` y súbelo dentro de la carpeta `app/libs/` en este repositorio de GitHub.
4. Ejecuta el workflow **Build Android Bridge APK** en la pestaña **Actions** de GitHub.
5. Descarga el artefacto `gd-discord-bridge-apk` e instala el `.apk` en tu celular.
