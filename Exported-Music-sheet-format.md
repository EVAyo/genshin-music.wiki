The app uses two custom music sheet formats, they are meant to be easy to add features to and produce a small file. They are two different formats, one for recorded songs and the other for composed songs. They are not meant to be human readable.

<b>WATCHOUT</b>: The song is inside of an array because the format allows for multiple songs to be in the same file, previously this wasn't the case, so make sure that you check if the object is an array, if it is, then get the songs inside of it. 
## General types
> Those are types that are used by both formats
```ts
//For Genshin (sky instruments will be defaulted to the Lyre when imported in genshin)
type InstrumentName = "Lyre" | "Zither" | "Old-Zither" | "DunDun" 
//For Sky
type InstrumentName = | "Piano" | "Contrabass" | "Guitar" | "Harp" | "Horn" | "Trumpet" | "Pipa" | "WinterPiano" | "Xylophone" | "Flute" | "Panflute" | "Ocarina" | "HandPan" | "Kalimba" | "ToyUkulele" | "Drum" | "Bells"
type Pitch = "C" | "Db" | "D" | "Eb" | "E" | "F" | "Gb" | "G" | "Ab" | "A" | "Bb" | "B"
```
<b> WATCHOUT:</b> The index of the note is relative to the position of the note in the keyboard, goes from top left to bottom right, this works fine in sky but doesn't in genshin, for that, use this conversion array to go from index notes to actual genshin notes:
```js
[6, 5, 4, 3, 2, 1, 0, 13, 12, 11, 10, 9, 8, 7, 20, 19, 18, 17, 16, 15, 14]
```

## Composed song
> Note that the songs will then be converted into the "Imported Music sheet format" once it's loaded in the song
```ts
//Those are the layers of a note, reading from left to right, 1 = layer is selected, 0 = layer is not seleted, like binary flags
type CombinedLayer = "0000" | "0001" | "0010" | "0011" | "0100" | "0101" | "0110" | "0111" |
                     "1000" | "1001" | "1010" | "1011" | "1100" | "1101" | "1110" | "1111"

//A note inside of a column
type SerializedNote = [index: number, layer: CombinedLayer]

//A column, basically a beat of the song
type SerializedColumn = [tempoChanger: number, notes: SerializedNote[]]

//The whole song
interface SerializedComposedSong {
    name: string
    data: {
        isComposed: boolean        //If the song was composed but isn't in the composed format
        isComposedVersion: boolean //If the song is in the composed format
        appName: "Sky" | "Genshin" //Sky can't import Genshin songs. Genshin can import Sky songs
    }
    bpm: number                  //bpm of the song
    pitch: Pitch                 //The pitch of the song
    instruments: [InstrumentName,InstrumentName,InstrumentName,InstrumentName]
    breakpoints: number[]        //Numbers which indicate highlighted columns
    columns: SerializedColumn[]  //They indicate one beat, they contain the tempo changer and the notes
}
```
An example of a column is:
```ts
[1,[[2,"1100"],[1,"0001"]]]
```
You can view an example composed song [here](https://github.com/Specy/genshin-music/blob/dev/docs/assets/Example_Composed-Wintergatan-TOWRPN.skysheet.json)

## Recorded song
```ts
type LayerIndex = 0 | 1 | 2 | 3 //MIGHT CHANGE TO 1 | 2 | 3 | 4
type RecordedNote = [index:number, time:number, layer: LayerIndex]
interface RecordedSong{
    name: string 
    data: {
        isComposed: boolean        //If the song was composed but isn't in the composed format
        isComposedVersion: boolean //If the song is in the composed format
        appName: "Sky" | "Genshin" //Sky can't import Genshin songs. Genshin can import Sky songs
    }
    bpm: number
    pitch: PitchesType
    version: number,
    notes: RecordedNote[]
}
```
You can view an example recorded song [here](https://github.com/Specy/genshin-music/blob/dev/docs/assets/Example_Recorded-Tetris.skysheet.json)