# Map Making Guide for Looperlands
(Basic Setup)

## Pre-requisites
- Local Development Environment Setup
- Install “Tiled” map editor from [here](https://thorbjorn.itch.io/tiled).

## Initial Setup in VS Code
1. Ensure your `looperlands` folder is set up in the left-hand explorer tab in VS Code.
2. Download the `starter.tmx` template map file from "here". Rename it to `yourmapname.tmx`.
   - **Important:** We will refer to this as `starter.tmx`, but ensure to use your map name in all occurrences of “starter” throughout this guide.

## Preparing the Map
1. Expand the `/tools/maps` folder and drag and drop the `starter.tmx` file into it.
2. Add your `mobset_starter.png` to the same folder.
   - If you don’t have a `mobset` yet, copy `mobset_main.png`, rename it to `mobset_starter.png`, and add it to the folder.

## Setting Up Tilesets
1. Copy `tilesheet_starter.png` to the directory `client/img/x/`.
   - **Important:** Add 3 scales of your tilesheet (100%, 200%, 300%) in their respective folders.

## Editing Map in Tiled
1. Right-click any file in the `tools/maps/` folder and select “Reveal in File Explorer”.
2. Double-click on `starter.tmx` to open it with Tiled.
3. In Tiled, an empty map appears with a panel showing your Tileset (mobset, tilesheet, and custom properties).
4. Change the file path for both the mobset and the tilesheet.
   - Select the respective tab and click the edit tileset button.
   - In the edit tileset page, go to “Tileset->Tileset Properties”.
   - Update paths to your map’s `.png` files (e.g., `tilesheet_starter.png`). Save changes.

<img width="718" alt="guide1" src="https://github.com/looperlands/looperlands/assets/149661778/7808a133-5eab-4f6d-9676-386f28803308">

## Adding Tiles and Checkpoints
1. Create a new tile layer and add basic tiles for testing.
   - Ensure tiles are added to the correct layer.
2. Add a new checkpoint as your spawn point.
   - Select the checkpoint object layer in the layers window.
   - Use the “Insert Rectangle” icon or `R` shortcut to place a rectangle on your map.
   - Use the “Select Object” button or `S` shortcut to adjust the spawn point size.
   - In the properties window, fill in the “Name” & “Class” fields. Set Class to “start” and choose a name. Save your map.

<img width="809" alt="guide2" src="https://github.com/looperlands/looperlands/assets/149661778/0717bffa-847e-4c29-9417-d8ebd7a7c6d6">

## Adding Map to config file
1. Add your map name to the list of maps in `server/config.js`.
   - Ensure to add a comma after the last map in the list before adding yours.

## Building and Testing Your Map
1. Make sure you are in the `/looperlands` folder in your terminal and have Docker running.
2. Run the command `./build_maps.sh starter.tmx`.
   - After completion, your map name should appear in the list of JSON files. If not, something went wrong.
3. To start the server and host your map locally, run:

LOOPWORMS_API_KEY=YOUR_API_KEY LOOPWORMS_LOOPERLANDS_BASE_URL=https://loopworms.io/DEV/LooperLands ./run-local.sh

- Your world should be listed as an active world “world_starter_created”. Keep this terminal open.
4. Open a new terminal with the + button to connect to the running server.
5. To connect to your world, run the following command:

LOOPWORMS_API_KEY= YOUR_API_KEY ./local-session.sh 0xC03abc123abc123abc123abc123abc123abc123abc 0xd326123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc1 starter 1 1000000

- This command includes your wallet address, the NFT ID you want to connect with, the name of your map, a '1' to load checkpoint 1, and the amount of XP you want to load in with respectively.

<img width="916" alt="guide3" src="https://github.com/looperlands/looperlands/assets/149661778/80926aec-becc-43cb-a38e-8d3f82ce0fde">