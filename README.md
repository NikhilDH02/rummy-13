# Rummy 13

Indian Rummy (13 cards) for 2 to 6 players, played live in the browser with friends on other devices. There are no accounts and no game server: the browsers connect to each other directly.

**Play it here: https://nikhildh02.github.io/rummy-13/**

## Starting a game

1. One player opens the page, types a name, chooses the number of **players** (2 to 6), **decks** (1 to 3) and **deals**, then presses **Create game**.
2. They share the 5-letter code, or the invite link, with everyone else.
3. Friends open the same page, type the code and press **Join game**.
4. The game starts by itself when every seat is filled. The host can also press **Start now** to begin with fewer players.

Each deck has 52 cards plus 1 printed joker. One deck is enough for up to 3 players; 4 or more players need at least 2 decks.

The host's browser runs the game, so the host should keep their page open. If anyone reloads or loses their connection, they can come back from the same browser with **Resume** (host) or **Rejoin** (everyone else).

## Rules

### Each deal

- Everyone is dealt 13 cards face down. Press **Flip my cards** to see yours.
- A random player picks the joker card from the remaining deck. It goes face down under the closed deck.
- The first card of the deck is turned up to start the open pile.

### Goal

Arrange all 13 cards into melds, then declare:

- at least one **pure sequence of 4 or more cards**, and
- every other card in **sequences** or **sets**.

For example: 4 + 3 + 3 + 3.

### Melds

| Meld | What it is | Example |
| --- | --- | --- |
| Pure sequence | 3 or more cards in a row, same suit, no joker | 4♥ 5♥ 6♥ |
| Sequence | Same, with jokers filling gaps | 4♥ joker 6♥ |
| Set | 3 or 4 cards of the same rank in different suits (a joker may fill in) | 7♠ 7♥ 7♦ |

An ace can be low (A 2 3) or high (Q K A), but a sequence can't wrap round (K A 2).

### Jokers (closed joker)

- The card under the deck sets the **wild joker**: every card of that rank, in any suit, is wild. If it's a printed joker, aces are wild.
- The wild joker starts **closed**. It opens for you, and only you, as soon as your hand holds a pure sequence. Until then, wild-rank cards are ordinary cards for you.
- Printed jokers always work.
- You can't pick a printed joker from the open pile, or a wild card once your joker is open. The very first open card is the exception.

### Your turn

- Turns go round the table. Draw one card from the closed deck or the open pile, then discard one.
- To declare, drag your 14th card onto **Finish** (or select it and press **Declare**).
- **Drop**: at the start of your turn you can give up the deal: 20 points before you've drawn any card, 40 after. You sit out the rest of the deal.
- **Wrong show**: declaring with an invalid hand costs 80 points and also puts you out of the deal.
- If only one player is left in the deal, they win it.
- When someone makes a valid show, everyone still in the deal groups their cards and presses **Submit**. The deal ends when all of them have submitted.

### Scoring

- The winner of a deal scores 0.
- Everyone else scores their unmelded cards: A, K, Q and J count 10, number cards count their number, jokers count 0. The most you can lose in one deal is 80.
- With no pure sequence, every card counts. With one, cards in sequences and sets are spared and only loose cards count.
- If you never opened the joker, wild-rank cards count their normal value.
- After the chosen number of deals, the **lowest total wins**.
- Press **Rematch** to play another match with the same players and the same code. If someone has gone, the host can start the rematch without them.

## Arranging your hand

- Drag and drop cards between groups, with a live label on each group.
- **By suit** and **By rank** sort your cards. By rank puts cards of the same rank together, ready for sets.
- **Auto-group** searches your hand for the arrangement that leaves the fewest points, and lays each meld out in order. Check it before you declare: it's a helper, not a rule.

## Other features

- Shuffle-and-deal animation at the start of each deal. Cards fly from the deck and the open pile to whoever draws them, and onto the pile when someone discards.
- Sounds: a shuffle at the start of each deal, a card slap on every discard, a fanfare for the winner and a sad trombone for a wrong show. A soft ting and a short vibration tell you it's your turn. Use the **Sound** button to turn sound off.
- **Chat** with text, emojis, 18 cartoon diplomat stickers (trash talk, sad and victory) and ready-made taunts. Every message floats across everyone's table for a few seconds, then bursts.
- At key moments, for example when someone takes your discard, makes a wrong show or wins, the game suggests a taunt. Nothing is sent unless you tap it.
- **Style**: choose an avatar, which everyone at the table sees, plus a table felt (green, blue, burgundy, purple, charcoal) and card backs, which only you see.
- On a phone held sideways, the whole table fits on one screen with bigger cards and a fanned-out hand.

## Install it as an app

- **Android and Chrome on a computer:** press **Install app** on the start screen, or use the browser's install option.
- **iPhone and iPad:** open the page in Safari, tap **Share**, then **Add to Home Screen**.

The installed app opens full screen from your home screen. It still needs an internet connection to play, because the players' browsers connect over the internet.

## How it works

The game is a single `index.html` file, plus a web app manifest, a small service worker (`sw.js`) and icons so it can be installed. It uses [PeerJS](https://peerjs.com/) to connect browsers over WebRTC. The public PeerJS server only introduces the players to each other. The host's browser holds the deck and checks every move, and each player only receives their own cards.

To run it locally, serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Some strict networks (certain office or school Wi-Fi) block direct browser-to-browser connections. If a friend can't join, try mobile data or another network.
