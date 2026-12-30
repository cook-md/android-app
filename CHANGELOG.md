# Changelog

What changed in each release of the app, newest first. Internal engineering
notes stay in the private repository; this file is generated from it.

## [0.22.0] - 2026-12-29

### Added

- Colours while you write: the recipe and meal plan editor shows ingredients,
  cookware, timers, amounts, sections and meals each in their own colour, so a
  missing bracket is easy to see.

  <img src="changelog/0.22.0/editor-colours.png" alt="A recipe in the editor with its ingredients, cookware and timers in colour" width="300">
- Suggestions while you write: type `@` or `#` in the editor and tap a name
  above the keyboard. Recipes offer the ingredients and cookware you already
  used and the products of your aisles; meal plans offer your recipes first, so
  nobody has to type where a recipe is. The new row also has undo, redo and the
  Cooklang symbols, which are hard to find on a phone's keyboard.

  <img src="changelog/0.22.0/editor-suggestions.png" alt="Two recipes suggested above the keyboard while writing a meal plan" width="300">
- Line numbers in the recipe and meal plan editor.
- Take a copy of all your recipes: Export all recipes, in Settings under Recipe
  Storage, puts them in one .zip with their photos, meal plans and folders. Save
  it to your phone or to Drive. It's there when your recipes are kept in the app
  itself.

  <img src="changelog/0.22.0/export-all-recipes.png" alt="Export all recipes in Settings, under the current folder" width="300">
- The Nutrition tab works out the nutrition of recipes that don't have it, from
  their ingredients. Comes with Cook Basic and Cook Pro.
- Recipes with nutrition values in their metadata show them in a Nutrition tab.
  Settings has a switch to hide it.
- Turn off what you don't use: Settings has a new Features card with a switch
  for the shopping list, meal plans and favourites. Turning a feature off hides
  it. Nothing is deleted: meal plans you already have stay among your recipes,
  and everything comes back when you turn the feature on again.

### Changed

- Accounts with free sync from before Cook Cloud's plans can now buy a plan
  for what theirs lacks. Their free sync and imports stay if they cancel.
- Short messages such as "Meal plan has been updated" and "Couldn't save the recipe" now all look
  the same. They no longer cover the buttons at the bottom of a recipe, a meal plan or cooking
  mode, and are no longer hidden behind the keyboard.
- Meal plans no longer have a scale button. A plan shows the portions written
  in it, and you can still scale each recipe on its own page. A plan you had
  scaled is back to its written portions.

### Fixed

- Tapping the back arrow in Settings twice in a row no longer leaves an empty
  screen.
- After you tap a timer's notification, the Recipe tab opens your recipes again.
  It used to stay on Kitchen.
- The first time you use the app, Back goes from any tab to My recipes. It used
  to walk through every tab you had visited.

## [0.21.0] - 2026-12-25

### Added

- Sort your shopping list into the aisles of your store with CookBot, which
  comes with Cook Pro. Look through its suggestion, move what belongs
  elsewhere, and accept. When it finds another name for something you have,
  such as spring onion and green onion, your list shows the two as one, unless
  you keep them separate.

  <img src="changelog/0.21.0/aisle-sort.png" alt="Suggested aisles, with the line Same as green onion under Spring onion" width="300">
- Put an item in an aisle yourself: hold it under "Other" on your shopping
  list and pick one. This needs no plan and no connection.
- When you have no aisles yet, the shopping list says how to write them down.
- Add your shopping list to Google Tasks from the share menu, so it's on your
  phone's Google Tasks widget. What's left to buy goes into a "Cook Shopping
  List" list in aisle order, with amounts as notes. Add it again after a
  change: new items take their place, and amounts are updated. Nothing you
  tick in Google Tasks comes back to Cook.

## [0.20.0] - 2026-12-23

### Added

- Cook now speaks Italian, Dutch and Swedish. The app follows your phone's
  language; on Android 13 and later you can also pick one just for Cook in
  Settings > App language. The sample recipes and the web pages the app opens
  stay in English.

### Changed

- The shopping list understands more of what you type. "Parsley 2 bunches",
  "2 cans chopped tomatoes" and "2 cucchiai di olio" are now read as a name and
  an amount, in English, German, French, Dutch, Spanish, Italian, Portuguese
  and Swedish. It still works offline.

### Fixed

- The Skip button in the first questions no longer breaks over two lines in
  German, or in other languages with larger text.

## [0.19.0] - 2026-12-18

### Added

- Choose the language Cook speaks, apart from your phone's: Settings has a new
  App language row that opens Android's language list for the app (English,
  Deutsch, Español, Français or Português) and shows the one in use. On
  Android 13 and later; the same choice is in your phone's Settings under
  Apps › Cook › Language.

  <img src="changelog/0.19.0/app-language.png" alt="Settings with the new Language section: App language, System default" width="300">
