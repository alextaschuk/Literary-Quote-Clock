<h1 align="center">Literary Quote Clock</h1>

<p align="center">
    <img src="misc/demo/demo.jpg" alt="the clock in its frame with a quote that reads There's a train a seventeen minutes to two, said Didier. He blessed himself and got to his feet. He hesitated. 'What's the matter?' 'Shouldn't we say goodbye to Grandpa? He usually has a cheque for me.' —The Public Prosecutor, Jef Geeraerts" width="600"/>
</p>

I made a clock that displays the time using quotes from various books. All 1,440 minutes of the day have at least one corresponding quote, but many have multiple possible quotes that may be used (one is chosen at random). There are over 3,900 possible quotes.

- _Note_: I rewrote this project in C++, which can be found [here](https://github.com/alextaschuk/Lit-Clock-Cpp-Rewrite). The C++ rewrite is designed for Waveshare's 6-inch IT8951 EPD, but if you plan to install the clock on any Waveshare IT8951-based EPD, I _highly_ recommend you use the C++ clock instead. If you're using something other than the 6-inch EPD, you'll need to do some modification to the clock's program, but I recommend this path because the rewritten clock is much faster and the quotes are more readable.

## Table of Contents
<details>
<summary>Click to View</summary>

1. [Materials](#materials)
    1. [Using an EPD with an IT8951 Controller](#using-an-epd-with-an-it8951-controller)
    2. [Using an EPD with a Non-IT8951 Controller](#using-an-epd-with-a-non-it8951-controller)
    3. [Using a Kindle](#using-a-kindle)
2. [How to Setup the Clock (Non-Kindle Only)](#how-to-setup-the-clock-non-kindle-only)
    1. [IT8951-Based Screens](#it8951-based-screens)
    2. [Non-IT8951-Based Screens](#non-it8951-based-screens)
    3. [Additional Setup](#additional-setup)
    4. [Other Commands](#other-commands)
3. [Formatting Text](#formatting-text)
    1. [Character Formatting](#character-formatting)
    2. [Word Formatting](#word-formatting)
4. [Finding, Adding, and Editing Quotes](#finding-adding-and-editing-quotes)
    1. [Quote Validation & Modification Criteria](#quote-validation--modification-criteria)
    2. [Using the Correct Characters for Punctuation Marks](#using-the-correct-characters-for-punctuation-marks)
    3. [CSV Validation with Pytest](#csv-validation-with-pytest)
    4. [Times that Need a Better Quote](#times-that-need-a-better-quote)
5. [Other Notes](#other-notes)
    1. [Credits](#credits)
    2. [Troubleshooting the Pi](#troubleshooting-the-pi)
    3. [How the Clock Works](#how-the-clock-works)
    4. [Books I Have Found Quotes In](#books-i-have-found-quotes-in)
    5. [Miscellaneous](#miscellaneous)

</details>

## Materials
<!--<h2 align="center">Materials</h2>-->
There are three ways to make the clock, depending on your hardware choices: an e-paper display (EPD) that uses an IT8951 controller[^1], an EPD that does not use an IT8951 controller, and a jailbroken Kindle.

### Using an EPD with an IT8951 Controller

This is the hardware that I used to make an IT8951-based clock:

- [Waveshare 6-inch E-ink Display & HAT](https://www.waveshare.com/6inch-hd-e-paper-hat.htm)
- [Raspberry Pi Model 3](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)
    - _Note:_ Any Model Pi should work, as long as the hat fits. Check Waveshare's documentation first.
- The frame is currently a WIP.

*Jump to [setting up IT8951 screens](#it8951-based-screens)*

### Using an EPD with a Non-IT8951 Controller

Most of Waveshare's EPDs do not use an IT8951 driver. This is the hardware that I used to make a non-IT8951-based clock:

- [Waveshare 7.5 inch E-ink Display & HAT](https://www.waveshare.com/7.5inch-e-paper-hat.htm)
- [Raspberry Pi Zero 2WH](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
  - _Note:_ Waveshare sells a [pre-soldered Pi](https://www.waveshare.com/product/raspberry-Pi/boards-kits/raspberry-Pi-zero-2-w-cat/raspberry-Pi-zero-2-w.htm?sku=21039), which is what I used.
- The frame was handmade using walnut wood (see the image at the top of the README).

*Jump to [setting up non-IT8951 screens](#non-it8951-screens-1)*

### Using a Kindle

All you need is a jailbroken Kindle that can run scriptlets. For instructions on how to install the clock on a jailbroken Kindle, check out the [README](/kindle_clock/README.md) in the */kindle_clock/* folder.
    
- Pretty much every modern jailbreak (and probably most older ones, too) has this ability. All that is required to run scriptlets is [SH_integration](https://github.com/KindleModding/sh_integration).

[^1]: IT8951 is a controller chip that serves as the EPD's timing controller, buffering image data and handling electrical signals for screen updates.


## How to Setup the Clock (Non-Kindle Only)
<!--<h2 align="center">How to Setup the Clock</h2>-->

These instructions will assume the clock is being installed on a Pi running some version of the Raspberry Pi OS.

- _Note:_ Any Unix-like OS should work, but I haven't tried any others, so these instructions may not translate one-to-one on other Unix-based operating systems.

Prior to following the instructions below, make sure you have completed a basic setup of your Pi. At a minimum, make sure you've configured your timezone, have connected the Pi to a WiFi network, and have some version of Python3 installed. I also recommend configuring SSH to make your life easier.

The next steps are dependent on the type of driver your screen  uses. For this documentation, I'll focus on setting up the 6" IT8951 screen and the 7.5" non-IT8951 screen, but it should be easy to adapt for other screens too. The functions within my clock work for both types of screen drivers, so you just need to follow the setup instructions that correspond to your screen.


### IT8951-Based Screens

For these screens, Greg Meyer's [IT8951](https://github.com/GregDMeyer/IT8951/tree/master) Python library will be used. It is the library that Waveshare recommends.

1. Follow steps 1, 2, and 4 in the [Working with Raspberry Pi (SPI)](https://www.waveshare.com/wiki/6inch_HD_e-Paper_HAT#Working_with_Raspberry_Pi_.28SPI.29) section of Waveshare's wiki.
    
    - That is, make sure that the screen is properly connected to the Pi, the DIP switch is set to SPI mode, and that the SPI interface is enabled in the Pi's settings.

2. There are a couple of packages that need to be installed for the IT8951 library to work. Run the following:

    ```sh
    sudo apt install build-essential python3-dev python3-tk
    ```

    - `build-essential` is a bundle of C compiler tools.
    - `python3-dev` installs Cythonic stuff for the driver
    - `python3-tk` installs tkinter for the driver. The IT8951 library includes a dev mode where you can print things onto your desktop via tkinter rather than onto the e-paper screen. Even if you don't use the feature, the package is still required.

3. Clone this repository recursively to the Pi (this will download this repository and the IT9851 library) with:

    ```sh
    git clone --recursive https://github.com/alextaschuk/Literary-Quote-Clock.git
    ```

    - _Note:_ If you forget the `--recursive` flag, run `git submodule update --init` to clone the IT8951 library locally.

4. Configure a virtual environment within the cloned repo:

    1. `cd` into the cloned repo and initialize a venv:
        ```sh
        python3 -m venv venv
        ```
    
    2. Activate the venv:
        ```sh
        source venv/bin/activate
        ```
    
    3. Install the clock's necessary packages:
        ```sh
        pip install -r requirements.txt
        ```

5. Install the IT8951 library by running:
    ```sh
    pip install ./[rpi]
    ```

6. The [constants.py](/constants.py) file is set up for non-IT8951 screens by default, so there are a few modifications that will need to be made:

    1. Change the `SCREEN_WIDTH` and `SCREEN_HEIGHT` to your screen's pixel dimensions.

    2. Modify the `VCOM` value to match what is on your screen's FPC.

    3. Change the `SCREEN_TYPE` variable to:
        ```Python
        SCREEN_TYPE = ScreenOptions.IT8951
        ```

    4. Change the `IMAGE_FORMAT` to:
        ```Python
        IMAGE_FORMAT = 'png'
        ```

    5. Depending on the screen's resolution, you may need to increase `MAX_FONT_SIZE`.

7. (Optional) If you are using something other than the 7.5" screen, you will also need to download the correct EPD module from Waveshare and modify clock.py to import and use it instead of the 7.5" module. 

8. (Optional) Verify that everything was installed properly:

    1. Start an interactive interpreter for Python:
        ```sh
        python
        ```

    2. Try importing something from the library:
        ```sh
        from IT8951.display import AutoEPDDisplay
        ```

    3. If no errors are thrown, everything was installed correctly. Exit the interpreter:
        ```sh
        exit()
        ```


9. In the [clock.service](/scripts/clock.service) script, modify the `WorkingDirectory` variable to store the path to the cloned repo and the `ExecStart` variable to store the path to `clock.py` in the cloned repo. Then, move [clock.service](/scripts/clock.service) into `/etc/systemd/system`.

    - For example, if the repo was cloned into the home directory, change the `WorkingDirectory` variable to `WorkingDirectory=/home/[username]/Literary-Quote-Clock`. Similarly, change `ExecStart` to `ExecStart=/home/[username]/Literary-Quote-Clock/venv/bin/python3 /home/[username]/Literary-Quote-Clock/clock.py`.

<!--9. Reload the systemd manager so that it sees the new clock.service file:-->
10. Reload the systemd manager:
    ```sh
    sudo systemctl daemon-reload
    ```

<!--10. Start the clock with:-->
11. Start the clock:
    ```sh
    sudo systemctl enable --now clock.service
    ```

***

### Non-IT8951-Based Screens

1. Waveshare has provided a handy guide for configuring a Pi to use their screen. The guide can be accessed [here](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT_Manual). The "[Working With Raspberry Pi](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT_Manual#Working_With_Raspberry_Pi)" section pertains to this specific project.
    - _Note:_ If you are using a different screen size, refer to the wiki page for your specific screen's setup instructions.

<!--2. After you have verified that the screen is working via Waveshare's demo, clone this repository to the Pi with:-->
2. After verifying that the screen is working via Waveshare's demo, clone this repository to the Pi:
    ```sh
    git clone https://github.com/alextaschuk/Literary-Quote-Clock.git
    ```

    - _Note:_ Don't include the `--recursive` flag! This is only necessary for IT8951 screens.

<!--3. Configure a virtual environment within the cloned repo:-->
3. Configure a virtual environment within the cloned repo:

    1. `cd` into the cloned repo and initialize a venv:
        ```sh
        python3 -m venv venv
        ```
    
    2. Activate the venv:
        ```sh
        source venv/bin/activate
        ```
    
    3. Install the clock's necessary packages:
        ```sh
        pip install -r requirements.txt
        ```

4. The [constants.py](/constants.py) file is set up for non-IT8951 screens by default, but there may be some modifications that will need to be made:

    1. Change the `SCREEN_WIDTH` and `SCREEN_HEIGHT` to your screen's pixel dimensions.

    2. Depending on the screen's resolution, you may need to increase `MAX_FONT_SIZE`.

5. (Optional) If you are using something other than the 7.5" screen, you will also need to download the correct EPD module from Waveshare and modify clock.py to use it instead of the 7.5" module.

6. In the [clock.service](/scripts/clock.service) script, modify the `WorkingDirectory` variable to store the path to the cloned repo and the `ExecStart` variable to store the path to `clock.py` in the cloned repo. Then, move [clock.service](/scripts/clock.service) into `/etc/systemd/system`.

    - For example, if the repo was cloned into a `Desktop/` directory, change the `WorkingDirectory` variable to `WorkingDirectory=/home/[username]/Desktop/Literary-Quote-Clock`. Similarly, change `ExecStart` to `ExecStart=/home/[username]/Desktop/Literary-Quote-Clock/venv/bin/python3 /home/[username]/Desktop/Literary-Quote-Clock/clock.py`.

<!--7. Reload the systemd manager so that it sees the new clock.service file:-->
7. Reload the systemd manager:
    ```sh
    sudo systemctl daemon-reload
    ```

8. Start the clock:
    ```sh
    sudo systemctl enable --now clock.service
    ```


### Additional Setup

This is an optional step to help with desync issues and automatically update the clock, regardless of screen type. I've come across a problem where the clock becomes desync'd with the actual time due to an unstable WiFi connection, causing the screen to not update with a new quote at the correct moment. A workaround to the issue is to add a crontab that reboots the Pi every day at 4 AM. This doesn't always fix the problem, and sometimes the Pi has to be unplugged from its power source, which usually does the trick for some reason. The script will pull changes from the clock's remote repository first, so any updates I make (e.g., adding new quotes) will be automatically downloaded. To can add this cron job, run:

   ```sh
   sudo crontab -e
   ```

   Then, add the following in the file that opens:

   ```sh
   0 4 * * * bash /path/to/Literary-Quote-Clock/scripts/update_clock.sh
   ```

   - Don't forget to modify the path!

### Other Commands
<!--<h3>Other Commands</h3>-->

#### Python

- Generate and save images of the quotes to an images/ directory:
    ```bash
    python3 image_generator.py
    ```
    - _Note_: To save the images in a different directory, change `IMAGE_PATH` in [constants.py](/constants.py)

- Run a validation test on the CSV file that contains the quotes:
    ```bash
    pytest tests/test_csv.py
    ```

#### Clock Logs

- View the top (start) of the clock's logs:
    ```bash
    journalctl -u clock.service
    ```

- View the clock's most recent logs: 
    ```bash
    journalctl -e -u clock.service
    ```


## Formatting Text
<!--<h2 align="center">Formatting Text</h2>-->

### Character Formatting

[JohannesNE's CSV file](https://github.com/JohannesNE/literature-clock/blob/master/litclock_annotated.csv)—which I used as a starting point for gathering quotes—contains quotes that have italic characters. Their project is a website of the literary quote clock, so the formatting of text in a quote could easily be changed using the CSS `font-style` property to specify if the text should be normal or _italic_, and the `font-weight` property to specify how thick the text should be to make it **bold**.

In my case, each style of a font needs its own font file. Since each quote is parsed and drawn on a .bmp image character-by-character, my solution to formatting text is similar to how it is done in Markdown, where a substring of text can be wrapped with custom character delimiters to specify when different font styles should be applied.

#### Italic '`◻`' (White Medium Square, `U+25FB`) 

Wrap a substring with this character to *italicize* it.

For example, a `quote` column in the CSV stores:

> Henry held out his hand for the note, which Victoria gave over in exchange for a Sweet Caporal. There were only four words: ◻Tomorrow morning. 2 o’clock◻.

Which will be formatted as:

<p align="center">
    <img src="misc/demo/italic-example.bmp" width="600"/>
</p>

#### Bold: '`◯`' (Large Circle, `U+25EF`)

Wrap a substring with this character to **bold it**.

There aren't any quotes yet where the bold delimiter has been needed, but I have added it as an option just in case.

#### Italic and Bold

Text can be wrapped with both the italic and bold delimiters to make it ***italic and bold***.

There aren't any quotes yet where the bold delimiter has been needed, but I have added it as an option for future quotes.

---

### Word Formatting

There are some instances where preserving a quote's original formatting can help to improve the readability of the quote. They're rarely useful as there is limited screen space to work with, but I have added them anyway.

#### Newline: '`␤`' (Symbol For Newline, `U+2424`)

Add this character to put the succeeding word(s) on a new line (equivalent to `\n`). Though this option makes very little difference, I've decided to keep it just in case.

For example, a `quote` column in the CSV stores:

> He smiled to himself and went to his office and waited for the telephone call that he knew would come. ␤It came at two o’clock that afternoon.

<p align="center">
    <img src="misc/demo/newline-comparison.png" width="900"/>
</p>

---

#### Double Newline '`⇇`' (Leftwards Paired Arrows, `U+21C7`)

Add this character to put a blank line between wrapped text and the next word (equivalent to `\n\n`).

For example, a `quote` column in the CSV stores:

> A full one hundred meters down the slope, Kazuo Kiriyama didn't look back. Instead, he glanced down at his watch. ⇇The second hand had just made its seventh click past five.

<p align="center">
    <img src="misc/demo/double-newline-comparison.png" width="900"/>
</p>


## Finding, Adding, and Editing Quotes
<!--<h2 align="center">Adding, Editing, and Finding Quotes</h2>-->

This section outlines a set of criteria to follow when adding a new quote or evaluating if an existing quote should be modified or removed. Every quote for the clock should conform to these criteria (for the most part; some of the criteria are subjective).

---

### Quote Validation & Modification Criteria

#### Can the quote be used for both the A.M. and P.M. times of the day?

If I'm adding a quote and I know what time of day the timestring is for, then I will only add it for that time. Otherwise, if it's vague enough, I'll use it for A.M. and P.M.

Example 1:
> At **8 o’clock** on Thursday morning Arthur didn't feel very good.
>
> —_The Hitchhiker’s Guide to the Galaxy_, Douglas Adams
  
Clearly, this quote should only be used for 08:00. Check if there is also a row for the quote at 20:00. If there is, remove it.

Example 2:
> The front doorbell rang at **one minute to ten**, and Karl answered it.
>
> —_Best Kept Secret_, Jeffrey Archer

This quote was only used for 9:59, but, unless you have read the book and know the context, it's vague enough that "__one minute to ten__" could refer to 9:59 or 21:59. For this example, I haven't read this book so I would update the CSV to use the quote for 21:59 too.

---

#### Does the quote mention more than one time of the day?

If a quote has more than one possible timestring, add new rows at the correct spots in the CSV for the other timestrings, if they don't already exist.
  
Example 1:

> My watch lay on the dressing-table close by; glancing at it, I saw that the time was **twenty-five minutes to seven**. I had been told that the family breakfasted at nine, so I had nearly two-and-a-half hours of leisure. Of course, I would go out, and enjoy the freshness of the morning.
>
> —_Ravensdene Court_, J.S. Fletcher

This quote was used for 06:35, but it has an additional timestring for 09:00. However, 09:00 had no row that used this quote. Additionally, it is clear from the context of the quote that the time of day is morning, so the quote should only be added for 9:00 and not 21:00 nor 18:35. Using the quote for 09:00, it would look like this:

> My watch lay on the dressing-table close by; glancing at it, I saw that the time was twenty-five minutes to seven. I had been told that the family breakfasted at **nine**, so I had nearly two-and-a-half hours of leisure. Of course, I would go out, and enjoy the freshness of the morning. 
>
> —_Ravensdene Court_, J.S. Fletcher

Example 2:

> “Both women who died were killed in the morning, a little bit before ten o’clock.” I closed my eyes, trying to picture the reports Genosa had given me. “Right… **nine forty-seven** and nine forty-eight. They died at the same time.”
>
> —_Blood Rites_, Jim Butcher

> “Both women who died were killed in the morning, a little bit before ten o’clock.” I closed my eyes, trying to picture the reports Genosa had given me. “Right… nine forty-seven and **nine forty-eight**. They died at the same time.”
>
> —_Blood Rites_, Jim Butcher

This quote was being used for both 09:47 and 09:48. It is best to avoid the possibility of having the same quote be displayed back to back, even though the time strings are different. There are three options on what to do in this situation:

1. Use this quote for either 09:47 or 09:48, but not both (best).
2. Split the quote up—not possible with this quote, since both time strings are in the same sentence.
3. In the event that this quote was the only quote for 09:47 and 09:48 an exception is made and the quote may be used for both times.

For this quote, option 1 would be selected: the quote would be used only for 09:48 because there are ten possible quotes for 09:47 and only one for 09:48 (not including the quote). Additionally, this quote should not be used for 10:00 (see [Does the quote specify an exact hour and minute?](#does-the-quote-specify-an-exact-hour-and-minute) for an explanation).

---
  
#### Does the quote require more or less context  (i.e., a preceding and/or succeeding sentence), or would adding more context enhance the quote?

Example 1:
> There were only four words: ***Tomorrow morning. 2 o’clock***. —_Full Dark, No Stars_, Stephen King

The context of this sentence is not clear to the reader by itself. The four words could be words that someone spoke, wrote, or read. However, when preceding sentence is added, the context becomes clear: 

> Henry held out his hand for the note, which Victoria gave over in exchange for a Sweet Caporal. There were only four words: ***Tomorrow morning. 2 o’clock***.

Now, it is clear to the reader that the four words were written on a note that a character named Victoria traded to someone named Henry for a pack of Sweet Caporals (a brand of cigarettes).

Example 2:

> It was **nine o’clock** when we finished breakfast and went out on the porch. —_The Great Gatsby_, F. Scott Fitzgerald

By itself, this quote does not require more context to understand it. However, we can include the succeeding sentence to provide a bit more information to the reader:

> It was **nine o’clock** when we finished breakfast and went out on the porch. The night had made a sharp difference in the weather, and there was an autumn flavor in the air. —_The Great Gatsby_, F. Scott Fitzgerald

When deciding whether or not to add additional (albeit useless) context, it's important to consider the size of the clock's display. An extra sentence may enhance the quote, but depending on the overall length of the quote, the size of text on the display could be reduced making it harder to read the time. This is a very subjective decision, but I prefer to keep quotes between 4 and 8 lines long.

---

#### Does the quote specify an exact hour and minute?

The strictness of this rule is dependent on a quote-to-quote basis and the wording that is used. If a quote's time string could be interpreted as within ±1 minute of the time that is mentioned, such as "just past [**time**]," "just before [**time**]," or something similar, the quote may be used for the minute before/after the time that is mentioned. If a quote's time string is vauge, but could be inclusive of a specific time such as "around [**time**]", the quote may be used for the **time** that is mentioned. The important thing is that all non-specific quotes that are usable should be consistent in when they're used.

- "just past [**time**]" should only be used for the minute after the time that is mentioned.
- "just before [**time**]" and "nearly [**time**]" should only be used for the minute before the time that is mentioned.

Example 1:

> Shuya held his watch up to the moonlight. The finely crafted old model K. Hattori diver’s watch (a gift, like most of his possessions, with him living in an orphanage) read **just past 2:40**.
>
> —_Battle Royale_, Koushun Takami

This quote can be used for either 02:41, 02:40 (or both, in the event that it is the only option for both times), or 02:40 (in which case the time string should be "**2:40**").

Example 2:

> Raymond came back with Masson **around one-thirty**. His arm was bandaged up and he had an adhesive plaster on the corner of his mouth. The doctor had told him it was nothing, but Raymond looked pretty grim. Masson tried to make him laugh. But he still wouldn't say anything.
>
> —_The Stranger_, Albert Camus

Prior to modification, this quote was used for 13:31. Vauge language such as "around" leaves too much room for interpretation and doesn't tell the reader what time it actually is. However, because "around" is inclusive of 13:30, it is valid to change the time string to be "**one-thirty**".

> Raymond came back with Masson around **one-thirty**. His arm was bandaged up and he had an adhesive plaster on the corner of his mouth. The doctor had told him it was nothing, but Raymond looked pretty grim. Masson tried to make him laugh. But he still wouldn't say anything.
>
> —_The Stranger_, Albert Camus

Example 3:

> When Odell arrived back at the hotel **a few minutes after four**, the first thing he did was order a large flask of hot fruit punch before walking out onto the veranda to take up his post.
>
> —_Paths of Glory_, Jeffrey Archer

This quote was used for 16:03. Similar to the previous example the word "few" it too vague for this to be a time string. However, the language of this time string specifies that the time is _after_ 16:00, and therefore should not be used for 16:00 either. 

- Though this quote could be used for 16:00 instead (with the timestring being "**four**"), I'd opt to delete the quote since 16:00 already has several other options. If 16:00 only had a few quotes (< 3), I'd use it for that time.

#### Is the timestring part of a journal entry, used to mark a new chapter, etc?

This is completely subjective, but if it can be avoided, I don't use quotes where the timestring is used for things like timestamping the the start of a chapter or journal entry.

Example 1:

> Sunday, April 5
>
> **6:49 A.M.**
>
> Alexa Hampton was awakened by a sensation in her chest. The alarm wasn't set to go off for another eleven minutes, but she knew her sleep was finished.
>
> —_Syndrome_, Thomas Hoover

Example 2:

> **9:54** This is sheer torture. My arms have never ached so much in my entire life. The blankets weigh a ton, and the sheets won’t go straight and I have no idea how to do the wretched corners. How do chambermaids do it?
>
> —_The Undomestic Goddess_, Sophie Kinsella

---

### Using the Correct Characters for Punctuation Marks

The double quotation mark (`"`, `U+0022`) should not be used. Instead, use the left double quotation mark (`“`, `U+201C`) and right double quotation mark (`”`, `U+201D`) for text, such as the opening and closing of a quotes.

- Incorrect: 
    > "It was **ten minutes past one**." "You are sure of that?" —_Death on the Nile_, Agatha Christie

- Correct:
    > “It was **ten minutes past one**.” “You are sure of that?” —_Death on the Nile_, Agatha Christie

The single quotation mark/apostrophe (`'`, U+0027) should not be used. Instead, use the left single quotation mark (`‘`, `U+2018`) and right single quotation mark (`’`, `U+2019`).

- Incorrect:
    > He'd put a handful of dried raisins in a cloth in his pocket and at **noon** they sat in the dead grass by the side of the road and ate them. —_The Road_, Cormac McCarthy

- Correct:
    > He’d put a handful of dried raisins in a cloth in his pocket and at **noon** they sat in the dead grass by the side of the road and ate them. —_The Road_, Cormac McCarthy

Other punctuation, such as em dashes (`—`, `U+2014`) and horizontal ellipsis (`…`, `U+2026`), should use the correct unicode character.

- Incorrect (uses three full stops/periods):
    > “Hickock, 33 years old, died first, at 12:41 A.M.; Smith, 36, died at 1:19 ...” —_In Cold Blood_, Truman Capote

- Correct:
    > “Hickock, 33 years old, died first, at 12:41 A.M.; Smith, 36, died at 1:19 …” —_In Cold Blood_, Truman Capote

---

### CSV Validation with Pytest

[test_csv.py](/tests/test_csv.py) is a helpful test file that can (should) be run after any modification is done to [quotes.csv](/quotes.csv). It ensures the CSV is correct and will not break the clock (e.g., it verifies that each minute of the day has at least one quote, which is necessary for the clock's quote caching logic).

To test the CSV, from the clock's root directory run:

```bash
pytest tests/test_csv.py
```

- _Note_: Additionally, [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv) is a useful VS Code extension that makes it easier to identify which column a piece of text belongs to, and to quickly check if the CSV file is consistent.

---

### Times that Need a Better Quote
<!--<h3>Times that Need a Better Quote</h3>-->

The tables below outline times where all of the following are true:
- There is only one quote for that time.
- The quote doesn't match the criteria listed above.
- The quote cannot be removed since it's the only option for that time.

| 00:00 | 01:00 | 02:00 | 03:00 | 04:00 | 05:00 | 06:00 | 07:00 | 08:00 | 09:00 | 10:00 | 11:00 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 00:57 |       |       |       |       | 05:26 | 06:02 | 07:02 | 08:02 | 09:08 | 10:16 | 11:28 |
|       |       |       |       |       | 05:31 | 06:49 | 07:08 |       | 09:38 | 10:19 |       |
|       |       |       |       |       |       |       | 07:16      |       |       |       |       |
|       |       |       |       |       |       |       | 07:17           |       |       |       |       |
|       |       |       |       |       |       |       | 07:22 |       |       |       |       |
|       |       |       |       |       |       |       | 07:36 |       |       |       |       |
|       |       |       |       |       |       |       | 07:48 |       |       |       |       |

| 12:00 | 13:00 | 14:00 | 15:00 | 16:00 | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 | 22:00 | 23:00 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 12:09 | 13:18 | 14:04 | 15:29 | 16:16 | 17:34 | 18:04 | 19:44 | 20:17 | 21:09 | 22:49 | 23:24 |
| 12:21 | 13:26 | 14:05      |       | 16:31      |       | 18:08 |       | 20:23 | 21:46 |       |       |
| 12:31 |       |       |       |       |       | 18:21 |       | 20:36 | 21:52 |       |       |
| 12:57 |       |       |       |       |       | 18:49 |       |       |       |       |       |

---

## Other Notes
<!--<h2 align="center">Other Notes</h2>-->

### Credits
<!--<h3 align="center">Credits</h2>-->

I used [Johannes Enevoldsen's CSV file](https://github.com/JohsEnevoldsen/literature-clock/blob/master/litclock_annotated.csv) as a starting point for gathering quotes, and have since made several modifications to the quotes in the file.

An image is generated by parsing the cached CSV file and drawing the quote on a .bmp file. I originally used a self-modified version of elegantalchemist's [quote_to_image.py](https://github.com/elegantalchemist/literaryclock/blob/main/quote%20to%20image/quote_to_image.py) program to generate images of the quotes. The biggest modification I made to the image generation files is that it could handle italic and bold characters, but the code turned into something that was unmaintainable and needed significant refactoring. I rewrote the program from scratch, allowing for any future formatting additions or modifications to be easily added later down the line. The logic for converting a row from the CSV file into an image primarily lives in [image_generator.py](/image_generator.py), with [writer.py](/writer.py) containing class definitions, and [constants.py](/constants.py) containing global variables.

### Troubleshooting the Pi
<!--<h3>Troubleshooting the Pi</h3>-->

The Raspberry Pi Zero 2W cannot connect to a 5 Ghz WiFi channel; it only works with 2.4 GHz. If you have issues connecting, try the following to troubleshoot:

  1. Log into your modem and temporarily disable the 5 GHz channel, allowing the Pi to connect only to the 2.4 GHz channel. After it connects, you can re-enable the 5 GHz channel.
     - _Note: You shouldn't have to do this every time you turn the Pi on. Once it connects to your WiFi on the 2.4 GHz channel for the first time, it should do so automatically every time moving forward._
  2. Rename the 2.4 GHz channel to have a different SSID.
     - E.g. `SSID-Name-2_4GHz`

If you take the clock into a new timezone, the Pi's localization settings need to be changed manually. Otherwise the clock won't display the correct time.

### How the Clock Works
<!--<h3 align="center">How the Clock Works</h2>-->

<p align="center">
<img src="./misc/demo/startup-img.bmp" alt="The clock's startup image" width="400"/>
</p>

This project was a gift, so I wanted it to be as plug-and-play as possible. To achieve this, I created a simple systemd unit configuration file ([clock.service](/clock.service)) that starts the clock by running the [clock.py](/clock.py) file after the Pi connects to a WiFi network. It still takes about half a minute for the Pi's internal clock to be updated from this point, so the clock performs a full initialization on the screen to remove any ghosted Pixels and displays a startup image in the meantime, then goes to sleep for 30 seconds.

All of the clock's logic lies in [clock.py](./clock.py), and all of the quotes are stored in [quotes.csv](./quotes.csv). When the clock is first run, the quotes are cached. The program runs in a continuous loop that calls the `main()` function once every minute. The clock maintains a buffer that contains three images, each a succeeding minute past the current minute of the hour. At the top of a minute—technically, the 59th second of the previous minute; you'll see what I mean—`display_quote()` is called, and the image at the front of the buffer is displayed to the screen. Then, `refresh_buffer()` is called, which removes the quote that was just displayed from the buffer and appends a new image for the time that is three minutes ahead of the next image to be displayed.

Here's an example: Suppose that the clock's program is started at 13:31:15. After sleeping for 30 seconds (it is now 13:31:45), the first image to be displayed is generated outside of the `main()` function and is appended to the buffer (this is necessary because of how the buffer works). Then, the `main()` function is called. Inside of `main()`, `display_quote()` is called, to display the image for 13:31. Then, `refresh_buffer()` is called. Inside of this function, the image for 13:31 is removed from the buffer, and the buffer is populated with images for 13:32, 13:33, and 13:34. Assuming this whole process took 1 second, the time is now 13:31:46, so the program goes to sleep for 13 seconds.

- If you're wondering why it slept for 13 seconds instead of 14 (since 60-46 = 14), this is because it takes ~1 second for the image shown on the screen to change, so the program wakes up at the 59th second of the minute instead of the 0th second of the next minute. This makes it look like the change is actually occurring at the 0th second of the next minute instead of the 1st second.

The program wakes up at 13:31:59, and calls `display_quote()` to show the quote for 13:32 on the screen. Then, `refresh_buffer()` is called, which removes the image for 13:32 from the buffer and appends an image for 13:35. The program then sleeps until 13:32:59.

### Books I Have Found Quotes In
<!--<h3>Adding My Own Quotes</h3>-->

As I find quotes in the books I read in my free time, I add them to the CSV file (see [my-quotes.csv](./misc/my-quotes.csv) for all of the quotes I have found).

| Title                          | Author               | Number of Quotes      |
| ------------------------------ | -------------------- | ----------------      |
| Battle Royale                  | Koshun Takami        | 59                    |
| Stoner                         | John Williams        | 23                    |
| All Quiet on the Western Front | Erich Maria Remarque | 20                    |
| In Cold Blood                  | Truman Capote        | 84                    |
| The Road                       | Cormac McCarthy      | 7                     |
| Butcher’s Crossing             | John Williams        | 16                    |
| The Great Gatsby               | F. Scott Fitzgerald  | 51                    |
| Before the Coffee Gets Cold    | Toshikazu Kawaguchi  | 8                     |
| Dungeon Crawler Carl           | Matt Dinniman        | 6                     |
| Carl’s Doomsday Scenario       | Matt Dinniman        | 2                     |
| Dune                           | Frank Herbert        | 4                     |
| Dune Messiah                   | Frank Herbert        | 3                     |
| Children of Dune               | Frank Herbert        | 16                    |
| God Emperor of Dune            | Frank Herbert        | 10                    |
| Heretics of Dune               | Frank Herbert        | 11                    |
| Chapterhouse: Dune             | Frank Herbert        | 6                     |
| Augustus                       | John Williams        | 8                     |
|                                | Total                | 334                   |

- *Note*: Some quotes contain more than one time string, so the third column represents the total quotes used from each book, not the number of unique quotes.

### Miscellaneous
<!--<h3>Miscellaneous</h3>-->

Waveshare has some additional helpful [documentation](https://www.waveshare.com/wiki/E-Paper_APi_Analysis#Python) on other functions and things that can be done on the screen (separate from their config guide).
