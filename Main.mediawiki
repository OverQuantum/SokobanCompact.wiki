== SokobanCompact ==

Open source logical game of the Sokoban type for Windows Mobile 6 and compatibles.

Game objective is to move boxes to designated locations, boxes can only be pushed and only one at a time.
(see also http://en.wikipedia.org/wiki/Sokoban)

Features of SokobanCompact:
* Convenient control by stylus/touchscreen - move around a level by 1 click, pushing boxes by 2 clicks
* Control by buttons is also available
* Zoom and scroll - you can solve large levels with normal zoom
* Autozoom only for useful squares of level
* Unlimited undo and redo
* Saving and loading positions
* Animated moving around a level and playing of solutions (can be disabled)
* Indication of deadlock squares - where boxes should not be pushed (otherwise box can not be pushed to any goal)
* Game deadlock indication (i.e. level can not be solved from current position)
* Position statistics - moves, pushes, box changes e.t.c
* Counting solved levels and autosave of solutions
* New levels can be added - game contains 31 levelsets (totally about 1800 levels), new levelsets can be loaded in future (supported text format)
* New skins can be added - supported skins in bmp format and skin sets
* Supported levels with unequal number of boxes and goals

<img src="http://img90.imageshack.us/img90/2467/soko1classiclev1.png" title="Classic, level 1">&nbsp;<img src="http://img832.imageshack.us/img832/4031/soko2dnylev1inprogress.png" title="Dimitri n Yorick, level 1 in progress">&nbsp;<img src="http://img713.imageshack.us/img713/8990/soko3kurtanlev2almostfi.png" title="Kurtan, level 2 almost finished">&nbsp;<img src="http://img844.imageshack.us/img844/7664/soko5unequallev5bmt.png" title="Unequal boxes and goals">&nbsp;<img src="http://img716.imageshack.us/img716/9610/soko4sasq6lev48fullscre.png" title="Sasquatch IV, level 48, zoom, landscape orientation, fullscreen">

Can be considered as disadvantages:
* No installer, zip-archive should be manually unpacked and loaded into device
* Deadlock calculation may be rather slow for large levels (ex. Sasquatch6, level 50 - 35x35 squares)
* Designed mostly for QVGA (240x320), but works on other screen resolutions

Requirements:
* Windows Mobile 6.0 or compatible (not tested, but may work on Windows Mobile 5.0)
* .NET Compact Framework 2.0
Also works on PC (Windows XP and so on), but graphics is affected

License: GPV v3

Binary releases, including previous versions, are available in <a href="https://docs.google.com/folder/d/0B8R4C9FvY8pXYTNiNmVjMWUtZjJjYS00YWU2LTk5MDItMTE0ZDk3MDdlNTUy/edit">google.docs</a> 

Discussion (on Russian):
* On 3PPC.NET forum : http://3ppc.net/forum/showthread.php?t=12074
* On 4PDA.ru forum : http://4pda.ru/forum/index.php?showtopic=111823

SokobanCompact <a href="http://overquantum.livejournal.com/tag/sokobancompact">in my blog</a>

Know analogues for Windows Mobile:
* SokoSave (no manual zoom, no deadlocks)
* PocketSokoban (not free, autopushing for limited distances)
* Resco Sokoban (no stylus controls)

Scientific complexity of Sokoban:

The problem of solving Sokoban puzzles has been proven to be NP-hard and PSPACE-complete.
(see also http://en.wikipedia.org/wiki/Sokoban#Scientific_research_on_Sokoban )

--

Sokoban Copyright © 1982 by THINKING RABBIT Inc. JAPAN.

Levelset copyrights belong to their respective owners.
See copyright info for levels and levelsets.

Background images are from www.colourlovers.com
used under Attribution-Noncommercial-Share Alike Creative Commons License.