- Export a recipe from the menu on its page as a PDF to print or send, with
  its photos, or as text to paste into a message or a note. Both use the
  servings you picked.

  <img src="changelog/0.19.0/export-pdf-text-recipe.png" alt="The first page of a recipe exported as a PDF, with its photo, facts, ingredients and cookware" width="300">
- Share the shopping list as a PDF: the aisles in two columns, each item with
  a tick box, the ones you already have printed ticked.

  <img src="changelog/0.19.0/export-pdf-text-shopping-list.png" alt="A shopping list PDF with its aisles in two columns and three items ticked off" width="300">
- Export a meal plan as a PDF from the menu on its page, to print or send:
  every day with its meals, the recipes and their portions at the plan's
  scale, and its notes.

  <img src="changelog/0.19.0/export-pdf-text-meal-plan.png" alt="A week's meal plan exported as a PDF, each day with its meals and recipes" width="300">
- Write a meal plan in the app: tap + and choose New meal plan. It starts as a
  week from today with breakfast, lunch and dinner, ready for you to add your
  recipes, and is saved to your Plans folder.

  <img src="changelog/0.19.0/meal-plan-editor.png" alt="A new meal plan, starting as a week from today with its meals" width="300">
- Change a meal plan you already have: choose Edit meal plan from the ⋯ menu on
  its page, or Edit from its ⋮ menu in a folder.
- Notes in a recipe show their bold, italics and links. Write
  `> **Make ahead:** keeps *3 days*, see the [video](https://example.com)`,
  or link to another of your recipes with `[Spinach pie](<./Spinach pie.cook>)`
  and tap it to open that recipe, also while cooking. A web address in a note
  can now be tapped on the Steps tab too.

  <img src="changelog/0.19.0/note-formatting.png" alt="A flatbread recipe whose note has bold and italic words, a web link and a link to Spinach pie" width="300">
- See where a link in a recipe's note leads before you open it: press and
  hold the note to get its web and email links with their addresses.

  <img src="changelog/0.19.0/note-link-menu.png" alt="A flatbread recipe with a menu under its note, showing the addresses of the shaping guide and of Write to us" width="300">
- Add your own photos to a recipe. Choose Add photo in the recipe's ⋮ menu for
  its title photo, or in cooking mode's ⋮ menu for the step you are on. Take a
  photo or pick one from your gallery; you can replace or delete it later.

  <img src="changelog/0.19.0/recipe-photos.png" alt="The Add photo sheet over a recipe, with Take photo and Choose from gallery" width="300">

### Changed

- In the + menu on My recipes, a line now separates what you write yourself, a
  recipe or a meal plan, from the ways to import a recipe.
- Cook now needs Android 9 or later. On Android 8, the version you have keeps
  working, but there are no more updates.
- Search ignores accents: "crepes" finds "Crêpes", and the other way round.
- A recipe with no ingredients or no steps no longer shows an empty Ingredients
  or Steps tab, as cookware and details already did.

### Fixed

- Tags written as a list, one to a line, as **Create manually** writes them,
  now show on the recipe, on its row in My recipes and in Favourites by tag.
- A link to another recipe opens it however its file is spelled: a link to a
  meal plan, to a file ending in `.COOK`, through another folder, or to a name
  with an accent that was saved on an iPhone or iPad. The same goes for
  recipes in a meal plan and for `cook://my/` links.
- Tapping a link to a recipe that is not there says "Recipe unavailable"
  instead of opening an error page.
- Closing a menu or a sheet with a back swipe no longer sometimes closes the
  whole app.
- With TalkBack on, the bin at the top of the shopping list is now read out as
  "Clear shopping list" instead of as a button with no name.
- A recipe with many lines of details at the top, such as a full nutrition
  table, now shows its title, photo and tags in lists.
- A recipe with an accent in its name, such as "Crème brûlée", keeps its photos
  when the recipe and the photos came from different devices.
- The German, Spanish, French and Portuguese versions read as one app: each
  addresses you the same way on every screen, uses one word for each thing
  (signing in, importing a recipe, your plan), and matches the iPhone app's
  wording. Spanish is now Spain's throughout, and Portuguese is Brazil's.
- In Spanish, French and Portuguese, the Terms of Use and Privacy Policy
  links on the sign-up screen can be tapped again, and so can the "here"
  link on the About screen in German.
- The Scale sheet's button reads as an action in every language, durations
  are abbreviated the same way for one minute as for two, and a few wrong
  translations are fixed, such as Portuguese "dairy-free" saying
  "lactose-free".
