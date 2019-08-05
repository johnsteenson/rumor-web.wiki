# Tileset JSON

Because the structure of a tileset JSON is very interlinked and fragile, unlike with what I did in my previous C++ program, I am not allowing the structure to be modified.  Rather, the
structure will be generated with a template type.  Images will conform to a template.  The first one I'll make is similar to how RPGMaker 2000 does it, but people can generate their own
template types.

However, in Rumor, the only thing that can be modified is the tile properties (whether it is passable or not).  The template type and the starting index of the visible tiles cannot be
modified in Rumor.

A tileset is composed of a section.
A section has a list of tiles.
Each tile contains an array corresponding to an index.
Each tile has a tile type, and a value or an array of values

## Sample

```json
{
  "name": "Tileset Test",
  "imageFile": "darkchurch.png",

  "tilesPerRow": 13,

  "tileSize": {
    "w": 16,
    "h": 16
  },

  "tiles": [
    {
      "type": 0,
      "tile": [0]
    },
    {
      "type": 1,
      "tile": [1, 2, 3, 13, 14, 15, 27, 28, 29]
    },
    {
      "type": 1,
      "tile": [4, 5, 6, 17, 18, 19, 30, 31, 32]
    },
    {
      "type": 1,
      "tile": [10, 11, 12, 23, 24, 25, 36, 37, 38]
    },
    {
      "type": 1,
      "tile": [52, 53, 54, 65, 66, 67, 78, 79, 80]
    }
    
  ]
}

```


## Sections

A tileset can have individual sections.  Each section refers to a tile image (a raw image file for tile data).
A section will refer to a layer on the map.

When the tileset is loaded, the indices for each section will start at 1000.  Below that are tiles configured for
raw tiles (which are necessary for autotiles).

0 - Blank tile.  Do not draw.  Automatically created by Rumor when loaded.

# Template Tile
The template tiles are what the user draws on the map.  The templateMap is converted to the visibleMap while drawing, and the user can optionally draw directly to the
visibleMap where necessary without triggering a template re-render.

Each template tile has the type:

* **type** - Type of template tile.
* **passage** - Passage type.
* **animLength** - length of animation if tile is a set of frames that are to be animated.
* **prop** - A bitflag set of bytes that determine the properties of the tile.
  - Bit 1 - Is tile blocked N
  - Bit 2 - Is tile blocked E
  - Bit 3 - Is tile blocked W
  - Bit 4 - Is tile blocked S
  - Bit 5 - Is tile drawn over
* **tile** - Tile data.  Corresponds to the visible tile data index.

These are the valid **template types**:
* **SINGLE** - 0 - Tile is copied to visible layer as is.
* **RECTANGULAR** - 1 - Tile is copied to visible layer in rectangular fashion.  Tiles are automatically laid out to show a complete rectangle.  Used for walls, carpets, any rectangular pattern that is composed of edge tiles.  Index 0 is used for display in palette.  Index 1 and 2 are converted into corner tiles.  Index 3-11 are used for the rectangle itself where all the edges are on the outside.
* **WATER** - 2 - Tile is drawn in water fashion similar to RM2K.
* **DEEP_WATER** - 3 - Tile is drawn in deep water fashion similar to RM2K.

These are the valid **passage types**:
* **COPY** - 0 - Props are directly copied to the corresponding tiles.
* **WALL** - 1 - Top tiles (which will draw at the bottom of the screen) will be passable and over the player.  The rest are impassable.

## Single Template Tile
A single template tile is copied to the visible layer.  A single template tile only needs a single tile to correspond with it.

## Rectangular Template Tile
A rectangular template tile will generate tiles on the visible layer which will make sure the the area the tile is drawn on is rectangularly enclosed.  These are the tiles the rectangular template will generate, based on this template grid:

|  1 |  2 |  3 |
|  4 |  5 |  6 |
|  7 |  8 |  9 |
| 10 | 11 | 12 |

