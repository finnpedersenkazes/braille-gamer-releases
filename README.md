# Braille Gamer

English · [Français](README.fr.md) · [Dansk](README.da.md)

Games to play on a braille display. Braille Gamer turns a braille display and a
small computer such as a Raspberry Pi into a games console for blind children
and adults: eight games, from catching a falling ball and repairing a railway track to guessing a
number and clearing a minefield.

- **Nothing to learn.** Plug in the display and the power. There are no menus:
  the display greets the player by name, and the first game is one key away.
- **One USB key per player.** The key holds the player's licence, their games,
  their settings and their best scores. Several players share one device, each
  with their own key.
- **For beginners too.** The simplest games need no reading at all. A helper
  chooses which games each player sees.
- **Friends can join in.** With a screen or television on the HDMI port, what
  the display shows is on the screen too.
- **Just pull the plug.** Nobody has to shut the device down.
- **English, French and Danish**, each in its own braille code.

## What you need

- A Raspberry Pi with its power supply and a microSD card. A Raspberry Pi 3 is
  enough.
- A braille display that connects by USB.
- A USB key for each player.
- For the installation only: the internet, a keyboard and a screen.

Another computer running a Debian-based Linux should work too, but only the
Raspberry Pi has been tried, and only there is the card protected so that the
plug can simply be pulled.

## Install

1. Write Raspberry Pi OS Lite to the microSD card with Raspberry Pi Imager. In
   its settings, choose a user name and a password and enter your Wi-Fi.
2. Start the Pi, log in, and type this as one line. The last word is the
   device's language: `fr` for French, `en` for English, `da` for Danish.

   ```bash
   curl -f https://www.finnpedersenfrance.com/braille-gamer/install | bash -s fr
   ```

3. When it says `Done`, type `sudo reboot`.

After the restart the games start by themselves, and the microSD card is
protected: the power can be taken away at any time.

## A licence for each player

Without a licence, two games are there to try, with or without a USB key. A licence gives a player every game, their own list of games and their
name in the greeting. It is made for one player and one USB key.

1. Put the USB key in the device. The device writes the file
   `Brailleshell/Licence.md` on the key.
2. Open that file on any computer. Send its lines to the seller, with the
   player's name and the institution filled in.
3. You receive the signed licence, a few lines of text. Save them as
   `Brailleshell/Licence.md` on the key, in place of the first file.
4. Put the key in the device. It greets the player by name, and every game is
   there.

## Choosing a player's games

The device writes `Brailleshell/Menu.md` on a licensed key. Open it on any
computer: `[x]` puts a game in the player's list, `[ ]` takes it out, and the
order of the lines is the order of the list.

```markdown
# Menu

- [x] catch
- [x] repair
- [ ] jump
- [x] shut down
```

`shut down` is the last entry of the list, after the last game: choosing it
asks whether to shut the device down. `[ ]` takes it away.

## Updating

Run the install command twice, with `sudo reboot` after each: first with
`unlock` as the last word, then with the language as written above.

## Licence

Braille Gamer is proprietary software. Copyright (c) 2026 Finn Pedersen. All
rights reserved. This repository holds releases only.