- A note written as `> text` in a meal plan now shows as a note, without the
  `>` in front of it, as it does on iPhone.
- Meal plan days show their date as your plan writes it, year first (2026-12-07), on the
  screen and in the PDF, as on iPhone, so 7 December no longer reads as July 12.
- A recipe with a mistake in its text, such as a pan with no name, can be
  opened again. Its page says what is wrong and on which line, shows the text,
  and has a button to fix it; once you save the fix, the recipe is back. The
  editor's preview shows the mistakes while you write, and a recipe you import
  or are sent can be looked at and saved even if it has one.

  <img src="changelog/0.19.0/recipe-mistakes.png" alt="A tomato soup recipe that can't be shown, with the two lines to fix and an Edit recipe button" width="300">
- On a recipe's page you can swipe to the next tab from anywhere below a short
  list, not only on the list itself.
- A recipe you just saved and then renamed, moved or deleted in another app
  no longer stays in Cook as a second copy that can't be moved. It used to
  linger for up to ten minutes when your recipes are in a folder on the phone
  or in a cloud drive.

## [0.18.0] - 2026-12-13

### Added

- In a recipe with sections, tap the recipe's name at the top of cooking mode
  to jump to another section.

  <img src="changelog/0.18.0/cooking-mode-bar.png" alt="Cooking mode for a made-up lasagne recipe with the sections menu open under the recipe's name" width="300">
- All ingredients, in cooking mode's ⋮ menu, lists the recipe's ingredients
  as the recipe's page does: each ingredient once, its amounts from every
  section added up, at the size you are cooking.
- On the last step, Finish ends the recipe, as Finish cooking in the ⋮ menu
  does. You land on the recipe's page, where Recipe finished has Undo.
- Cooking more than one recipe? The pot button at the top lists them: tap one
  to go to its cooking mode, at the step you were on.
- With TalkBack, cooking mode's Back, Previous step, Next step and Timer
  buttons now say what they are.
- In cooking mode, a time in a step is a button: tap it to start its timer,
  and it counts down right there in the step. Tap again to pause or go on;
  touch and hold for +1 min and Stop. When the time is up it says so while its
  Time's up card shows.
- The timers button at the bottom shows the time left on your next timer for
  this recipe, and how many are going once there are three or more.
- The timers button opens all of this recipe's timers: start a quick or custom
  timer, see what is running and the recipe's other times, and touch and hold
  a timer to pause it, add a minute or stop it; a timer you added yourself can
  also be changed or deleted, with Undo.

  <img src="changelog/0.18.0/cooking-mode-timers.png" alt="A step of a made-up soup recipe with a running timer in its text and the timers button showing its time" width="300">
- The screen stays on while you cook: the sun at the top of Kitchen keeps
  it on while Cook is open, on any screen of the app. It is on unless you
  switch it off; tap the sun to let the screen turn off as usual, and tap it
  again to keep it on. Cook remembers your choice. Cooking mode keeps the
  screen on as it always has.

  <img src="changelog/0.18.0/keep-display-on.png" alt="Kitchen with the sun filled in and the message Screen stays on while you cook" width="300">
- Done with a recipe? Press and hold it in Kitchen and choose Finish recipe:
  it moves to Recents and its timers stop. Changed your mind? The Recipe
  finished message has Undo, and the recipe comes back, at the
  step you were on, with its running and paused timers. The same menu has
  Open step, and a recipe under Recents has Open recipe.

  <img src="changelog/0.18.0/kitchen-finish-from-kitchen.png" alt="A recipe's menu in Kitchen with Open step and Finish recipe" width="300">
- Finish all recipes, in Kitchen's ⋮ menu, asks first, then puts every
  recipe you are cooking away at once and stops their timers, with Undo.
  Timers you started in Kitchen itself are left as they are.
- If a recipe you are cooking was deleted, or renamed or moved outside the
  app, tapping it in Kitchen says it isn't here, and you can still finish it
  from its menu.
- A recipe you start cooking now waits for you in Kitchen, with the step you
  were on: tap it to go on where you were. When the dish is done, choose
  Finish cooking in cooking mode's ⋮ menu; finished recipes sit under Recents
  with how long you cooked. A recipe left for a day and a half is put away by
  itself, and its paused timers with it, while a recipe with a timer still
  running stays.

  <img src="changelog/0.18.0/kitchen-recipe-waits.png" alt="Kitchen with two recipes being cooked, each at its step with a progress bar, one with a paused timer, and two finished recipes under Recents" width="300">
- Don't want a recipe under Recents? Swipe it left and tap the red tile, or
  press and hold it and choose Remove from Recents. Removed from Recents has
  Undo. The recipe comes back to Recents the next time you cook it.
