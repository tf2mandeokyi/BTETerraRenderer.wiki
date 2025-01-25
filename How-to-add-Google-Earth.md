This documentation guides you how to add [`Google Earth`](https://earth.google.com/web) Holograms in Minecraft using this mod.

You will need:
- A credit card
- A text editor (Notepad++, ...)

## Getting the API key

This section is the summary of the [Google Map Tiles API documentation](https://developers.google.com/maps/documentation/tile/3d-tiles).

If you find this out-of-date or need more information, please visit their page.

1. Log in to the [`Google Cloud Console`](https://console.cloud.google.com/)
2. Navigate to the [`Map Tiles API`](https://console.cloud.google.com/marketplace/product/google/tile.googleapis.com) page and press `Enable`
3. Enter your billing account
   - You can skip this section if you already have your billing account
   - If you neither wander around too much in Minecraft or share your API key to anyone, it will cost you $0.02~0.03/day on average
   - Check your billing status on the [`Billing`](https://console.cloud.google.com/billing) page
4. On the [`Credentials`](https://console.cloud.google.com/project/_/google/maps-apis/credentials?utm_source=Docs_CreateAPIKey&utm_content=Docs_tile) page,
click `Create credentials` > `API key`
5. Copy the API key and hit `Close`. The key should be in the form of `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

## Adding it into Minecraft

This section will assume that you already installed this mod.

1. Open `Minecraft Launcher`, and click `Installations` tab
2. Select the mod-installed installation profile
3. Open the profile folder by hovering the profile and clicking the folder icon.
4. Navigate to `config` > `bteterrarenderer` > `maps` folder
5. Create a new `yml` file
   - Name it however you want, though I would suggest `google_earth_dont_share_this_with_anyone.yml`
   - Make sure the file is in the `.yml` format, not `.txt`. The mod will ignore non `.yml` files
6. Copy and paste the following text in the file.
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
8. Save and close the file.