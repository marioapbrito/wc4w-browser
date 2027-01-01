# Wing Commander IV in the browser

A web page that plays your own copy of Wing Commander IV: The Price of Freedom.
It is experimental.

The page holds no part of the game. It translates the program of Origin's
Windows 95 upgrade in your browser and reads the other files from your copy of
the game. Your files stay on your computer, nothing is sent anywhere.

## How to play

You need a computer with a current browser and the game files, from the CDs or
the Steam release.

1. Open `index.html`, from this site or as a downloaded file.
2. Optional: skipped if `wc4win95.zip` is hosted alongside `index.html`.
   Otherwise, click **Download upgrade** to get that file from
   [Wing Commander CIC](https://www.wcnews.com/wcpedia/Windows_95_Upgrade), then
   **Choose upgrade** to open it in the page. This is needed once.
3. Click **Choose folder** and take the folder with the game's `.TRE` archives.
   With CDs, first copy the files of all of them into one folder.
   Chrome and Edge remember the folder for your next visit.
4. Click **Play**.

- F11 switches to full screen and back, on a Mac Control+Command+F.
- To use a joystick, connect it and press one of its buttons before you start.
  The page shows its axes and buttons, and any button can act as a key.
- If the browser refuses the folder, as it may for one in `Program Files`, click
  **Choose without remembering**. You then choose it again on every visit.
- Enhanced movies in `.vob` or `.mp4` files are found in the game folder, or in
  another one that you choose. The page remembers your choice.

## Campaigns

**Campaign** has Wing Commander IV and a short new one, Pirate Patrol. Pirate
Patrol is a proof of concept with a single mission: it lays the foundations for
custom campaigns in the future.

It uses ships and rooms from your copy of the game and doesn't change your
files. Each campaign has its own saved games. Export and import work on the
chosen one.

## Good to know

- Saved games stay in the browser, for the address that you opened the page
  from. Export them from the page to keep or move them.
- The program of the DVD, Steam and GOG releases is a different version that the
  page can't use. That is why it asks for the upgrade.
- The automatic tests use Chromium. Other browsers and the files of the GOG
  release have not been tested.
- If something goes wrong, the page can save the log of the session.

## Licenses

DVD movies are decoded by [FFmpeg](https://ffmpeg.org) 7.0.2, under the GNU
Lesser General Public License 2.1 or later. It is a separate module in the page,
which you can replace there. `wc4w-ffmpeg-source.tar.gz` has its source code and
builds the module.

This is an unofficial project, not connected with Electronic Arts or Origin
Systems. Wing Commander is a trademark of Electronic Arts.