- Press and hold a timer in Kitchen for everything else you can do with it:
  pause or resume it, give it one more minute, open the recipe step it
  belongs to, or stop or delete it. Edit timer adds time to a timer you set
  yourself, or takes some off, while it keeps counting.

  <img src="changelog/0.18.0/kitchen-timer-actions.png" alt="A timer's menu in Kitchen with Pause, Edit timer, +1 min and Delete" width="300">
- Deleted a timer by mistake? The Timer deleted message has Undo, and the
  timer comes back with the time it would have had.
- Delete all timers, in Kitchen's ⋮ menu, clears every running and paused
  timer at once, with Undo.
- Type a timer's length instead of turning the wheel: the keyboard button
  next to Start switches between the two.
- When a timer runs out while you are using the app, a card comes up at the
  bottom of the screen with the timer’s name and its recipe: Stop, one more
  minute, or, for a timer with a range like 25–30 minutes, the rest of the
  range. The alarm keeps sounding while the card is on screen. Tap the card
  to go back to the step it belongs to. It stays with you as you move around
  the app, and with several timers up it says how many are waiting and shows
  the next one after each answer. While the card is showing, the timer’s
  notification no longer drops down over the screen. In Kitchen, the recipe
  whose timer is up is marked “Time’s up”, and comes to the top of the list.

  <img src="changelog/0.18.0/kitchen-times-up-card.png" alt="Cooking mode at a recipe step with a Time’s up card for a quick timer, with +1 min and Stop" width="300">

### Changed

- Cooking mode's top bar shows the recipe's name, and under it the section and
  step you are on, where it used to show only the page's title in capitals.
  The orange line under it now fills as you go through the whole recipe,
  instead of starting again in each section.
- In cooking mode, tapping a time in a step starts its timer straight away,
  where it used to open a sheet with a wheel to set it first. To time
  something else, start a custom timer from the timers button.
- Cooking mode's step text is larger and easier to read from a distance, and
  the buttons at the bottom are bigger to tap.
- With no recipes yet, My recipes now says to tap **+** to add your first
  recipe, or to start with the sample recipes. It used to say that recipes
  arrive by syncing from a computer.
- Finishing a recipe in cooking mode while one of its timers is running or
  paused now asks whether to stop its timers. **Stop timers** stops them, and
  Undo on "Recipe finished" brings back both the recipe and its timers.
  **Keep timers** leaves them running in Kitchen, each on a card of its own
  that names the recipe, and the finished recipe goes to Recents straight
  away. In Kitchen, a recipe now has a card only while you're cooking it.
- The Timer tab is now Kitchen: one place for everything that is counting
  down. Run as many timers as you need, start one with a tap (1, 5 or 10
  minutes) or set your own to the second and give it a name. Timers you
  started while cooking a recipe sit together under that recipe; tap it to go
  back to the step. The timer that rings first sits at the top, large, marked
  Next up. Kitchen puts things in that order when you come back to it, or when
  the timer on top is done; a timer you start joins at the bottom until then.
  Timers that have rung wait under Recents to be started again, and swiping a
  timer left removes it.

  <img src="changelog/0.18.0/kitchen-tab.png" alt="The Kitchen tab with a recipe's timer marked Next up, two more timers and one under Recents" width="300">
- A paused timer stays paused when you leave the recipe, close the app or
  restart the phone.
- A timer's notification says which timer it is (“Tea · 4 min”) and has a
  Stop button.
- Timers in cooking mode can be set to the second, and up to 23 hours.
- Tapping a timer’s notification opens the app and leaves the notification
  where it is, Stop button and all, instead of clearing it.
- Cooking mode's mise en place page is now a checklist: tap an ingredient as
  you set it out and it's ticked and crossed off. Each ingredient's prep note
  ("diced", "minced") shows under its name, and an ingredient used with
  different notes, like diced onion and onion rings, gets a row for each.
  Your ticks stay for as long as you're cooking the recipe, also when you
  switch to another recipe and back, or leave cooking mode and resume it.
  Cooking the recipe again starts the list afresh.

  <img src="changelog/0.18.0/mise-en-place-checklist.png" alt="Cooking mode's mise en place for a made-up onion relish, with the minced garlic and diced onion ticked and crossed off and the prep notes under the names" width="300">
- The offer at the end of onboarding now leads with the Cook Basic free trial
  instead of Cook Pro, and names the plan: "Try Cook Basic free for 7 days",
  with Basic's price after the trial. Cook Pro is still one tap away under
  "Explore plans".

### Fixed

- A timer's alarm now rings at your phone's alarm volume, like the clock
  app's alarms. It used to follow the media volume, so with media turned
  down or muted a timer could run out without a sound.
