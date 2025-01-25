![2025-01-25_23 45 43](https://github.com/user-attachments/assets/875bb108-9de3-46a7-b520-fd200c4fbf50)

This documentation guides you on how to add [`Google Earth`](https://earth.google.com/web) Holograms in Minecraft using this mod.

You will need:
- This mod (version: `≥ 1.03.3`)
- A credit card
- A text editor (`Notepad++`, ...)

## Getting the API key

This section is the summary of the Google Map Tiles API documentation.

If you find this summary old or need more information, please visit [their page](https://developers.google.com/maps/documentation/tile/get-api-key).

1. Log in to the [`Google Cloud Console`](https://console.cloud.google.com/)
2. Navigate to the [`Map Tiles API`](https://console.cloud.google.com/marketplace/product/google/tile.googleapis.com) page and press `Enable`
3. Enter your billing account
   - You can skip this section if you already have one
   - If you don't load too many 3d models nor share your API key with anyone, it will cost you $0.02~0.03/day on average
   - Check your billing status on the [`Billing`](https://console.cloud.google.com/billing) page
4. On the [`Credentials`](https://console.cloud.google.com/project/_/google/maps-apis/credentials?utm_source=Docs_CreateAPIKey&utm_content=Docs_tile) page,
click `Create credentials` > `API key`
5. Copy the API key and hit `Close`. The key should be in the form of `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

## Adding it into Minecraft

1. Open `Minecraft Launcher`, and click the `Installations` tab
2. Select the installation profile that has the mod installed
3. Open the `.minecraft` folder by hovering over the profile and clicking the folder icon.
4. Navigate to `config` > `bteterrarenderer` > `maps` folder
   - You can create folders if necessary
5. Create a new `yml` file
   - Name it however you want, though I would suggest `google_earth_dont_share_this_with_anyone.yml`
   - The file extension should be `.yml`, not `.txt`. The mod will ignore non `.yml` files
6. Copy and paste the following text into the file.
```yml
categories:
   Global:
      google_earth:
        type: ogc3dtiles
        name: "Google Earth 3d"
        tile_url: https://tile.googleapis.com/v1/3dtiles/root.json?key=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
        max_thread: 64
        rotate_model_x: true
        geoid: egm96
```
7. Replace the `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` part with your API key
8. Save and close the file
9. Launch Minecraft. If you've been running it during this process, click the `Reload Maps` button in the UI

## Map settings

![image](https://github.com/user-attachments/assets/40e806fc-79eb-4545-a808-ff292bd0f458)

- **Render radius**: Minimum distance from the camera to tiles for rendering
- **LOD factor**: Level-of-Detail factor. Lower this to enhance performance, or higher this to see more details
- **Enable Texture**: Enables model textures. If disabled, models will turn white with shades applied
- **Render surroundings**: Whether to fully render the unnecessary tiles when building. You can turn this off for performance, or on to see more details.
- **Apply Y-axis distortion**: You can turn this on to prevent 3d models from looking "squished" in highly distorted areas (such as Nordic, East Asia, Western Australia, Argentina, etc.)

| BTE distortion map |
|-|
| ![image](https://github.com/user-attachments/assets/543c44ee-b813-483a-b078-172c8cf6a647) |