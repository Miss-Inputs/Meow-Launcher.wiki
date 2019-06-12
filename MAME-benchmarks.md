This should help with using the skipped_source_files argument, I guess. I think that was the idea of me doing this in the first place.

Generated using this: https://gist.github.com/Zowayix/95f83946c5170d0c8f2359e74c9d3dab

The games here are selected to test every possible arcade system in the most practical and demanding way possible; so if some arcade system has multiple games but one has a long boot process and one doesn't, we go with the second one; or if a game has more action or 3D rendering going on in the attract mode, it would be more demanding to benchmark and so we go with that one. We also go with games that work over games that don't or are imperfect, and games that work imperfectly over games that don't work at all, and parent sets over child sets (unless the parent sets don't work as well). Well, sometimes I just benchmark what I feel like, or what I have.

Note that the "Is arcade" column is just a quick check that the machine has coin slots (because I don't want to fill that out manually), so it may be inaccurate. The names of the arcade systems might also be inaccurate, I just get the info from places.

All tests are from MAME 0.210, which is self-compiled with these parameters:  
`make NOWERROR='1' OPTIMIZE='3' TOOLS='1' ARCHOPTS='-flifetime-dse=1 -mtune=native -march=native -fomit-frame-pointer' -j2`  
(I don't even know if this is a good way to compile for optimized performance but it seemed like a good idea at the time, and now I'd better keep it that way so the benchmarks stay consistent)

This probably could be used to compare MAME versions, but I probably won't do that, because I like to change around the benchmark script all the time.

System A (ASUS ROG Strix H370-F):  
CPU - Intel i3-8100 @ 3.6 GHz  
OS - Ubuntu MATE 19.04  
RAM - 8GB (2x4GB) DDR4 @ 2400 MHz  
Graphics - RX 570  

System B (System76 Gazelle Professional):  
CPU - Intel i7-3720QM @ 3.6 GHz  
OS - Antergos Linux + Xfce  
RAM - 16GB (2x8GB) DDR3 @ 1600 MHz  
Graphics - Intel Ivy Bridge Mobile  

| System | Source file | Is arcade | Machine name | Machine fullname | Machine overall status | Machine emulation status | System A | System B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1945k III Hardware | 1945kiii.cpp | True | 1945kiii | 1945k III (newer, OPCX2 PCB) | good | good | 1430.1966666666667 | 728.3133333333333 |
| Acclaim PSX | zn.cpp | True | jdredd | Judge Dredd (Rev C Dec. 17 1997) | imperfect | good | 454.02 | 232.36 |
| Arcadia System | arsystems.cpp | True | ar_rdwr | RoadWars (Arcadia, V 2.3) | good | good | 637.9766666666667 | 330.91 |
| Aristocrat MK4 | aristmk4.cpp | True | 3bagflvt | 3 Bags Full (5VXFC790, Victoria) | good | good | 1065.4166666666665 | 626.8566666666667 |
| Aristocrat MK5 | aristmk5.cpp | True | chickna5 | Chicken (0100351V, NSW/ACT) | imperfect | good | 428.9 | 252.82999999999998 |
| Arkanoid Hardware | arkanoid.cpp | True | arkanoid | Arkanoid (World, older) | good | good | 5321.09 | 2782.8033333333333 |
| Armed Formation Hardware | armedf.cpp | True | armedf | Armed Formation | good | good | 2136.2633333333333 | 1210.8433333333332 |
| Art & Magic Hardware | artmagic.cpp | True | cheesech | Cheese Chase | good | good | 1280.1533333333334 | 812.7866666666666 |
| Asteroids Hardware | asteroid.cpp | True | asteroid | Asteroids (rev 4) | good | good | 2667.7066666666665 | 1529.2966666666666 |
| Astrocade | astrocde.cpp | True | robby | The Adventures of Robby Roto! | good | good | 2530.673333333333 | 1467.3266666666666 |
| Atari 8-bit computers | atari400.cpp | False | xegs | Atari XE Game System | imperfect | good | 1568.5866666666666 | 996.54 |
| Atari CoJag | jaguar.cpp | True | area51 | Area 51 (R3000) | good | good | 619.7666666666667 | 319.7866666666667 |
| Atari Denver | vegas.cpp | True | sf2049 | San Francisco Rush 2049 | good | good | 127.75 | 64.19666666666667 |
| Atari Flagstaff | seattle.cpp | True | sfrush | San Francisco Rush (boot rom L 1.0) | good | good | 205.25666666666666 | 96.29333333333334 |
| Atari G1 | atarig1.cpp | True | hydra | Hydra | good | good | 1386.2166666666667 | 776.75 |
| Atari G42 | atarig42.cpp | True | guardian | Guardians of the 'Hood | good | good | 1138.2866666666666 | 660.3633333333333 |
| Atari GT | atarigt.cpp | True | primrage | Primal Rage (version 2.3) | preliminary | good | 545.3266666666667 | 297.52666666666664 |
| Atari GX2 | atarigx2.cpp | True | motofren | Moto Frenzy | good | good | 940.6466666666666 | 555.8333333333334 |
| Atari Phoenix | seattle.cpp | True | wg3dh | Wayne Gretzky's 3D Hockey | good | good | 448.82 | 200.10333333333332 |
| Atari System 1 | atarisy1.cpp | True | indytemp | Indiana Jones and the Temple of Doom (set 1) | good | good | 1263.07 | 770.9399999999999 |
| Atari System 2 | atarisy2.cpp | True | 720 | 720 Degrees (rev 4) | good | good | 949.73 | 531.08 |
| Atari System 4 | atarisy4.cpp | False | airrace | Air Race (prototype) | imperfect | good | 941.1233333333333 | 544.5133333333333 |
| Atari Vegas | vegas.cpp | True | gauntleg | Gauntlet Legends (version 1.6) | good | good | 260.56 | 129.25666666666666 |
| ATILLA Video System | policetr.cpp | True | policetr10 | Police Trainer (Rev 1.0) | good | good | 172.44 | 88.90333333333334 |
| Atlus PSX | zn.cpp | True | hvnsgate | Heaven's Gate | imperfect | good | 385.3666666666667 | 200.68 |
| Atomiswave | naomi.cpp | True | dolphin | Dolphin Blue | preliminary | preliminary | 53.96666666666667 | 31.136666666666667 |
| Backfire! Hardware | backfire.cpp | True | backfire | Backfire! (Japan, set 1) | good | good | 1220.5666666666666 | 634.7233333333334 |
| Badlands Hardware | badlands.cpp | True | badlands | Bad Lands | good | good | 1785.9633333333334 | 1050.8233333333333 |
| Bally/Sente SAC-1 | balsente.cpp | True | nstocker | Night Stocker (10/6/86) | good | good | 553.1933333333333 | 360.62666666666667 |
| Battle Rangers Hardware | battlera.cpp | True | battlera | Battle Rangers (World) | imperfect | good | 290.77000000000004 | 227.43 |
| Battletoads Hardware | btoads.cpp | True | btoads | Battletoads | good | good | 660.1899999999999 | 330.6333333333333 |
| Beathead Hardware | beathead.cpp | True | beathead | BeatHead (prototype) | good | good | 608.9 | 342.43666666666667 |
| Bell-Fruit/ATD RasterSpeed | rastersp.cpp | True | rotr | Rise of the Robots (prototype) | good | good | 143.57 | 74.62 |
| Bemani DJ Main | djmain.cpp | True | bm1stmix | beatmania (ver JA-B) | good | good | 2240.383333333333 | 1146.2166666666667 |
| Billiard Academy Real Break Hardware | realbrk.cpp | True | realbrk | Billiard Academy Real Break (Europe) | imperfect | good | 2184.476666666667 | 1114.75 |
| Bishi Bashi Champ Hardware | bishi.cpp | True | bishi | Bishi Bashi Championship Mini Game Senshuken (ver JAA, 3 Players) | imperfect | good | 1851.7066666666667 | 1227.8933333333334 |
| Brezzasoft Crystal System | crystal.cpp | True | topbladv | Top Blade V | good | good | 514.7133333333334 | 288.17 |
| BurgerTime Hardware | btime.cpp | True | btime | Burger Time (Data East set 1) | good | good | 3175.5566666666664 | 1840.58 |
| Capcom ZN1 | zn.cpp | True | sfex | Street Fighter EX (Euro 961219) | imperfect | good | 394.4533333333333 | 177.62333333333333 |
| Capcom ZN2 | zn.cpp | True | techromn | Tech Romancer (Euro 980914) | imperfect | good | 284.4266666666667 | 148.99333333333334 |
| Cave 68K Hardware | cave.cpp | True | donpachi | DonPachi (US) | good | good | 1798.8933333333332 | 961.5766666666667 |
| Cave CV1000B | cv1k.cpp | True | mushitam | Puzzle! Mushihime-Tama (2005/09/09.MASTER VER) | imperfect | good | 1498.7966666666666 | 714.9166666666667 |
| Cave CV1000D | cv1k.cpp | True | akatana | Akai Katana (2010/ 8/13 MASTER VER.) | imperfect | good | 899.1766666666666 | 447.65 |
| Caveman Ninja Hardware | cninja.cpp | True | cninja | Caveman Ninja (World ver 4) | imperfect | good | 1343.1233333333332 | 735.89 |
| Cedar Magnet System | cedar_magnet.cpp | True | mag_exzi | Exzisus (EX 1.0, Magnet System) | imperfect | good | 577.17 | 399.89 |
| Centipede Hardware | centiped.cpp | True | centiped | Centipede (revision 4) | good | good | 2360.3 | 1452.31 |
| Century CVS System | cvs.cpp | True | radarzon | Radar Zone | imperfect | good | 1564.3933333333334 | 749.5500000000001 |
| Cinematronics Vector Hardware | cinemat.cpp | True | armora | Armor Attack | imperfect | good | 5685.393333333333 | 2913.6833333333334 |
| Cisco Heat Hardware | cischeat.cpp | True | bigrun | Big Run (11th Rallye version) | good | good | 739.78 | 419.41666666666663 |
| Commando Hardware | commando.cpp | True | commando | Commando (World) | good | good | 4339.22 | 2117.9866666666667 |
| Cool Pool Hardware | coolpool.cpp | True | coolpool | Cool Pool | good | good | 1280.7133333333334 | 685.01 |
| CPS-1 | cps1.cpp | True | sf2 | Street Fighter II: The World Warrior (World 910522) | good | good | 2087.576666666667 | 1118.0666666666666 |
| CPS-2 | cps2.cpp | True | mvsc | Marvel Vs. Capcom: Clash of Super Heroes (Euro 980123) | good | good | 1452.9866666666667 | 774.2866666666666 |
| CPS-3 | cps3.cpp | True | jojobane | JoJo's Bizarre Adventure (Euro 990927, NO CD) | imperfect | good | 1135.96 | 716.3066666666666 |
| Craft (Atmega88 demoscene prod) | craft.cpp | False | craft | Craft | preliminary | preliminary | 232.64666666666668 | 143.19333333333333 |
| Crazy Climber Hardware | cclimber.cpp | True | cclimber | Crazy Climber (US set 1) | good | good | 3455.39 | 2267.0866666666666 |
| Cubo CD32 | cubo.cpp | True | cndypuzl | Candy Puzzle (v1.0) | imperfect | good | 422.0 | 234.39333333333335 |
| Data East 16-bit Hardware | dec0.cpp | True | baddudes | Bad Dudes vs. Dragonninja (US) | good | good | 965.8733333333333 | 567.1166666666667 |
| Data East 32-bit Hardware | deco32.cpp | True | dragngun | Dragon Gun (US) | imperfect | good | 906.0833333333334 | 429.03333333333336 |
| Data East 8-bit Hardware | dec8.cpp | True | lastmisn | Last Mission (World revision 8) | good | good | 1690.4666666666667 | 953.8433333333334 |
| Data East MLC System | deco_mlc.cpp | True | avengrgs | Avengers In Galactic Storm (US/Europe 1.0) | imperfect | good | 1223.4966666666667 | 736.8466666666667 |
| Deco 156 | deco156.cpp | True | hvysmsh | Heavy Smash (Europe version -2) | good | good | 636.8866666666667 | 251.92333333333332 |
| Deco Casette | decocass.cpp | True | cbtime | Burger Time (DECO Cassette) (US) | good | good | 3358.7666666666664 | 2124.2266666666665 |
| Deco Simple 156 | simpl156.cpp | True | joemacr | Joe & Mac Returns (World, Version 1.1, 1994.05.27) | good | good | 3682.3266666666664 | 1744.07 |
| dgPIX VRender0 | dgpix.cpp | True | kdynastg | King of Dynast Gear (version 1.8) | preliminary | good | 355.0133333333333 | 202.50333333333333 |
| Don Don Lover Hardware | ddenlovr.cpp | True | mmpanic | Monkey Mole Panic (USA) | good | good | 1345.4833333333333 | 787.4066666666666 |
| Donkey Kong Hardware | dkong.cpp | True | dkong | Donkey Kong (US set 1) | good | good | 3177.64 | 1713.3933333333334 |
| Enerdyne Technologies Trivia Hardware | ettrivia.cpp | True | promutrv | Progressive Music Trivia (Question set 1) | good | good | 3222.056666666667 | 2276.9533333333334 |
| Entex Select-a-Game | hh_hmcs40.cpp | False | sag_bb4 | Select-A-Game: Baseball 4 | good | good | 19740.63 | 9731.956666666667 |
| Eolith 16-bit Hardware | eolith16.cpp | True | klondkp | KlonDike+ | good | good | 232.09333333333333 | 126.63666666666667 |
| Eolith Ghost | ghosteo.cpp | True | bballoon | BnB Arcade | imperfect | good | 71.52666666666667 | 45.903333333333336 |
| Eolith Gradation 2D System | eolith.cpp | True | ironfort | Iron Fortress | imperfect | good | 300.0133333333333 | 168.38333333333335 |
| Eolith Vega | vegaeo.cpp | True | crazywar | Crazy War | imperfect | good | 464.44 | 248.62666666666667 |
| Erotictac Hardware | ertictac.cpp | True | ertictac | Erotictac/Tactic | imperfect | good | 650.7466666666667 | 371.06333333333333 |
| ESD 16-bit Hardware | esd16.cpp | True | jumppop | Jumping Pop (set 1) | good | good | 1866.9066666666668 | 965.0066666666667 |
| Exidy 440 | exidy440.cpp | True | chiller | Chiller (version 3.0) | good | good | 4918.593333333333 | 2491.653333333333 |
| Exidy Max-a-Flex | maxaflex.cpp | True | mf_bdash | Boulder Dash (Max-A-Flex) | good | good | 1587.26 | 960.6266666666667 |
| Exidy Universal Game Board v1 | circus.cpp | True | circus | Circus / Acrobat TV | imperfect | good | 10008.686666666666 | 5557.04 |
| Exidy Universal Game Board v2 | exidy.cpp | True | hardhat | Hard Hat | good | good | 2414.2766666666666 | 1347.1366666666668 |
| Exterminator Hardware | exterm.cpp | True | exterm | Exterminator | good | good | 924.9433333333333 | 572.19 |
| FACE Linda | mcatadv.cpp | True | mcatadv | Magical Cat Adventure | good | good | 1488.1533333333334 | 823.2833333333333 |
| Famiclone VTxx plug & plays | nes_vt.cpp | False | vgpocket | VG Pocket (VG-2000) | preliminary | good | 884.7433333333333 | 544.7333333333333 |
| F-E1-32 | f-32.cpp | True | mosaicf2 | Mosaic (F2 System) | good | good | 394.7 | 211.73 |
| Final Crash Hardware | fcrash.cpp | True | sf2mdt | Street Fighter II': Magic Delta Turbo (bootleg, set 1) | imperfect | good | 1731.6266666666668 | 968.6966666666667 |
| Fun World Series 7000 | funworld.cpp | True | lluck3x3 | Lucky Lady (3x3 deal) | good | good | 2828.116666666667 | 1772.0333333333333 |
| Fuuki FG-2 | fuukifg2.cpp | True | pbancho | Gyakuten!! Puzzle Bancho (Japan) | good | good | 1455.9166666666667 | 777.7833333333333 |
| Fuuki FG-3 | fuukifg3.cpp | True | asurabld | Asura Blade - Sword of Dynasty (Japan) | imperfect | good | 787.9333333333333 | 405.04 |
| Gaelco 3D Hardware | gaelco3d.cpp | True | surfplnt | Surf Planet (Version 4.1) | imperfect | good | 198.25666666666666 | 78.22666666666666 |
| Gaelco CG-1V-GAE1 | gaelco2.cpp | True | aligator | Alligator Hunt (World, protected) | good | good | 1012.3366666666666 | 613.8433333333334 |
| Gaelco Hardware | gaelco.cpp | True | biomtoy | Biomechanical Toy (Ver. 1.0.1885) | good | good | 2622.423333333333 | 1591.2466666666667 |
| Galactic Storm Hardware | galastrm.cpp | True | galastrm | Galactic Storm (Japan) | imperfect | good | 395.61 | 219.71333333333334 |
| Galaga Hardware | galaga.cpp | True | galaga | Galaga (Namco rev. B) | imperfect | good | 4254.13 | 2263.883333333333 |
| Galaxian Hardware | galaxian.cpp | True | galaxian | Galaxian (Namco set 1) | good | good | 2308.226666666667 | 1592.34 |
| Game Plan Hardware | gameplan.cpp | True | challeng | Challenger | good | good | 3648.01 | 2269.7833333333333 |
| Game & Watch | hh_sm510.cpp | False | gnw_fire | Game & Watch: Fire (wide screen) | good | good | 1167.41 | 725.6800000000001 |
| Gaplus Hardware | gaplus.cpp | True | gaplus | Gaplus (GP2 rev. B) | imperfect | good | 3232.6 | 1789.5033333333333 |
| Gauntlet Hardware | gauntlet.cpp | True | gauntlet | Gauntlet (rev 14) | good | good | 1152.0466666666666 | 665.7433333333333 |
| Gottlieb Hardware | gottlieb.cpp | True | krull | Krull | good | good | 4244.02 | 2155.54 |
| Greyhound Electronics Hardware | gei.cpp | True | bigjoke | The Big Joke (Version 0.00) | imperfect | good | 10142.583333333334 | 4969.086666666667 |
| Ground Effects Hardware | groundfx.cpp | True | groundfx | Ground Effects / Super Ground Effects (Japan) | imperfect | good | 427.6933333333333 | 237.91333333333333 |
| G-Stream G2020 Hardware | gstream.cpp | True | gstream | G-Stream G2020 | good | good | 574.5033333333333 | 308.04333333333335 |
| GTI Club Hardware | gticlub.cpp | True | slrasslt | Solar Assault (ver UAA) | imperfect | good | 305.22 | 158.54666666666668 |
| Gun Buster Hardware | gunbustr.cpp | True | gunbustr | Gunbuster (World) | imperfect | good | 538.3566666666667 | 306.7366666666667 |
| Hang-On Hardware | segahang.cpp | True | hangon | Hang-On (Rev A) | good | good | 1143.3933333333334 | 590.9233333333334 |
| Hard Drivin' Hardware | harddriv.cpp | True | harddriv | Hard Drivin' (cockpit, rev 7) | good | good | 510.3 | 285.75333333333333 |
| Home Data Hardware | homedata.cpp | True | battlcry | Battlecry (Version E) | imperfect | good | 1064.49 | 610.93 |
| Hyper Neo Geo 64 | hng64.cpp | True | xrally | Xtreme Rally / Off Beat Racer! | preliminary | preliminary | 178.59 | 88.81333333333333 |
| IBM PC-XT | pcxt.cpp | True | tetriskr | Tetris (Korean bootleg of Mirrorsoft PC-XT Tetris) | imperfect | good | 123.11 | 60.35 |
| IGS011 Blitter Based Hardware | igs011.cpp | True | drgnwrld | Dragon World (World, V040O) | good | good | 1662.7433333333333 | 851.87 |
| Incredible Technologies 32-bit Blitter Hardware | itech32.cpp | True | bloodstm | Blood Storm (v2.22) | good | good | 1411.6299999999999 | 712.25 |
| Incredible Technologies 8-bit Blitter Hardware | itech8.cpp | True | ninclown | Ninja Clowns (27 oct 91) | good | good | 1583.4333333333334 | 906.3433333333334 |
| Incredible Technologies Eagle | iteagle.cpp | True | carnking | Carnival King (v1.00.11) | good | good | 178.01666666666668 | 78.5 |
| Irem M107 | m107.cpp | True | airass | Air Assault (World) | good | good | 742.3199999999999 | 362.20666666666665 |
| Irem M10 | m10.cpp | True | ipminvad | IPM Invader | imperfect | good | 5801.636666666666 | 3439.1233333333334 |
| Irem M11 | m10.cpp | True | skychut | Sky Chuter | preliminary | good | 5238.446666666667 | 3206.0433333333335 |
| Irem M15 | m10.cpp | True | spacbeam | Space Beam | preliminary | good | 4881.876666666667 | 3224.7433333333333 |
| Irem M27 | redalert.cpp | True | redalert | Red Alert | imperfect | good | 2451.09 | 1327.59 |
| Irem M52 | m52.cpp | True | mpatrol | Moon Patrol | good | good | 4090.0066666666667 | 2323.2033333333334 |
| Irem M62 | m62.cpp | True | kungfum | Kung-Fu Master (World) | imperfect | good | 546.6833333333333 | 318.57 |
| Irem M63 | m63.cpp | True | wilytowr | Wily Tower | good | good | 5605.236666666667 | 3022.0433333333335 |
| Irem M72 | m72.cpp | True | rtype | R-Type (World) | good | good | 2110.36 | 1109.5566666666666 |
| Irem M77 | vigilant.cpp | True | kikcubic | Meikyu Jima (Japan) | good | good | 3154.4533333333334 | 1758.2633333333333 |
| Irem M90 | m90.cpp | True | bbmanw | Bomber Man World / New Dyna Blaster - Global Quest | good | good | 2020.21 | 1089.37 |
| Irem M92 | m92.cpp | True | bmaster | Blade Master (World) | good | good | 1005.6533333333333 | 534.48 |
| Jackie Chan Hardware | jchan.cpp | True | jchan2 | Jackie Chan in Fists of Fire | imperfect | good | 625.15 | 357.05 |
| Jaleco Mega System 1 | megasys1.cpp | True | avspirit | Avenging Spirit | good | good | 1773.2 | 1035.92 |
| Jaleco Mega System 32 | ms32.cpp | True | gratia | Gratia - Second Earth (ver 1.0, 92047-01 version) | imperfect | good | 531.1766666666666 | 291.64 |
| Kaneko 16-bit Hardware | kaneko16.cpp | True | bonkadv | B.C. Kid / Bonk's Adventure / Kyukyoku!! PC Genjin | good | good | 1454.96 | 813.7833333333333 |
| Kaneko EXPRO-02 | expro02.cpp | True | missw96 | Miss World '96 (Nude) (C-3000A PCB, set 1) | good | good | 3176.4733333333334 | 1778.2466666666667 |
| Kaneko Super Nova System | suprnova.cpp | True | cyvern | Cyvern - The Dragon Weapons (US) | imperfect | good | 1101.0633333333333 | 666.0166666666667 |
| Killer Instinct Hardware | kinst.cpp | True | kinst | Killer Instinct | good | good | 706.7233333333334 | 317.18333333333334 |
| Konami Bemani Twinkle | twinkle.cpp | True | bmiidx4 | beatmania IIDX 4th style (GCA03 JAA) | imperfect | good | 342.24 | 185.78666666666666 |
| Konami GQ | konamigq.cpp | True | cryptklr | Crypt Killer (GQ420 UAA) | imperfect | good | 236.70333333333332 | 109.24 |
| Konami GV | konamigv.cpp | True | simpbowl | Simpsons Bowling (GQ829 UAA) | imperfect | good | 551.8366666666666 | 212.75333333333333 |
| Konami GX | konamigx.cpp | True | fantjour | Fantastic Journey (ver EAA) | imperfect | good | 279.36 | 143.65333333333334 |
| Konami Hornet | hornet.cpp | True | gradius4 | Gradius IV: Fukkatsu (ver JAC) | imperfect | good | 250.38333333333333 | 129.15333333333334 |
| Konami M2 | konamim2.cpp | True | polystar | Tobe! Polystars (ver JAA) | imperfect | good | 45.31 | 27.753333333333334 |
| Konami System 573 | ksys573.cpp | True | hyperbbc | Hyper Bishi Bashi Champ (GQ876 VER. EAA) | imperfect | good | 512.71 | 226.90666666666667 |
| Konami Twin 16 | twin16.cpp | True | vulcan | Vulcan Venture (New) | good | good | 1508.5533333333333 | 851.81 |
| Konami Ultra Sports | ultrsprt.cpp | True | fiveside | Five a Side Soccer (ver UAA) | good | good | 1012.6266666666667 | 556.1233333333333 |
| Konami ZR107 | zr107.cpp | True | jetwave | Jet Wave (EAB, Euro v1.04) | imperfect | good | 221.18333333333334 | 138.62333333333333 |
| Last Fighting Hardware | lastfght.cpp | True | lastfght | Last Fighting | preliminary | good | 528.2066666666667 | 318.8933333333333 |
| Leland Hardware | leland.cpp | True | offroad | Ironman Ivan Stewart's Super Off-Road (rev 4) | good | good | 879.4733333333334 | 537.91 |
| Lethal Enforcers Hardware | lethal.cpp | True | lethalen | Lethal Enforcers (ver UAE, 11/19/92 15:04) | imperfect | good | 1466.58 | 883.56 |
| Lethal Justice Hardware | lethalj.cpp | True | lethalj | Lethal Justice (Version 2.3) | good | good | 2781.3633333333332 | 1637.2466666666667 |
| Liberation Hardware | liberate.cpp | True | liberate | Liberation | good | good | 2093.233333333333 | 1263.9333333333334 |
| Limenko Power System 2 | limenko.cpp | True | dynabomb | Dynamite Bomber (Korea, Rev 1.5) | imperfect | good | 514.2666666666667 | 291.43333333333334 |
| Macross Plus Hardware | macrossp.cpp | True | macrossp | Macross Plus | good | good | 1423.1633333333334 | 740.4033333333333 |
| Master System | sms.cpp | False | sms | Master System II | good | good | 2005.61 | 1254.7466666666667 |
| Mattel Juice Box | juicebox.cpp | False | juicebox | Juice Box | good | good | 138.42 | 79.28 |
| Meadows S2650 Hardware | meadows.cpp | True | deadeye | Dead Eye | good | good | 21675.25 | 12548.203333333333 |
| Mega Drive Bootleg | megadriv_acbl.cpp | True | aladmdb | Aladdin (bootleg of Japanese Megadrive version) | good | good | 1023.1933333333333 | 632.4200000000001 |
| Megadrive-on-a-chip Plug & Plays | megadriv_rad.cpp | False | rad_gen1 | Genesis Collection Volume 1 (Radica, Arcade Legends) (USA) | good | good | 1118.95 | 650.7566666666667 |
| Mega-Play | megaplay.cpp | True | mp_sonic | Sonic The Hedgehog (Mega Play) | preliminary | preliminary | 552.5466666666666 | 342.02333333333337 |
| Mega-Tech | megatech.cpp | True | mt_sonic | Sonic The Hedgehog (Mega-Tech, set 1) | preliminary | preliminary | 495.3666666666667 | 302.96999999999997 |
| Metro Hardware | metro.cpp | True | balcube | Bal Cube | good | good | 1019.7133333333334 | 593.3966666666666 |
| Microprose 3D Hardware | micro3d.cpp | True | botss | Battle of the Solar System (rev. 1.1a 7/23/92) | imperfect | good | 271.05333333333334 | 145.13666666666666 |
| Midway 8080 Black & White Hardware | mw8080bw.cpp | True | invaders | Space Invaders / Space Invaders M | good | good | 7355.676666666667 | 3689.2433333333333 |
| Midway Atlantis | atlantis.cpp | True | mwskins | Skins Game (1.06) | preliminary | preliminary | 143.35666666666665 | 82.53666666666668 |
| Midway MCR-1 | mcr.cpp | True | kick | Kick (upright) | good | good | 4095.12 | 2720.77 |
| Midway MCR-2 | mcr.cpp | True | tron | Tron (8/9) | good | good | 4144.253333333333 | 2689.326666666667 |
| Midway MCR-3 | mcr3.cpp | True | spyhunt | Spy Hunter | good | good | 1414.0966666666668 | 910.4433333333333 |
| Midway MCR-68k | mcr68.cpp | True | blasted | Blasted | good | good | 2426.1666666666665 | 1346.42 |
| Midway Seattle | seattle.cpp | True | carnevil | CarnEvil (v1.0.3) | good | good | 250.63 | 130.28333333333333 |
| Midway T-Unit | midtunit.cpp | True | mk | Mortal Kombat (rev 5.0 T-Unit 03/19/93) | good | good | 1205.8966666666668 | 689.58 |
| Midway V-Unit | midvunit.cpp | True | crusnusa | Cruis'n USA (rev L4.1) | good | good | 321.7866666666667 | 135.71666666666667 |
| Midway Wolf Unit | midwunit.cpp | True | rmpgwt | Rampage: World Tour (rev 1.3) | good | good | 657.0333333333333 | 273.66333333333336 |
| Midway X-Unit | midxunit.cpp | True | revx | Revolution X (rev 1.0 6/16/94) | good | good | 654.98 | 287.35 |
| Midway Y-Unit | midyunit.cpp | True | narc | Narc (rev 7.00) | good | good | 846.72 | 495.67 |
| Midway Zeus | midzeus.cpp | True | invasnab | Invasion - The Abductors (version 5.0) | imperfect | good | 300.7133333333333 | 145.88333333333333 |
| Mitchell Hardware | mitchell.cpp | True | pang | Pang (World) | good | good | 3328.1566666666668 | 1920.7033333333334 |
| Namco Anniversary | 20pacgal.cpp | True | 20pacgal | Ms. Pac-Man/Galaga - 20th Anniversary Class of 1981 Reunion (V1.08) | imperfect | good | 989.6933333333334 | 614.2133333333334 |
| Namco System 11 | namcos11.cpp | True | tekken | Tekken (World, TE2/VER.C) | imperfect | good | 441.05333333333334 | 189.97333333333333 |
| Namco System 12 | namcos12.cpp | True | ehrgeiz | Ehrgeiz (World, EG2/VER.A) | imperfect | good | 183.49333333333334 | 94.58666666666666 |
| Namco System 16 Universal | toypop.cpp | True | liblrabl | Libble Rabble | good | good | 2132.1766666666667 | 1246.3133333333333 |
| Namco System 1 | namcos1.cpp | True | pacmania | Pac-Mania | good | good | 944.6133333333333 | 531.53 |
| Namco System 21 (C67 DSP) | namcos21_c67.cpp | True | starblad | Starblade (ST2, World) | imperfect | good | 154.43 | 81.77 |
| Namco System 21 (Drivers Eyes) | namcos21_de.cpp | True | driveyes | Driver's Eyes (Japan) (1992/01/10, Main Ver 2.1, Sub Ver 1.1) | preliminary | preliminary | 96.06666666666666 | 51.61 |
| Namco System 21 | namcos21.cpp | True | winrun | Winning Run (World) (89/06/06, Ver.09) | imperfect | good | 284.1 | 150.83333333333334 |
| Namco System 22 | namcos22.cpp | True | timecris | Time Crisis (Rev. TS2 Ver.B, World) | imperfect | good | 262.3233333333333 | 130.28 |
| Namco System 23 | namcos23.cpp | True | timecrs2 | Time Crisis II (US, TSS3 Ver. B) | preliminary | preliminary | 111.6 | 60.126666666666665 |
| Namco System 2 | namcos2.cpp | True | luckywld | Lucky & Wild | good | good | 542.0866666666667 | 314.87 |
| Namco System 86 | namcos86.cpp | True | rthunder | Rolling Thunder (rev 3) | good | good | 1878.0233333333333 | 1023.2233333333332 |
| Namco System FL | namcofl.cpp | True | finalapr | Final Lap R (Rev. B) | good | good | 411.59999999999997 | 212.9 |
| Namco System NA-1 | namcona1.cpp | True | tinklpit | Tinkle Pit (Japan) | good | good | 614.3133333333333 | 336.51 |
| Namco System NA-2 | namcona1.cpp | True | emeralda | Emeraldia (World) | good | good | 697.92 | 344.3 |
| Namco System NB-1 | namconb1.cpp | True | ptblank | Point Blank (World, GN2 Rev B, set 1) | good | good | 378.52666666666664 | 206.23 |
| Namco System NB-2 | namconb1.cpp | True | outfxies | The Outfoxies (World, OU2) | good | good | 414.56666666666666 | 216.20666666666668 |
| Namco System ND-1 | namcond1.cpp | True | ncv1 | Namco Classic Collection Vol.1 | imperfect | good | 607.76 | 343.12 |
| Naomi | naomi.cpp | True | crzytaxi | Crazy Taxi | preliminary | preliminary | 60.08 | 36.35333333333333 |
| Naomi GD-ROM | naomi.cpp | True | confmiss | Confidential Mission (GDS-0001) | preliminary | preliminary | 79.38 | 49.02333333333333 |
| Nemesis Hardware | nemesis.cpp | True | nemesis | Nemesis (ROM version) | good | good | 1272.4866666666667 | 729.1366666666667 |
| Neo-Geo | neogeo.cpp | True | mslugx | Metal Slug X - Super Vehicle-001 (NGM-2500 ~ NGH-2500) | good | good | 996.36 | 614.24 |
| Newer Seta Hardware | seta2.cpp | True | penbros | Penguin Brothers (Japan) | good | good | 1261.7833333333333 | 719.35 |
| Newer Toaplan Hardware | toaplan2.cpp | True | kbash | Knuckle Bash | good | good | 1157.4933333333333 | 635.7933333333333 |
| Nintendo 8080 Hardware | n8080.cpp | True | sheriff | Sheriff | good | good | 7759.38 | 3810.813333333333 |
| NMK 16-bit Hardware | nmk16.cpp | True | bjtwin | Bombjack Twin (set 1) | good | good | 3571.1233333333334 | 1949.78 |
| Out Run Hardware | segaorun.cpp | True | outrun | Out Run (sitdown/upright, Rev B) | good | good | 674.44 | 456.37666666666667 |
| Pac-Man Hardware | pacman.cpp | True | pacman | Pac-Man (Midway) | good | good | 11413.923333333334 | 5733.796666666667 |
| Parodius Hardware | parodius.cpp | True | parodius | Parodius DA! (World, set 1) | good | good | 2420.516666666667 | 1238.9833333333333 |
| PCI PC | pcipc.cpp | False | pcipc | Sandbox PCI PC (440HX) | preliminary | good | 73.79333333333334 | 41.38333333333333 |
| Philips CD-i based hardware | cdi.cpp | True | quizard | Quizard (v1.8) | preliminary | good | 571.5033333333333 | 303.88666666666666 |
| Photon IK-3 | photon2.cpp | True | black | Czernyj Korabl (Arcade bootleg of ZX Spectrum 'Blackbeard') | good | good | 8448.793333333333 | 4232.37 |
| Photon System | photon.cpp | True | phtetris | Tetris (Photon System) | good | good | 13371.466666666667 | 5862.223333333333 |
| PlayChoice-10 | playch10.cpp | True | pc_smb | Super Mario Bros. (PlayChoice-10) | good | good | 1887.3899999999999 | 1045.2 |
| Playmark Hardware | playmark.cpp | True | excelsr | Excelsior (set 1) | good | good | 1404.06 | 690.0500000000001 |
| PolyGame Master 2 | pgm2.cpp | True | ddpdojt | DoDonPachi Dai-Ou-Jou Tamashii (V201, China) | good | good | 715.4499999999999 | 406.89 |
| PolyGame Master | pgm.cpp | True | ddp3 | DoDonPachi III (World, 2002.05.15 Master Ver) | imperfect | good | 701.8833333333333 | 387.26 |
| Pong Hardware | pong.cpp | True | rebound | Rebound (Rev B) [TTL] | good | good | 116.36666666666666 | 75.14666666666668 |
| PS Arcade 95 | zn.cpp | True | beastrzr | Beastorizer (USA) | imperfect | good | 333.0733333333333 | 181.04666666666665 |
| Psikyo Hardware | psikyo.cpp | True | btlkroad | Battle K-Road | good | good | 977.68 | 534.12 |
| Psikyo PS3 | psikyosh.cpp | True | soldivid | Sol Divide - The Sword Of Darkness | good | good | 1782.4166666666667 | 1142.4866666666667 |
| Psikyo PS4 | psikyo4.cpp | True | loderndf | Lode Runner - The Dig Fight (ver. B) | good | good | 2099.5733333333333 | 1379.4466666666667 |
| Psikyo PS5 | psikyosh.cpp | True | tgm2p | Tetris the Absolute The Grand Master 2 Plus | good | good | 1500.6833333333334 | 895.4166666666666 |
| Qix Hardware | qix.cpp | True | qix | Qix (Rev 2) | good | good | 972.9599999999999 | 613.73 |
| Quiz Do Re Mi Fa Grand Prix Hardware | qdrmfgp.cpp | True | qdrmfgp | Quiz Do Re Mi Fa Grand Prix (Japan) | good | good | 1020.0933333333334 | 642.6233333333333 |
| Raiden 2 Hardware | raiden2.cpp | True | raiden2 | Raiden II (US, set 1) | good | good | 645.4066666666666 | 401.09666666666664 |
| Raiden Hardware | raiden.cpp | True | raiden | Raiden (set 1) | good | good | 1115.2866666666666 | 616.6466666666666 |
| Rally-X Hardware | rallyx.cpp | True | rallyx | Rally X (32k Ver.?) | imperfect | good | 9842.836666666666 | 5565.133333333333 |
| R-Zone | rzone.cpp | False | rzbatfor | R-Zone: Batman Forever | good | good | 2271.67 | 1456.19 |
| Scramble Hardware | scramble.cpp | True | cavelon | Cavelon | good | good | 5538.716666666666 | 2901.7533333333336 |
| See See Find Out Hardware | ssfindo.cpp | True | ppcar | Pang Pang Car | preliminary | good | 118.32000000000001 | 68.55333333333333 |
| Sega G-80 Raster | segag80r.cpp | True | 005 | 005 | imperfect | good | 4872.756666666667 | 2854.96 |
| Sega G-80 Vector | segag80v.cpp | True | spacfury | Space Fury (revision C) | imperfect | good | 5661.993333333333 | 3134.193333333333 |
| Sega Model 1 | model1.cpp | True | vr | Virtua Racing | good | good | 207.70666666666665 | 112.24666666666667 |
| Sega Model 2 | model2.cpp | True | daytona | Daytona USA (Japan, Revision A) | preliminary | preliminary | 149.41666666666669 | 79.21666666666667 |
| Sega Model 3 | model3.cpp | True | bass | Sega Bass Fishing | preliminary | preliminary | 55.61666666666667 | 33.483333333333334 |
| Sega Multi 32 | segas32.cpp | True | orunners | OutRunners (World) | imperfect | good | 362.1066666666667 | 183.63666666666666 |
| Sega SG-1000 | sg1000a.cpp | True | chboxing | Champion Boxing | good | good | 3564.036666666667 | 1606.6166666666666 |
| Sega ST-V | stv.cpp | True | diehard | Die Hard Arcade (UET 960515 V1.000) | imperfect | good | 100.87666666666667 | 49.82666666666667 |
| Sega System 1 | system1.cpp | True | 4dwarrio | 4-D Warriors (315-5162) | good | good | 1686.2166666666667 | 850.4866666666667 |
| Sega System 16A | segas16a.cpp | True | alexkidd | Alex Kidd: The Lost Stars (set 2, unprotected) | good | good | 1984.5233333333333 | 943.4066666666666 |
| Sega System 16B | segas16b.cpp | True | aliensyn | Alien Syndrome (set 4, System 16B, unprotected) | good | good | 1655.7433333333333 | 844.42 |
| Sega System 18 | segas18.cpp | True | mwalk | Michael Jackson's Moonwalker (World) (FD1094/8751 317-0159) | good | good | 632.9166666666666 | 324.8433333333333 |
| Sega System 24 | segas24.cpp | True | hotrod | Hot Rod (World, 3 Players, Turbo set 1, Floppy Based) | good | good | 995.5566666666666 | 470.43333333333334 |
| Sega System 2 | system1.cpp | True | choplift | Choplifter (8751 315-5151) | good | good | 1337.3866666666668 | 683.61 |
| Sega System 32 | segas32.cpp | True | radm | Rad Mobile (World) | imperfect | good | 475.79 | 237.06 |
| Sega System C2 | segac2.cpp | True | puyopuy2 | Puyo Puyo 2 (Japan) | good | good | 1057.3633333333335 | 385.3466666666667 |
| Sega System E | segae.cpp | True | tetrisse | Tetris (Japan, System E) | good | good | 1191.67 | 442.92 |
| Sega System H1 | coolridr.cpp | True | coolridr | Cool Riders | imperfect | good | 362.37333333333333 | 134.22 |
| Sega X-Board | segaxbd.cpp | True | abcop | A.B. Cop (World) (FD1094 317-0169b) | good | good | 976.9133333333333 | 361.87666666666667 |
| Sega Y-Board | segaybd.cpp | True | rchase | Rail Chase (World) | good | good | 633.7866666666667 | 232.23000000000002 |
| Seibu SPI | seibuspi.cpp | True | rdft | Raiden Fighters (Germany) | imperfect | good | 819.42 | 304.1066666666667 |
| Semicom 68020 Hardware | dreamwld.cpp | True | dreamwld | Dream World | good | good | 1180.4666666666667 | 397.41333333333336 |
| Seta Aleck64 | aleck64.cpp | True | starsldr | Star Soldier: Vanishing Earth | imperfect | good | 80.19 | 38.06333333333333 |
| Seta Hardware | seta.cpp | True | msgundam | Mobile Suit Gundam | good | good | 2021.4266666666667 | 985.7733333333333 |
| Seta ST-0016 Based Hardware | simple_st0016.cpp | True | nratechu | Neratte Chu | good | good | 2104.0633333333335 | 985.4333333333333 |
| Sigma B-98 | sigmab98.cpp | True | pepsiman | PEPSI Man | good | good | 3317.0833333333335 | 1572.0933333333332 |
| Slap Shot Hardware | slapshot.cpp | True | opwolf3 | Operation Wolf 3 (World) | good | good | 1004.3000000000001 | 513.41 |
| SNES Bootleg | snesb.cpp | True | ffight2b | Final Fight 2 (SNES bootleg) | imperfect | good | 610.1966666666667 | 343.85 |
| SNK 68K Hardware | snk68.cpp | True | pow | P.O.W. - Prisoners of War (US version 1) | good | good | 2333.563333333333 | 1143.3 |
| SNK Alpha 68K Hardware | alpha68k.cpp | True | paddlema | Paddle Mania | good | good | 2781.9333333333334 | 1464.75 |
| SNK Hardware | snk.cpp | True | ikari | Ikari Warriors (US JAMMA) | good | good | 2682.1866666666665 | 1314.6366666666668 |
| Snow Bros Hardware | snowbros.cpp | True | cookbib2 | Cookie & Bibi 2 (set 1) | good | good | 2076.713333333333 | 1045.43 |
| Space Invaders / Qix Silver Anniversary Edition Hardware | invqix.cpp | True | invqix | Space Invaders / Qix Silver Anniversary Edition (Ver. 2.03) | good | good | 584.68 | 244.67666666666668 |
| SSV | ssv.cpp | True | cairblad | Change Air Blade (Japan) | good | good | 912.93 | 528.4100000000001 |
| Status Trivia Hardware | statriv2.cpp | True | hangman | Hangman | good | good | 8678.913333333334 | 2875.3 |
| SunPlus plug & plays | vii.cpp | False | vii | Vii | imperfect | good | 447.6933333333333 | 237.56666666666666 |
| Sunset Riders Hardware | tmnt.cpp | True | ssriders | Sunset Riders (4 Players ver EAC) | imperfect | good | 1363.3366666666666 | 716.0366666666666 |
| Super Casette Vision | scv.cpp | False | scv | Super Cassette Vision | imperfect | good | 9240.166666666666 | 5036.876666666667 |
| Super Chase Hardware | superchs.cpp | True | superchs | Super Chase - Criminal Termination (World) | imperfect | good | 396.44666666666666 | 232.39 |
| Super Pac-Man Hardware | mappy.cpp | True | mappy | Mappy (US) | good | good | 3736.22 | 1768.0533333333333 |
| Taito Air System | taitoair.cpp | True | topland | Top Landing (World) | imperfect | good | 266.6933333333333 | 166.06666666666666 |
| Taito B System | taito_b.cpp | True | pbobble | Puzzle Bobble (Japan, B-System) | good | good | 1754.0566666666666 | 1011.11 |
| Taito F1 System | taito_f2.cpp | True | cameltry | Cameltry (US, YM2610) | good | good | 1367.59 | 774.1766666666666 |
| Taito F2 System | taito_f2.cpp | True | liquidk | Liquid Kids (World) | good | good | 1463.3766666666668 | 819.0933333333334 |
| Taito F3 System | taito_f3.cpp | True | puchicar | Puchi Carat (Ver 2.02O 1997/10/29) | imperfect | good | 325.94 | 157.46 |
| Taito FX-1A | zn.cpp | True | mgcldtex | Magical Date EX / Magical Date - sotsugyou kokuhaku daisakusen (Ver 2.01J) | imperfect | good | 414.16 | 201.56 |
| Taito FX-1B | zn.cpp | True | raystorm | Ray Storm (Ver 2.06A) | imperfect | good | 168.76 | 83.60333333333334 |
| Taito G-NET | taitogn.cpp | True | chaoshea | Chaos Heat (V2.09O 1998/10/02 17:00) | imperfect | good | 139.92 | 75.51 |
| Taito H System | taito_h.cpp | True | syvalion | Syvalion (Japan) | good | good | 1903.45 | 978.2133333333334 |
| Taito JC | taitojc.cpp | True | dendego | Densha de GO! (Ver 2.2 J) | imperfect | good | 344.90000000000003 | 174.56666666666666 |
| Taito L System | taito_l.cpp | True | horshoes | American Horseshoes (US) | good | good | 3310.8733333333334 | 1904.6733333333334 |
| Taito Power-JC | taitopjc.cpp | True | optiger | Operation Tiger (Ver 2.14 O) | preliminary | preliminary | 126.15666666666667 | 63.45333333333333 |
| Taito SJ | taitosj.cpp | True | alpine | Alpine Ski (set 1) | good | good | 2729.76 | 1541.76 |
| Taito X System | taito_x.cpp | True | ballbros | Balloon Brothers | good | good | 2351.1099999999997 | 1206.27 |
| Taito Z System | taito_z.cpp | True | racingb | Racing Beat (World) | imperfect | good | 811.95 | 455.8066666666667 |
| Tecmo TPS | zn.cpp | True | flamegun | Flame Gunner | imperfect | good | 519.1033333333334 | 185.76333333333332 |
| The NewZealand Story Hardware | tnzs.cpp | True | tnzs | The NewZealand Story (World, new version) (P0-043A PCB) | good | good | 787.9933333333333 | 534.73 |
| TIA-MC1 | tiamc1.cpp | True | kot | Kot-Rybolov | imperfect | good | 769.3266666666667 | 501.59333333333336 |
| Toaplan Hardware | toaplan1.cpp | True | zerowing | Zero Wing (2P set) | good | good | 1041.0833333333333 | 616.7433333333333 |
| Top Speed Hardware | topspeed.cpp | True | topspeed | Top Speed (World) | good | good | 898.48 | 534.1833333333334 |
| Tournament Table Hardware | tourtabl.cpp | True | tourtabl | Tournament Table (set 1) | good | good | 1781.6866666666667 | 1223.37 |
| Tumble Pop Bootleg Hardware | tumbleb.cpp | True | metlsavr | Metal Saver | good | good | 1777.39 | 951.9366666666667 |
| TV test pattern generator | testpat.cpp | False | tp1985 | TV Test Pattern Generator 1985 | good | good | 86.74666666666667 | 49.193333333333335 |
| TX-1 Hardware | tx1.cpp | True | tx1 | TX-1 (World) | imperfect | good | 587.0699999999999 | 363.22333333333336 |
| Under Fire Hardware | undrfire.cpp | True | undrfire | Under Fire (World) | imperfect | good | 455.44 | 240.1 |
| Unico Hardware | unico.cpp | True | burglarx | Burglar X | good | good | 2161.2966666666666 | 1180.05 |
| Vamp x1/2 Hardware | vamphalf.cpp | True | toyland | Toy Land Adventure | good | good | 1272.0766666666666 | 646.77 |
| Vectrex | vectrex.cpp | False | vectrex | Vectrex | good | good | 2354.19 | 1235.4666666666667 |
| VIC Dual | vicdual.cpp | True | pulsar | Pulsar | imperfect | good | 6490.46 | 3410.4266666666667 |
| Video System PSX | zn.cpp | True | aerofgts | Aero Fighters Special (Taiwan) | imperfect | good | 416.26666666666665 | 215.20333333333332 |
| VS Unisystem | vsnes.cpp | True | suprmrio | Vs. Super Mario Bros. (set SM4-4 E) | good | good | 1804.7233333333334 | 986.7566666666667 |
| WGP Hardware | wgp.cpp | True | wgp | World Grand Prix (World) | preliminary | preliminary | 926.9466666666666 | 542.36 |
| Wheels & Fire Hardware | wheelfir.cpp | True | wheelfir | Wheels & Fire | imperfect | good | 876.19 | 465.84000000000003 |
| Williams 6809 Hardware | williams.cpp | True | defender | Defender (Red label) | good | good | 4646.636666666666 | 2866.5733333333333 |
| World Rally Hardware | wrally.cpp | True | wrally | World Rally (Version 1.0, Checksum 0E56) | good | good | 790.7866666666666 | 432.8066666666667 |
| XaviX plug & plays | xavix.cpp | False | namcons1 | Let's! TV Play Classic - Namco Nostalgia 1 (Japan) | imperfect | good | 257.11333333333334 | 174.35333333333332 |
| Yun Sung 16-bit Hardware | yunsun16.cpp | True | bombkick | Bomb Kick (set 1) | good | good | 2262.18 | 1161.6766666666667 |
| Zaxxon Hardware | zaxxon.cpp | True | zaxxon | Zaxxon (set 1, rev D) | imperfect | good | 7083.306666666666 | 4007.2 |