This will generate these tiles (with index 0 being the value of 1)
1. 4
2. 5
3. 6
4. 7
5. 8
6. 9
7. 10
8. 11
9. 12
10. 3 (SE) over 4
11. 3 (SW) over 5
12. 3 (SE) over 5
13. 3 (SW_SE) over 5
14. 3 (SW) over 6
15. 3 (NE) over 7
16. 3 (SE) over 7
17. 3 (NE_SE) over 7
18. 3 (NW) over 8
19. 3 (NE) over 8
20. 3 (SW) over 8
21. 3 (SE) over 8
22. 3 (NW_NE) over 8
23. 3 (NW_SW) over 8
24. 3 (NW_SE) over 8
25. 3 (NE_SW) over 8
26. 3 (NE_SE) over 8
27. 3 (SE_SW) over 8
28. 3 (NW_NE_SW) over 8
29. 3 (NW_NE_SE) over 8
30. 3 (NW_SW_SE) over 8
31. 3 (NE_SW_SE) over 8
32. 3 (NW_NE_SW_SE) over 8
33. 5 (NW_NE) over 11 (SW_SE)
34. 7 (NW_SW) over 9 (NE_SE)

## Water Template Tiles

Here we go!

|  1 |  2 |  3 |
|  4 |  5 |  6 |
|  7 |  8 |  9 |
| 10 | 11 | 12 |
| 13 | 14 | 15 |
| 16 | 17 | 18 |

This will generate these tiles (with index 0 being the value of 1 for display purposes in palette).
The generate tiles are animated and the sequence will be listed out.

(TODO: animation sequences later)

Tile zero is all shores 1-2-3.

