# Star Wars: Dark Forces - File formats

## Containers (.GOB)

Header

| Value             | Size       | Type               |
|-------------------|------------|--------------------|
| GOB\x0a           | 4 bytes    | String             |
| Directory offset  | 4 bytes    | Unsigned Int 32    |

Directory Header

| Value             | Size       | Type               |
|-------------------|------------|--------------------|
| Directory count   | 4 bytes    | Unsigned Int 32    |

Directory Entry

| Value             | Size       | Type               |
|-------------------|------------|--------------------|
| Entry offset      | 4 bytes    | Unsigned Int 32    |
| Entry size        | 4 bytes    | Unsigned Int 32    |
| Entry name        | 13 bytes   | String             |

## Levels (JEDI.LVL)

## Configuration (JEDI.CFG)

## Cutscenes (CUTSCENE.LST)

## Cutscene/Menu (.LFD)

## Translation (.MSG)

## Level Geometry (.LEV)

## Level Scripting (.INF)

## Level Goals (.GOL)

## Level Objects (.O)

## 3D Objects (.3DO)

## 3D Animations (.VUE)

## Color Maps (.CMP)

## Palettes (.PAL)

## Textures (.BM)

## Sprites (.WAX)

## Frames (.FME)

## Musics (.GMD)

## Sounds (.VOC)

