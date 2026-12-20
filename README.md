# SB GAMES — AdSense-ready starter

## AdSense values inserted
- Publisher ID: `pub-1724025577957906`
- Ad slot: `5092169137`

## Important
This starter places one responsive AdSense display unit on the game-library page. It does **not** force an ad before every game launch. AdSense decides whether and which ad is served; a publisher cannot guarantee exactly one ad on every visit. Do not make clicking an ad a condition for playing or downloading.

Before ads can serve:
1. Add and verify your website in AdSense.
2. Complete Google's site review and comply with AdSense policies.
3. Upload `ads.txt` to the root of your website so it is available at `https://YOUR-DOMAIN/ads.txt`.
4. Confirm the ad unit ID belongs to the same AdSense account and is active.

## Add an HTML5 game
1. Upload the game folder to `games/my-game/`.
2. Open `index.html` and add an item to the `games` array:
   ```js
   {title:"My Game", category:"Action", version:"1.0",
    description:"Game description", play:"games/my-game/index.html"}
   ```
3. Publish the site.

## Notes
- This is a static starter. It has no secure admin upload dashboard or global play/download analytics.
- Keep private passwords and API tokens out of HTML/JavaScript.
- For large PC/Android/iOS games, add a proper payment and distribution backend later. iOS native apps normally distribute through the App Store or TestFlight; HTML5 games can run in Safari.