- A timer’s notification no longer pops up and sounds a second time when its
  alarm stops ringing.
- The screen no longer goes to sleep in cooking mode after you open a timer’s
  notification while cooking mode is already open, or go back from it.
- A timer’s alarm no longer goes quiet before the ring is over when your
  phone’s alarm sound is short: the sound plays again until the ring ends.

## [0.17.0] - 2026-12-03

### Added

- Your recipes show up in other apps. The app's own recipes folder appears as
  "Cook" in the system file picker and in file managers that list app folders.
  Open a recipe in a text editor, drop in a `.cook` file, rename or move things
  around: the app picks the change up, and so does sync. While you use a folder
  of your own, "Cook" holds a short README saying where your recipes are and
  how to switch back.
  

  <img src="changelog/0.17.0/815.png" alt="The system file picker listing the Cook folder with a Dinner folder and Pancakes.cook" width="300">
- Go back to the app's own folder from Settings. With a folder of your own
  selected, "Change" under Recipe Storage now offers "Internal app folder" as
  well as "Choose a folder…". Your folder and its recipes stay as they are.

### Changed

- A `.cook` or `.menu` file opened from another app, a mail attachment or
  Downloads is now shown as a preview only, with no Save button. To keep it,
  move the file into your recipes folder with a file manager. "Import a file"
  is gone from the + menu for the same reason. Recipes shared by link still
  have Save.
  
- The Cook Pro plan card describes the CookBot allowance as "about 28
  prompts a month" where it said "28 conversations".
  
- Tapping a recipe on a meal plan opens it at the amount the plan asks for:
  `@./Pancakes{4%servings}` opens at four servings, `@./Pancakes{2}` at twice
  the recipe. The plan's amount is not kept: opened from the recipe list, the
  recipe is at its own scale again.
- A meal plan shows each recipe by its name alone, without the folders it is
  in, and next to it the amount the plan asks for: "4 servings" for servings,
  "x2" for a number, and any other amount as written ("1 slice").
- What a meal plan says before its first day sits at the top on its own,
  instead of under a "Day 1" bar.
  

### Fixed

- Adding a recipe to the shopping list works when a recipe it links to has a
  mistake in it. Before, nothing was added. Now the recipe's own ingredients
  go on the list, with a note naming the linked recipe that couldn't be read.
  
- Adding photos to clip a recipe no longer closes the app on a phone with
  no app to pick photos with. It now says so, and how to turn the Files app
  back on.
  
- In cooking mode, a step with no ingredients starts on the left like every
  other step, instead of sitting in the middle of the screen.
  
- The mise en place page lists each ingredient once, with the amounts added
  up, as the recipe page does. Before, an ingredient mentioned in two steps
  was listed twice.
  
- In Report problem, the Enter key starts a new line in your message
  instead of sending the form, so you can write a message in paragraphs.
  Send it with the Done button.
  
- "Last synced … ago" in Settings keeps counting while you look at it,
  instead of staying at "0 secs ago" until something else changes.
  
- A recipe that links another one by servings, like a burrito with
  `@./Beans{4%servings}`, now adds the right amount of beans to the shopping
  list: four servings of a recipe that serves two is twice that recipe, not
  four times. This holds whether you add the whole burrito or only the beans.
  A link written with another unit, like `@./Salsa{1%jar}`, no longer
  multiplies the salsa.
  
- After you buy a plan, the paywall keeps showing that it's confirming your
  purchase instead of flicking back to the list of plans. If you picked the
  yearly plan and came back from Google Play without buying, yearly stays
  selected.
  
- Settings shows the name of the recipe folder you chose, like "Recipes",
  instead of a code like "/tree/primar...ts/Recipes".
  
- Step photos land on the same steps as in Cook Editor and CookCLI. A photo
  named `Recipe.Section.Step.jpg` shows on that step of that section; before,
  every section after the first repeated the first section's photos. Every
  section counts when numbering, an opening note or a section of notes only
  included. Photos numbered across the whole recipe (`Roast Chicken.3.jpg`)
  now continue into the later sections instead of starting over in each one.
  
- A recipe timer of 20 seconds, or any time with seconds that aren't a
  multiple of 15, opens with that time instead of 0:00, so it can be started
  from the recipe.
  
- Every timer alarm rings with sound. Before, when an alarm rang out without
  being dismissed, the next one only vibrated.
  
- Tapping pause just as a timer reaches zero no longer crashes the app when
  you then tap play. The timer rings as it should.
  

## [0.16.0] - 2026-11-30

### Added