1. Vertical Shores. 4-5-6
2. Horizontal Shores.  7-8-9
3. Water.  13-14-15
4. Deep Waters (All). 16-17-18
5. North Shore. 7-8-9 (NW NE) over 13-14-15 (SW SE)
6. North Shore. 7-8-9 (NW NE) over 10-11-12 (SW SE)
7. North Shore. 7-8-9 (NW NE) over 16-17-18 (SW SE)
8. North Shore. 7-8-9 (NW NE) over 13-14-15 (SW) over 10-11-12 (SE)
9. North Shore. 7-8-9 (NW NE) over 13-14-15 (SW) over 16-17-18 (SE)
10. North Shore. 7-8-9 (NW NE) over 10-11-12 (SW) over 13-14-15 (SE)
11. North Shore. 7-8-9 (NW NE) over 10-11-12 (SW) over 16-17-18 (SE)
12. North Shore. 7-8-9 (NW NE) over 16-17-18 (SW) over 10-11-12 (SE)
13. North Shore. 7-8-9 (NW NE) over 16-17-18 (SW) over 13-14-15 (SE)
14. South Shore. 7-8-9 (SW SE) over 13-14-15 (NW NE)
15. South Shore. 7-8-9 (SW SE) over 10-11-12 (NW NE)
16. South Shore. 7-8-9 (SW SE) over 16-17-18 (NW NE)
17. South Shore. 7-8-9 (SW SE) over 13-14-15 (NW) over 10-11-12 (NE)
18. South Shore. 7-8-9 (SW SE) over 13-14-15 (NW) over 16-17-18 (NE)
19. South Shore. 7-8-9 (SW SE) over 10-11-12 (NW) over 13-14-15 (NE)
20. South Shore. 7-8-9 (SW SE) over 10-11-12 (NW) over 16-17-18 (NE)
21. South Shore. 7-8-9 (SW SE) over 16-17-18 (NW) over 10-11-12 (NE)
22. South Shore. 7-8-9 (SW SE) over 16-17-18 (NW) over 13-14-15 (NE)
23. West Shore. 4-5-6 (NW SW) over 13-14-15 (NE SE)
24. West Shore. 4-5-6 (NW SW) over 10-11-12 (NE SE)
25. West Shore. 4-5-6 (NW SW) over 13-14-15 (NE) over 10-11-12 (NE)
26. West Shore. 4-5-6 (NW SW) over 13-14-15 (NE) over 16-17-18 (NE)
27. West Shore. 4-5-6 (NW SW) over 10-11-12 (NE) over 13-14-15 (NE)
28. West Shore. 4-5-6 (NW SW) over 10-11-12 (NE) over 16-17-18 (NE)
29. West Shore. 4-5-6 (NW SW) over 16-17-18 (NE) over 10-11-12 (NE)
30. West Shore. 4-5-6 (NW SW) over 16-17-18 (NE) over 13-14-15 (NE)
31. East Shore. 4-5-6 (NE SE) over 13-14-15 (NW SW)
32. East Shore. 4-5-6 (NE SE) over 10-11-12 (NW SW)
33. East Shore. 4-5-6 (NE SE) over 16-17-18 (NW SW)
34. East Shore. 4-5-6 (NE SE) over 13-14-15 (NW) over 10-11-12 (SW)
35. East Shore. 4-5-6 (NE SE) over 13-14-15 (NW) over 16-17-18 (SW)
36. East Shore. 4-5-6 (NE SE) over 10-11-12 (NW) over 13-14-15 (SW)
37. East Shore. 4-5-6 (NE SE) over 10-11-12 (NW) over 16-17-18 (SW)
38. East Shore. 4-5-6 (NE SE) over 16-17-18 (NW) over 10-11-12 (SW)
39. East Shore. 4-5-6 (NE SE) over 16-17-18 (NW) over 13-14-15 (SW)
40. NW Shore. 1-2-3 (NW) over 4-5-6 (SW) over 7-8-9 (NE) over 13-14-15 (SE)
41. NW Shore. 1-2-3 (NW) over 4-5-6 (SW) over 7-8-9 (NE) over 10-11-12 (SE)
42. NE Shore. 1-2-3 (NE) over 4-5-6 (SE) over 7-8-9 (NW) over 13-14-15 (SW)
43. NE Shore. 1-2-3 (NE) over 4-5-6 (SE) over 7-8-9 (NW) over 10-11-12 (SW)
44. SW Shore. 1-2-3 (SW) over 4-5-6 (NW) over 7-8-9 (SE) over 13-14-15 (NE)
45. SW Shore. 1-2-3 (SW) over 4-5-6 (NW) over 7-8-9 (SE) over 10-11-12 (NE)
46. SE Shore. 1-2-3 (SE) over 4-5-6 (NE) over 7-8-9 (SW) over 13-14-15 (NW)
47. SE Shore. 1-2-3 (SE) over 4-5-6 (NE) over 7-8-9 (SW) over 10-11-12 (NW)
48. NWE Shore. 1-2-3 (NW NE) over 4-5-6 (SW SE)
49. SWE Shore. 1-2-3 (SW SE) over 4-5-6 (NW NE)
51. NWS Shore. 1-2-3 (NW SW) over 7-8-9 (NE SE)
52. NES Shore. 1-2-3 (NE SE) over 7-8-9 (NW SE)
53. Corner Shores. 10-11-12 (NW) over 13-14-15 (NE SW SE)
54. Corner Shores. 10-11-12 (NE) over 13-14-15 (NW SW SE)
55. Corner Shores. 10-11-12 (SW) over 13-14-15 (NW NE SE)
56. Corner Shores. 10-11-12 (SE) over 13-14-15 (NW NE SW)
57. Deep Water Corners (NW). 16-17-19 (NW) over 13-14-15 (NE SW SE)
58. Deep Water Corners (NE). 16-17-19 (NE) over 13-14-15 (NW SW SE)
59. Deep Water Corners (SW). 16-17-19 (SW) over 13-14-15 (NW NE SE)
60. Deep Water Corners (SE). 16-17-19 (SE) over 13-14-15 (NW NE SW)
61. Deep Water Corners North. 16-17-19 (NW NE) over 13-14-15 (SW SE)
62. Deep Water Corners South. 16-17-19 (SW SE) over 13-14-15 (NW NE)
63. Deep Water Corners West. 16-17-19 (NW SW) over 13-14-15 (NE SE)
64. Deep Water Corners East. 16-17-19 (NE SE) over 13-14-15 (NW SW)


## Deep Water Tiles

| 1 | 2 | 3 |
| 4 | 5 | 6 |

This will deviate from RM2K, and will not automatically draw shores.  This could potentially
change in the future.

This will generate these tiles (with index 0 being the value of 1 for display purposes in palette).
The generate tiles are animated and the sequence will be listed out.

First tile is Deep Water (1-2-3)

This will stay that way for the moment since deep water is not a priority.

