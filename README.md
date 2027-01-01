<img width="1884" height="469" alt="image" src="https://github.com/user-attachments/assets/3dad092d-024e-4262-bdfb-8c1ab96efa1f" align="center"/>

# Infinite Crafter - A console app that solves Infinite Craft
Infinite Crafter is a console-based JavaScript app that can be used to craft almost any item in [Infinite Craft](https://neal.fun/infinite-craft) by [neal.fun](https://neal.fun).

### How to use it?
The code needs to be run in browser's console. Go to the [Infinite Craft](https://neal.fun/infinite-craft) page, and open Dev Tools (usually F12) and paste the [`crafter.min.js`](https://github.com/Wildmonk/Infinite-Crafter/blob/main/crafter.min.js) and then paste enter. If any console warning shows, follow their instruction and let the code to be run.
Or better alternative is to open Dev Tools -> Applications -> Local Storage: Create a new variable name "infinite_crafter" and set its value to the code. Afterwards create a bookmarklet in your browser name "Infinite Crafter", and set its URL to:

```js
    javascript:(()=>{const code=localStorage.getItem("infinite_crafter");if(!code){alert("No code found under infinite_crafter");return;}try{(0,eval)(code)}catch(e){alert("Execution error: "+e.message)}})();
```
And save the bookmarklet. Then open the Infinite Craft page and open your Bookmark bar, and execute Infinite Crafter.

### Terminal
- `load <menu>`: Loads a menu (Save 1, Save 2, Save 3).
- `save <menu>`: Save a menu (Save 1, Save 2, Save 3). However, the game automatically saves the menu.
- `rename <old> <new>`: Rename the menu (i.e. `rename "Save 1" "My game"`).
- `reset <menu>`: Resets the menu and clears all the items crafted in it.
- `download <menu>`: Downloads the menu.
- `upload <menu>`: Upload .ic files in the menu.
- `craft <item>`: Craft an item.
  * `craft <item> -c`: Craft an item (case sensitive).
  * `craft <item1>, <item2>... -ca`: Craft multiple items (case sensitive).
  * `craft --upload`: Upload a txt/csv file where each line is treated as an item that will be crafted.
  * `craft --categories <categoryName>`: Crafts all items in game's particular category. Requires the category menu to be opened in game.
  * `craft --categories <categoryName> -ca`: Case sensitive.
- `recipes <item>`: Shows recipe of the given item.
  * `recipes <item> -f`: Shows full walkthrough of crafting the item.
  * `recipes list`: Lists recipes of all items crafted.
  * `recipes list -f`: Shows walkthrough crafting of all items crafted.
- `discoveries list`: Lists the discoveries.
- `hide <item>`: Hide/Unhide(s) an item.
  * `hide list`: Lists all hidden items.
- `theme 0/1`: Switch theme of the game (0: dark, 1: light).
  * `theme 0/1 -t`: Switch theme of terminal (0: dark, 1:light).
- `status`: Shows the game status
- `about`: Shows about panel
- `clear/cls`: Clears the terminal
- `quit/exit`: Exit the terminal

### Minor errors
Some errors might occur, mostly because of too many requests sent to the API that fetches crafting recipes. In that case, retry the command.