- Add anything to the shopping list without a recipe. Tap + on the Shop list tab and type
  "Milk 2 l", "3 lemons" or just "Bread": the amount is picked out as you type and the item
  lands in its aisle, added to a row of the same name if there is one.

  <img src="changelog/0.16.0/851-add-ingredient.png" alt="Typing Milk 2 l into the shopping list, with the amount picked out beside the field and the sugar just added highlighted in its aisle" width="300">

- Paste a whole list into the same field to add it in one go. Each line becomes an item you can
  fix or remove before adding, and Undo takes them all back.
- Items you added by hand are listed under "Other" on the Recipe tab. Long-press one to edit or
  delete it, or swipe it left to delete; the group's menu deletes them all.
- Choose which optional ingredients to buy. A recipe can mark an ingredient or
  a linked recipe as optional (`@?chives{2}`, `@?./Sauces/Aioli{}`); Add to
  list on the recipe now asks which of them you want, next to the linked
  recipes, and leaves the rest off the list.

  <img src="changelog/0.16.0/856-optional-ingredients.png" alt="The Add to list sheet with chives, parmesan and aioli under “Optional”" width="300">
- An amount a recipe gives as a range, such as 2–3 cloves of garlic, now works like any other
  amount. Both ends follow when you scale the recipe, tapping the amount scales the recipe by
  its lower end, and it reads "2–3 cloves" everywhere.
- The shopping list adds ranges up. Two recipes that need 2–3 cloves of garlic and one that
  needs 1 make "garlic 5–7 cloves", and so does a clove you typed in yourself.
- A recipe that uses another recipe a range of times, such as 2–3 batches of sauce, adds the
  lower number to the shopping list, the same as the iPhone app.
- A timer for a range of time, such as 25–30 minutes, starts at 25 minutes. When it goes off
  you can add the 5 minutes that are left, or restart it.

### Changed

- The share button on the shopping list now opens a menu with two ways to send the list.
  "Export as text" sends what is still to buy as plain lines under each aisle name, leaving
  out what you have ticked off. "Export as Markdown" sends the whole list as a checklist: each
  aisle is a heading and each item a tick box (`- [ ] Milk, 2 l`), so it pastes into a notes
  app as a list you can tick off. In both, an item with no amount is just its name, without a
  stray comma after it.
- Optional ingredients are no longer bought unless you pick them. Until now an
  optional ingredient went on the shopping list like any other; now it is on
  the list only when you tick it while adding the recipe, as in CookCLI and
  the iOS app. Recipes already on your list stop counting their optional
  ingredients too.
- A dish a meal plan marks as optional (`@?./Desserts/Cake{}`) is no longer
  bought when you add the whole plan to the shopping list.

### Fixed

- Signing in to a large recipe library no longer ends in "Unexpected sync error" over an empty
  list. Recipes now appear as they download, and if the app is closed partway, the next sync
  picks up where it stopped.
- A shopping list that holds only items with no recipe, such as ones typed in on another
  device, no longer shows as empty.
- An amount another app or tool wrote on the shopping list as a fraction ("1/2 cup") now adds
  up with the same ingredient from your recipes, instead of showing beside it as text.
- An optional ingredient chosen in CookCLI is no longer counted twice on the
  shopping list.
- The shopping list no longer runs two ranges of one ingredient together as "2-32-3 cloves".
- A step timer for part of an hour, such as 1.5 hours, now runs for an hour and a half, not
  two hours.
- The timer sheet for a step timer with no name is titled "Timer", not "Timer - ".
- Tapping an amount written as a fraction, such as 1/2 tsp, to scale the recipe now works.
  Before, Save said the number was not valid and the plus and minus buttons did nothing.
- Setting up your first recipes on a slow connection no longer gives up after two
  minutes and hands you the sample recipes instead of the ones picked for you.
- A file in a Google Drive recipes folder that Drive cannot open as a plain file,
  such as a Google Doc named like a recipe, is now left out. Pulling to refresh
  My recipes showed an error every time while one was there.

## [0.15.0] - 2026-11-17

### Added

- Cook mode now shows a recipe's notes, on pages of their own in the place they have in the
  recipe. A web address in a note opens in the browser.
- A Browser tab on Clip Recipe: browse to a recipe, including on sites you are signed in to or
  that sit behind a paywall you subscribe to, and clip it from the page. Select part of the
  page first to clip only that. "Browse the web" in the + menu on My recipes opens the
  tab.

  <img src="changelog/0.15.0/847-browser-tab.png" alt="The Browser tab on Clip Recipe showing a recipe page for lemon garlic spaghetti, with the Clip Recipe button below it" width="300">

### Changed

- Cook mode no longer opens a section with an empty ingredients page when the section uses
  no ingredients.
