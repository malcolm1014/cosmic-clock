# Cosmic clock

An interactive article and small learning game: all 13.8 billion years of the universe on one 12-hour clock. The Big Bang is at midnight, and so is right now.

**Live:** https://malcolm1014.github.io/cosmic-clock/

- **The story:** ten short chapters that move the clock as you read, each with a challenge worth up to three stars, then a five-round timeline game. Progress stays in the reader's browser.
- **Four dials:** even hours, powers of ten (the first moments), human history (the clock's final second), and real time.
- **Three pictures you can turn and tilt:** the cosmic web, the Milky Way, and the Sun and Earth.
- **Past midnight:** keep going for another 10 billion years, with Andromeda either merging or missing.
- **Exact time:** compares the device clock with a public time server (Akamai) and shows the margin, usually a few hundredths of a second. It is not an atomic clock.
- **Charts and real examples:** size, temperature, star-making and contents of the universe over time, plus eight drawings linked to the real thing.
- **Your sky:** a star chart for any place and date, planet positions, and stars sorted by colour and brightness.
- **Sound:** optional ticks and chimes, made in the browser.

Everything is in `index.html`, with no build step. Open it in a browser, or run `python3 -m http.server`.

Size, temperature and redshift come from a flat expansion model with Planck 2018 values. The pictures are illustrations, not simulations. Planet positions use NASA JPL's approximate method and are within about 0.1° of JPL Horizons for the date tested (31 December 2026). The sky chart as a whole is good to about a degree.

The page loads fonts from Google and asks Akamai for the time. A place typed into the sky chart stays in that browser. Sources are linked at the bottom of the page.

## License

[MIT](LICENSE)
