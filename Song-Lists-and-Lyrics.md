Below are recipes for downloading various types of text and links from different sites. Paste the options in each section into your `wordfab.conf` configuration file, update the URLs for the specifics of what you are trying to parse and run `wordfab`.

## [SongLyrics](http://songlyrics.com)

### To get list of URLS of songs by an artist

It is recommended that you alphabetize the list to look for duplicates or similar titles. For instance, often the same song will appear both in its studio and live versions with essentially the same lyrics. There is no reason to grab the text from both. You can use this list of URLs to get all the lyrics by an artist using the `urllist filename.txt` option [below](#to-get-song-lyrics)
```
webpage http://www.songlyrics.com/[artist]-lyrics/
htmlparse class=tracklist
webextract links
alphabetize
```

### To get list of songs
```
webpage http://www.songlyrics.com/[artist]-lyrics/
htmlparse class=tracklist
webextract text
strip
dedupe
alphabetize
case upper
```

### To get song lyrics
```
webpage http://www.songlyrics.com/[artist]/[song-name]-lyrics/
htmlparse id=songLyricsDiv
webextract text
convert " "
strip
dedupe
alphabetize
case upper
```