# Tile
Each section has a list of tiles.   Each tile has these fields:
* **type** - A tile type.  These represent the tiles on the visible layer that is drawn to the user.
* **tile** - A single integer or an array corresponding to the tiles position in the tile image
* **quarters** - Integer with sequence of bits (up to 4) to determine quarters to draw in tile sequence.  Each value corresponds to:
  - 0000 - 0 - Draw no quarters
  - 1000 - 8 - Draw NW quarter 0x8
  - 0100 - 4 - Draw NE quarter 0x4
  - 0010 - 2 - Draw SW quarter 0x2
  - 0001 - 1 - Draw SW quarter 0x1
  - 1100 - 12 - Draw NW,NE quarter
  - 1010 - 10 Draw NW,SW quarter
  - 1001 - 9 - Draw NW,SE quarter
  - 0110 - 6 - Draw NE,SW quarter
  - 0101 - 5 - Draw NE,SE quarter
  - 0011 - 3 - Draw SW,SE quarter
  - 1110 - 14 - Draw NW,NE,SW
  - 1101 - 13 - Draw NW,NE,SE
  - 0111 - 7 - Draw NE,SW,SE
  - 1111 - 15 - Draw all

  - 
* **prop** - A bitflag set of bytes that determined the properties of the tile
  - Bit 1 - Is tile blocked N
  - Bit 2 - Is tile blocked E
  - Bit 3 - Is tile blocked W
  - Bit 4 - Is tile blocked S
  - Bit 5 - Is tile drawn over

These are the valid **tile types**:
* **EMPTY** - 0 - Tile is not drawn at all.  Every tile at index 0 should be an EMPTY tile.
* **SINGLE** - 1 - A single raw tile.  Tile is a single number.  That value is what is drawn.  Most commonly used.
* **SINGLE_ANIM** - 2 - A singular tile which has animation frames from 0 to n.
* **QUARTERS** - 3 - Draw sequence of tiles in quarters
* **QUARTERS_ANIM** - 4 - Draw sequence of tiles in quaters.  Animated.

Below will be gotten rid of shortly.
* **SUB_NW** - 3 - Draws NW subtile of tile 0 over tile 1
* **SUB_NE** - 4 - Draws NE subtile of tile 0 over tile 1
* **SUB_SW** - 5 - Draws NE subtile of tile 0 over tile 1
* **SUB_SE** - 6 - Draws NE subtile of tile 0 over tile 1
* **SUB_NW_NE** - 7 - Draws NW, NE subtile of tile 0 over tile 1
* **SUB_NW_SW** - 8 - Draws NW, SW subtile of tile 0 over tile 1
* **SUB_NW_SE** - 9 - Draws NW, SE subtile of tile 0 over tile 1
* **SUB_NE_SW** - 10 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_NE_SE** - 11 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_SE_SW** - 12 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_NW_NE_SW** - 13 - Draws NW, NE, SW subtile of 0 over tile 1
* **SUB_NW_NE_SE** - 14 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NW_SW_SE** - 15 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NE_SW_SE** - 16 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NW_NE_SW_SE** - 17 - Draws all subtiles of 0 over tile 1
* **3SUB_N**

* **SUB_NW_ANIM** - 18 - Draws NW subtile of tile 0 over tile 1
* **SUB_NE_ANIM** - 19 - Draws NE subtile of tile 0 over tile 1
* **SUB_SW_ANIM** - 20 - Draws NE subtile of tile 0 over tile 1
* **SUB_SE_ANIM** - 21 - Draws NE subtile of tile 0 over tile 1
* **SUB_NW_NE_ANIM** - 22 - Draws NW, NE subtile of tile 0 over tile 1
* **SUB_NW_SW_ANIM** - 23 - Draws NW, SW subtile of tile 0 over tile 1
* **SUB_NW_SE_ANIM** - 24 - Draws NW, SE subtile of tile 0 over tile 1
* **SUB_NE_SW_ANIM** - 25 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_NE_SE_ANIM** - 26 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_SE_SW_ANIM** - 27 - Draws NE, NW subtile of tile 0 over tile 1
* **SUB_NW_NE_SW_ANIM** - 28 - Draws NW, NE, SW subtile of 0 over tile 1
* **SUB_NW_NE_SE_ANIM** - 29 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NW_SW_SE_ANIM** - 30 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NE_SW_SE_ANIM** - 31 - Draws NW, NE, SE subtile of 0 over tile 1
* **SUB_NW_NE_SW_SE_ANIM** - 32 - Draws all subtiles of 0 over tile 1

* **TOP_BOTTOM** - 33
* **TOP_BOTTOM_ANIM** - 34
* **LEFT_RIGHT** - 35
* **LEFT_RIGHT_ANIM** - 36

When doing the tile render, minimize comparisons.  For every if condition eliminated, you are saving about 336 comparisons
per draw.


