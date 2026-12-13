# 📦 Card Binder

A Card Binder is a book for your [Mob Capture Cards](Mob-Capture-Card). One binder holds up to
250 cards, so your whole collection fits into a single inventory slot.

![Card Binder](images/card_binder_item.png)
![Nether Card Binder](images/nether_card_binder_item.png)
![End Card Binder](images/end_card_binder_item.png)

Inside, the Nether and End binders look like this:

![Inside the Nether Card Binder](images/card_binder_screen_nether.png)

![Inside the End Card Binder](images/card_binder_screen_end.png)

## 📚 Three Binders

There are three Card Binders. They all work the same way and all hold 250 cards. Only the look is
different: each one has its own cover and its own book design inside.

| Binder                 | Cover                    | Book design |
|------------------------|--------------------------|-------------|
| Card Binder            | Green, with a creeper    | Overworld   |
| Nether Card Binder     | Red, with a ghast        | Nether      |
| End Card Binder        | Purple, with an enderman | End         |

Pick the one you like best.

## 🛠️ Crafting

All three use the same pattern: six leather, one book in the middle and two extra items above and
below the book. The two extra items decide which binder you get.

| Binder                 | Extra items    |
|------------------------|----------------|
| Card Binder            | 2 string       |
| Nether Card Binder     | 2 blaze powder |
| End Card Binder        | 2 ender pearls |

![Card Binder recipe](images/recipes/card_binder/card_binder.png)
![Nether Card Binder recipe](images/recipes/card_binder/nether_card_binder.png)
![End Card Binder recipe](images/recipes/card_binder/end_card_binder.png)

Every crafted binder gets a random name, such as "Trail Log", "Ember Album" or "Void Album".
There are eight names for each binder.

## 🃏 Using the Binder

1. Hold the binder and right-click to open it.
2. Shift-click cards in your inventory to put them in. Each card gets its own pocket, even if
   you shift-click a whole stack.
3. Use the < and > buttons to turn the pages. Each page shows 25 cards, so there are 10 pages.
4. Hover over a card to see it on the right page: its name, a small moving model of the mob,
   its rarity and its type.
5. Close the binder. The cards stay inside.

![Card Binder with a hovered card](images/card_binder_screen_overworld.png)

The binder only takes Mob Capture Cards. Other items, including filled Mob Catchers, stay out.

### 🔎 Search

Type into the search field at the top of the right page. Cards that do not match fade out. If the
current page has no match, the binder jumps to a page that has one. Below the page number you see how many cards
match. The search looks at the card name, the mob type, the variant and the color.

![Searching for "piglin" in a Nether Card Binder: 3 cards found](images/card_binder_search.png)

### 🏷️ Tooltip

Hover over the binder in your inventory to see how many cards it holds and how many of each
[rarity](Mob-Capture-Card#-rarity).

![Card Binder tooltip with rarities](images/card_binder_tooltip.png)

## 🏗️ Commands

```
/give @p easy_mob_farm:card_binder
/give @p easy_mob_farm:nether_card_binder
/give @p easy_mob_farm:end_card_binder
```

A binder from `/give` or the creative menu has no random name. Add one with the
`CardBinderTitle` tag, a number from 0 to 7:

```
/give @p easy_mob_farm:end_card_binder{CardBinderTitle:2}
```

## 💡 Good to Know

- Getting any of the three binders unlocks the Card Collector [advancement](Advancements).
- Cards keep everything when you store them: mob, rarity, variant and color.
- A binder does not stack. Each binder is one item.

## 🔗 Related

- [Mob Capture Card](Mob-Capture-Card) - what the cards are and how to get them.
- [Mob Farm](Mob-Farm) - where you use the cards.
