1. Copy main.tmx to your own .tmx. So for instance, mine would be hamster.tmx. Note that hamster is my **mapId**.
2. Copy tilesheet_main.png to tilesheet_mapId.png where mapId is your mapId. Tilesheets can be shared among tmx files. This enables maps with a common look and feel.
3. Copy mobset_main.png to tilesheet_mapId.png where mapId is your mapId.
4. Modify server/config.json to include your mapId.
5. Modify the .tmx file to include the reference to your mobset and tileset pngs.
6. Push a PR with your changes. 

Your .tmx and .pngs can be customized to what you need.
 