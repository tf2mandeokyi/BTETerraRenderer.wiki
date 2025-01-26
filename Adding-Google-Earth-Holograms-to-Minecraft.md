![2025-01-25_23 45 43](https://github.com/user-attachments/assets/875bb108-9de3-46a7-b520-fd200c4fbf50)

This guide will walk you through adding [`Google Earth`](https://earth.google.com/web) holograms into Minecraft using this mod.

You will need:
- **This Mod**: Version 1.03.3 or higher
- **Google Cloud Account**: Requires a credit card for billing
- **Text Editor**: Such as [`Notepad++`](https://notepad-plus-plus.org/) or any preferred editor

## Obtaining Your Google Maps API Key

Follow these steps to acquire an API key from Google Maps:

1. **Log In to Google Cloud Console**
   - Visit the [`Google Cloud Console`](https://console.cloud.google.com/) and sign in with your Google account.
2. **Enable the Map Tiles API**
   - Navigate to the [`Map Tiles API`](https://console.cloud.google.com/marketplace/product/google/tile.googleapis.com) page.
   - Click the `Enable` button to activate the API for your project.
3. **Set Up Billing**
   - If you haven't set up a billing account, you'll be prompted to enter your credit card details.
   - You can verify your billing status on the [`Billing`](https://console.cloud.google.com/billing) page.
4. **Create API Credentials**
   - Go to the [`Credentials`](https://console.cloud.google.com/project/_/google/maps-apis/credentials?utm_source=Docs_CreateAPIKey&utm_content=Docs_tile) page.
   - Click on `Create credentials` and select `API key`.
   - Copy the generated API. It should resemble `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
   - Click `Close` after copying the key.

- **Note:** Each map reload gives you 3 hours of session time. Try reloading if they don't appear.
- **Note:** Every time you hit the `Reload maps` button there will be a **0.006 USD** fee.
- **Note:** Google offers a free tier, but usage beyond the free limits will incur charges.
- **Note:** Keep your API key confidential to prevent unauthorized usage.

For a more detailed overview, please visit the [Google Maps Tile API documentation](https://developers.google.com/maps/documentation/tile/get-api-key).

## Adding it into Minecraft

1. **Open Minecraft Launcher**
   - Launch the `Minecraft Launcher` and navigate to the `Installations` tab.
2. **Select the Appropriate Profile**
   - Choose the installation profile where the mod is installed.
3. **Access the `.minecraft` Directory**
   - Hover over the selected profile and click the **folder icon** to open the `.minecraft` directory.
4. **Navigate to the Mod's Configuration Folder**
   - Go to `config` > `bteterrarenderer` > `maps`.
   - *Note:* Create these folders if they do not already exist.
5. **Create a New YAML Configuration File**
   - Inside the `maps` folder, create a new file with a `.yml` extension.
   - **Note:** Recommended file name is `google_earth.yml`.
   - **Note:** Ensure the extension is `.yml`, not `.txt` or `.yml.txt`.
6. **Edit the YAML File**
   - Open the newly created `.yml` file in your text editor.
   - Paste the following content:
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
7. **Insert Your API Key**
   - Replace `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` with the API key you obtained earlier.
   - Ensure there are no extra spaces or characters in the key.
8. **Save and Close the File**
   - After inserting the API key, save the file and close the text editor.
9. **Launch Minecraft or Reload**
   - Start Minecraft. If Minecraft was already running during this setup, click the `Reload Maps` button within the mod's UI to apply the changes.

## Configuring Map settings

Customize how the holograms are rendered in your Minecraft world using the following settings:

![image](https://github.com/user-attachments/assets/40e806fc-79eb-4545-a808-ff292bd0f458)

- **Render radius**: Sets the minimum distance from the camera at which tiles begin rendering
- **LOD factor**: Determines the detail level of the rendered models. Lower values enhance performance; higher values provide more detail
- **Enable Texture**: Toggles the display of model textures. If disabled, models appear white with shading
- **Render surroundings**: Controls whether additional, potentially unnecessary tiles are rendered during building. Disable to improve performance or enable to view more details
- **Apply Y-axis distortion**: Prevents models from appearing "squished." This corrects the appearance of 3D models in areas with significant geographic distortion (e.g. Nordic regions, East Asia, Western Australia, Argentina)

| BTE distortion map |
|-|
| ![image](https://github.com/user-attachments/assets/543c44ee-b813-483a-b078-172c8cf6a647) |









