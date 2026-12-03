# Changelog

What changed in each release of the app, newest first. Internal engineering
notes stay in the private repository; this file is generated from it.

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