- "Skip" on any of the questions after "Get started" now closes them and opens an empty recipe
  list, so you can start with only your own recipes. "Get sample recipes" there asks the
  questions again, and "Skip" brings you back to the list without adding anything.
- The free-trial card at the end of setup now says what the trial gives you: "Try all app
  features free for 7 days".
  
- "Start free trial" on that card now opens the Google Play purchase for the plan the card
  describes, in one tap. If you close the Play sheet you see all plans, as before. Once a plan
  is bought, setup ends and your recipes open.
- The free-trial card now spells out the terms ("No charge today, then … Auto-renews … until
  canceled"), links to the Terms of Use and Privacy Policy, and offers "Already have an
  account? Sign in" when you are signed out. If the account you sign in to already has a
  plan, the card goes away.
  
- The plans screen now says that sync covers your shopping list as well as your recipes.
  

### Fixed

- Stopping a paused timer no longer closes the app.
- A timer that finishes on a phone with no alarm sound set no longer closes the app; it
  vibrates and shows its notification.
- Tapping play on a timer whose time has gone back to zero no longer closes the app.
- On a phone without a system file picker, choosing a recipe folder or importing a file now
  shows a message instead of closing the app.
- A recipe whose title has a `:`, `?` or a similar character no longer shows up twice in a
  folder you chose yourself, and can be moved or renamed straight after it is saved.

## [0.14.0] - 2026-10-15

### Added

- Favourites: tap the heart on a recipe page, or use the ⋮ menu on a recipe row, and find
  your saved recipes in the new Favourites tab, optionally grouped by tag. They are kept in
  a `.bookmarks` file in your recipe folder, so the iOS app and the editor see the same list.
- Search: tap the search bar on Recipes or Favourites to find recipes by title, ingredient,
  tag or any word in them, or tap the microphone to search by voice. Before you type, it
  shows your recent searches and the recipes you opened last.
- Write a recipe on your phone with + → Create manually, and edit any recipe's text from the
  ⋮ menu on its page, with a preview before you save.
- The + menu on My recipes also offers Paste and convert, Scan from a photo and Import a file.
- Rename, move or delete a recipe from its ⋮ menu; its photos come along, and Undo brings it
  back.
- Press and hold a folder to move it, copy its link, or delete it.
- Adding a recipe that uses other recipes, like a dressing, to the shopping list asks which
  of them to buy for, so you can skip the ones you already have.
- Swipe a menu right to put the whole menu on the shopping list.
- Tap a linked recipe in the ingredients or steps to open it.
- A More details tab on the recipe page shows extra notes from your recipe file.

### Changed

- The recipe page, My recipes and the menu page have a new look. Recipe pages show one
  ingredient list, larger photos and easier-to-read steps; recipe rows show time, servings
  and tags.
- Swiping a recipe now reveals a button: swipe right for Add to list, left for Delete (or
  Remove on Favourites).
- Pressing and holding a recipe opens the same menu as its ⋮ button.
- Add to list shows a short message with Undo instead of a pop-up.

### Fixed

- Photos saved as HEIC, the iPhone's default, now show on recipes (Android 9 and newer).
- The shopping list counts the same ingredients as the iOS app for recipes that use other
  recipes, and finds them when their files end in capitals, like `Pancakes.COOK`.
- The tabs at the bottom of the screen stay in place inside a folder.
- If Add to list can't save the ingredients, the recipe page now says so.
- The welcome, paywall and getting-started screens reach the bottom of the screen with
  gesture navigation, without a pale strip above the home bar.

## [0.13.0] - 2026-10-08

### Added

- Getting started now asks about allergies, how much time you have on weeknights
  and what you want help with, so your first recipes fit better — and ends on a
  "Your cookbook is ready" page showing what was added for you.
- Clip a recipe from plain text: the clip screen has a new Text tab where you paste a
  recipe copied from a note, a message or an email, and the app turns it into a recipe
  you can cook from.

### Changed

- Recipes in a folder are listed in file-name order. A recipe whose `title:` differs
  from its file name shows the title but sits where the file name sorts.
- In meal plans, notes are `-- note` lines, as in the Cook Editor and CookCLI; a `> note`
  line now shows as plain text.
- Meal plans are now free for everyone, signed in or not: every day of a plan is
  open, and you can add a whole plan to your shopping list without a plan or an
  account.

### Fixed

- Adding a meal plan to the shopping list now buys what the plan says: a dish ordered
  by servings (`{4%servings}` of a recipe that serves two) is added twice, not four
  times, matching the portion shown on the plan.
- Opening your recipes, or a folder of them, is fast however many recipes you
  have: the app now reads only the folder on screen, and only the recipes you
  can see, instead of every recipe in the library. Rows show their file name
  first and fill in the title and photo as they come into view.
- Meal plans are read the same way as in the Cook Editor, CookCLI and the iPhone
  app: a dish ordered by servings (`{4%servings}`) shows how many times the
  recipe is cooked, meal times (`Dinner (19:00):`) are shown, and `-- notes`
  appear as notes.
- The "preparing your recipes" screen at the end of onboarding no longer closes
  after a second or two with the bar half full: it stays up long enough to read
  the cooking facts and fills the bar before your recipes open.
- Turning sync on when your sign-in has lapsed now asks you to sign in again
  instead of showing an error screen that came back every time you closed it.
- Your starter recipes are no longer lost to a slow connection: the download at
  the end of getting started now waits as long as a recipe import does, instead
  of giving up after ten quiet seconds and handing you the demo recipes.
- If the folder you picked for your recipes stops answering — its storage app
  was removed, or the folder itself was deleted — the app now notices on the
  first save and shows the "pick your folder again" banner, instead of failing
  the save with a generic error.

## [0.12.2] - 2026-10-02

### Added

- "What's new" in Settings → About opens this changelog.
- Hit the import limit without an account? You can now sign in for free
  to keep importing, and the import picks up where it stopped.
- Meal plans for today and tomorrow now appear at the top of My recipes, so
  tonight's dinner is one tap away.

### Changed

- Onboarding and sign-in prompts no longer suggest that an account alone
  brings sync, photo imports or meal plans: sync comes with Cook Basic, photo
  and social-link imports with a Cook Cloud plan.

## [0.12.1] - 2026-09-30

### Added

- Signed-out users now see a "Sign in / See plans" prompt at feature gates
  (photo and social-link imports, meal plans, the paywall) instead of a paywall
  they cannot buy from, matching iOS.

### Fixed

- Shopping list: removing a recipe no longer fails when another recipe on the
  list has been deleted, and deleted recipes no longer appear on the aisle tab.
- Sharing: protocol-relative image URLs now resolve, and images missing from
  disk are skipped instead of breaking the share.
- Timers: the background timer service now stops reliably.
- Clipping: cancelling the sign-in alert closes the import instead of leaving an
  empty screen, and a signed-out link import asks about social imports rather
  than photo imports.
- A device without a cook.md account counts as signed out even when an anonymous
  purchase session exists.
- Sign-in alert buttons use the accent label colour.

## [0.12.0] - 2026-09-29

### Added

- Menus (meal plans): a menu screen opened from the recipe browser or a
  `cook://` link, with day cards, scaling, and "add the whole menu to the
  shopping list".
- Menu files opened from other apps are previewed and saved to Plans.
- The Basic plan card in the paywall now lists meal plans.
- Shopping list redesign: the recipe tab shows linked recipes and menu dishes as
  badged sub-sections; restyled aisle tab, tabs, empty state, clear dialog and
  options sheet.

### Fixed

- Shopping list: linked recipes that cannot be found are skipped with a warning
  instead of dropping the entry; repeated linked recipes are grouped as on iOS;
  amounts are right-aligned; long scale factors fit at large font sizes.
- Importing: only the file's actual extension is dropped, file names are trimmed
  before detecting menus, and draft and menu titles are sanitised before
  numbering.
- Local folders: saving a copy never overwrites an existing file, and the mirror
  writes over a name the folder picker already claimed.
- Menus: deep links open in the menu screen, recipe references stay inside the
  recipe root, double taps are ignored while a preview save runs, and the scale
  button and controls are labelled for TalkBack.

## [0.11.0] - 2026-09-23

### Added

- Open `.cook` files from anywhere (file managers, mail, messaging apps) into
  the shared-recipe preview.
- Deep links: `cook://my/<path>` and `https://cook.md/my/<path>` open the recipe
  or folder; long-press a recipe or folder to copy its link.
- The onboarding paywall is offered on a later day's launch instead of right
  away.

### Fixed

- Shopping list warns about recipe reference cycles, and unportioned
  sub-recipes scale correctly.
- Import review: fixed misleading details and blank refusal screens.
- Cook is offered for `.cook` files whose URI carries no file name.

## [0.10.2] - 2026-09-16

### Added

- Cook Cloud paywalls: new copy, Cook Pro purchasable in the app, import
  meters and account states; a plan badge that says where the plan is managed;
  "Manage subscription" for buyers who never signed in; a warning when an
  account merge left two subscriptions billed.

### Fixed

- The real sync error is shown, and sync starts right after buying a plan.
- Transient Play Billing failures are retried instead of reported.
- Lost access to a custom recipe folder is recovered.
- Just-saved recipes are kept, and the first folder sync is faster.
- The expired-session flag is cleared when the user signs back in.
