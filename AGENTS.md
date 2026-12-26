# AGENTS.md

Karaoke page for dancing round the Christmas tree: 11 Danish Christmas songs with
synthesised music, highlighted lyrics and a free choice of verses. Used on a TV and on iPhone.

- Live: https://mic4mac.github.io/julesange/
- Repo: https://github.com/mic4mac/julesange (**public**), branch `main`, served by GitHub Pages
- User-facing text and commit messages are in Danish. Reply to the user in the language they write.

## Structure

Everything is in `index.html`: no build step, no dependencies except Google Fonts (with fallbacks).

| Block | Contents |
|---|---|
| `<script id="songdata">` | `SONGS`: lyrics, melody, chords, tempo |
| `<script id="engine">` | Pure logic, no DOM: `parseLine`, `syllables`, `tune`, `build` |
| last `<script>` | UI, Web Audio playback, scrolling, saved settings (`localStorage`, prefix `jul.`) |

`build(song, verseIndexes)` returns the whole timeline in seconds at 100% tempo. Playback,
highlighting and the displayed times all come from it.

## Song format

- `m`: one string per lyric line, in ABC-like notation. Length 1 is a quarter note.
  `(A B)` is several notes on one syllable; `"D7"` is a chord.
- `v`: verses separated by a blank line. Each verse needs as many lines as `m`.
- Lyrics are split into syllables automatically. `-` forces a split (`træ-ets`);
  `_` holds a syllable one note longer.
- Every line must have as many syllables as note slots. Run the check below.
- Supported keys are those in `KEYS` (C, G, D, F, Bb). `rounds` repeats a single verse.
- The one-beat pickup is hardcoded by song id in `tune()` (`kimernu`, `barn`);
  a new song with a pickup must be added there.

## Check after every edit

Save this outside the repo as `check.js` and run `node check.js index.html`. It must end with
`syntax ok` and show no `LINJEFEJL` or indented mismatch lines.

```js
const h=require('fs').readFileSync(process.argv[2],'utf8');
const g=id=>h.split(`<script id="${id}">`)[1].split('</script>')[0];
const {SONGS,build,tune,versesOf,lineSyl}=new Function(g('songdata')+g('engine')+';return{SONGS,build,tune,versesOf,lineSyl}')();
for(const s of SONGS){const T=tune(s),V=versesOf(s),b=build(s,V.map((_,i)=>i));
 const ps=b.ev.filter(e=>e.k=='mel').map(e=>e.p);
 console.log(s.id,'vers',V.length,'len',T.len,'barrest',(T.len%s.bar).toFixed(2),'pickup',T.pickup,'range',Math.min(...ps),Math.max(...ps),'dur',Math.round(b.end)+'s', V.some(v=>v.length!=T.lines.length)?'LINJEFEJL '+V.map(v=>v.length)+'/'+T.lines.length:'');
 b.lines.filter(l=>l.bad).forEach(l=>console.log('   ',l.bad,l.txt,'|',l.syl.map(x=>x.x).join('·')));}
h.match(/<script>[\s\S]*?<\/script>/g).forEach(x=>new Function(x.slice(8,-9)));console.log('syntax ok');

```

Then try playback in a browser, including a phone-sized portrait and landscape view.

## Decisions to keep

- No programme or queue: the user just picks a song and verses.
- Times are shown per song and verse, plus time remaining, so verses can be skipped.
- Tempo and key controls stay visible in iPhone landscape (`@media(max-height:480px)`).
- Page zoom is deliberately disabled; accidental zooming got in the way of tapping.
- Avoid regex lookbehind and `.at()`: they were removed for older iOS Safari.
  Keep the `#nojs` message for previews that do not run scripts.
- Instrumental only; there is no singing voice.
- "Julefred" by Mumle was added as a link and then removed at the user's request.
- Use public-domain or traditional songs only, since the site is public. Sources so far:
  Danish Wikisource and John Chambers' ABC files.

## Publishing

Pushing to `main` publishes the site, usually within a couple of minutes. Confirm that the live
page matches the local file. Do not put personal details in the repo.

## Not verified

A real iPhone, Apple TV mirroring and a TV's own browser have not been tested by an agent.
Apple TV has no browser: use screen mirroring (AirPlay), the TV's browser, or HDMI.
