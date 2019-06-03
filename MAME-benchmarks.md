This should help with using the skipped_source_files argument, I guess. I think that was the idea of me doing this in the first place.

Generated using this: https://gist.github.com/Zowayix/95f83946c5170d0c8f2359e74c9d3dab

The games here are selected to test every possible arcade system in the most practical and demanding way possible; so if some arcade system has multiple games but one has a long boot process and one doesn't, we go with the second one; or if a game has more action or 3D rendering going on in the attract mode, it would be more demanding to benchmark and so we go with that one. We also go with games that work over games that don't or are imperfect, and games that work imperfectly over games that don't work at all, and parent sets over child sets (unless the parent sets don't work as well). Well, sometimes I just benchmark what I feel like.

Note that the "Is arcade" column is just a quick check that the machine has coin slots (because I don't want to fill that out manually), so it may be inaccurate. The names of the arcade systems might also be inaccurate, I just get the info from places.

All tests are from MAME 0.210, which is compiled from each system (except System C, which is incapable of compiling things itself so it was compiled by System B but with -mtune=btver1 -march=btver1) with these parameters:  
`make NOWERROR='1' OPTIMIZE='3' TOOLS='1' ARCHOPTS='-flifetime-dse=1 -mtune=native -march=native -fomit-frame-pointer' -j2`  
(I don't even know if this is a good way to compile for optimized performance but it seemed like a good idea at the time)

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

System C (Toshiba NB-550D):  
CPU - AMD C-50 @ 1 GHz  
OS - Lubuntu 19.04  
RAM - 4GB (1x4GB) DDR3 @ 1066 MHz  
Graphics - Integrated HD 6250  

TODO: Update with System C's benchmark results, once those are finally finished

| System | Source file | Is arcade | Machine name | Machine fullname | Machine overall status | Machine emulation status | System A | System B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arcadia System | arsystems.cpp | True | ar_rdwr | RoadWars (Arcadia, V 2.3) | good | good | 644.2433333333333 | 371.43 |
| Aristocrat MK5 | aristmk5.cpp | True | chickna5 | Chicken (0100351V, NSW/ACT) | imperfect | good | 430.74333333333334 | 296.25333333333333 |
| Arkanoid Hardware | arkanoid.cpp | True | arkanoid | Arkanoid (World, older) | good | good | 5309.0 | 3120.19 |
| Armed Formation Hardware | armedf.cpp | True | armedf | Armed Formation | good | good | 2137.79 | 1440.46 |
| Art & Magic Hardware | artmagic.cpp | True | cheesech | Cheese Chase | good | good | 1279.0166666666667 | 891.64 |
| Astrocade | astrocde.cpp | True | robby | The Adventures of Robby Roto! | good | good | 2547.4933333333333 | 1751.4266666666667 |
| Atari 8-bit computers | atari400.cpp | False | xegs | Atari XE Game System | imperfect | good | 1533.92 | 1099.9966666666667 |
| Atari CoJag | jaguar.cpp | True | area51 | Area 51 (R3000) | good | good | 624.8866666666667 | 366.11 |
| Atari G1 | atarig1.cpp | True | hydra | Hydra | good | good | 1359.1633333333334 | 953.9766666666667 |
| Atari G42 | atarig42.cpp | True | guardian | Guardians of the 'Hood | good | good | 1133.9933333333333 | 755.68 |
| Atari GX2 | atarigx2.cpp | True | motofren | Moto Frenzy | good | good | 932.2633333333333 | 614.8 |
| Atari System 1 | atarisy1.cpp | True | indytemp | Indiana Jones and the Temple of Doom (set 1) | good | good | 1257.8066666666666 | 862.8766666666667 |
| Atari System 2 | atarisy2.cpp | True | 720 | 720 Degrees (rev 4) | good | good | 932.1266666666667 | 624.9533333333334 |
| Atari System 4 | atarisy4.cpp | False | airrace | Air Race (prototype) | imperfect | good | 923.5066666666667 | 618.86 |
| ATILLA Video System | policetr.cpp | True | policetr10 | Police Trainer (Rev 1.0) | good | good | 173.00333333333333 | 104.26 |
| Atomiswave | naomi.cpp | True | dolphin | Dolphin Blue | preliminary | preliminary | 53.526666666666664 | 36.083333333333336 |
| Backfire! Hardware | backfire.cpp | True | backfire | Backfire! (Japan, set 1) | good | good | 1212.38 | 623.0333333333333 |
| Bally/Sente SAC-1 | balsente.cpp | True | nstocker | Night Stocker (10/6/86) | good | good | 544.5733333333334 | 399.93333333333334 |
| Battle Rangers Hardware | battlera.cpp | True | battlera | Battle Rangers (World) | imperfect | good | 287.68 | 251.87666666666667 |
| Battletoads Hardware | btoads.cpp | True | btoads | Battletoads | good | good | 656.7633333333333 | 395.24666666666667 |
| Bemani DJ Main | djmain.cpp | True | bm1stmix | beatmania (ver JA-B) | good | good | 2211.51 | 1305.0033333333333 |
| Billiard Academy Real Break Hardware | realbrk.cpp | True | realbrk | Billiard Academy Real Break (Europe) | imperfect | good | 2214.9266666666667 | 1300.2233333333334 |
| Bishi Bashi Champ Hardware | bishi.cpp | True | bishi | Bishi Bashi Championship Mini Game Senshuken (ver JAA, 3 Players) | imperfect | good | 1815.59 | 1384.8300000000002 |
| Brezzasoft Crystal System | crystal.cpp | True | topbladv | Top Blade V | good | good | 509.38666666666666 | 325.83 |
| BurgerTime Hardware | btime.cpp | True | btime | Burger Time (Data East set 1) | good | good | 3178.37 | 2249.8333333333335 |
| Cave 68K Hardware | cave.cpp | True | donpachi | DonPachi (US) | good | good | 1754.1233333333332 | 1133.3533333333332 |
| Cave CV1000B | cv1k.cpp | True | mushitam | Puzzle! Mushihime-Tama (2005/09/09.MASTER VER) | imperfect | good | 1479.6266666666666 | 938.4499999999999 |
| Cedar Magnet System | cedar_magnet.cpp | True | mag_exzi | Exzisus (EX 1.0, Magnet System) | imperfect | good | 591.0933333333334 | 448.27666666666664 |
| Century CVS System | cvs.cpp | True | radarzon | Radar Zone | imperfect | good | 1566.19 | 864.44 |
| Cinematronics Vector Hardware | cinemat.cpp | True | armora | Armor Attack | imperfect | good | 5607.22 | 3434.646666666667 |
| Cisco Heat Hardware | cischeat.cpp | True | bigrun | Big Run (11th Rallye version) | good | good | 717.5733333333334 | 479.49333333333334 |
| Cool Pool Hardware | coolpool.cpp | True | coolpool | Cool Pool | good | good | 1281.4333333333334 | 788.37 |
| CPS-1 | cps1.cpp | True | sf2 | Street Fighter II: The World Warrior (World 910522) | good | good | 2063.0533333333333 | 1365.56 |
| CPS-2 | cps2.cpp | True | mvsc | Marvel Vs. Capcom: Clash of Super Heroes (Euro 980123) | good | good | 1424.9466666666667 | 927.1466666666666 |
| CPS-3 | cps3.cpp | True | jojobane | JoJo's Bizarre Adventure (Euro 990927, NO CD) | imperfect | good | 1122.4466666666667 | 778.9933333333333 |
| Craft (Atmega88 demoscene prod) | craft.cpp | False | craft | Craft | preliminary | preliminary | 232.45666666666668 | 173.45666666666665 |
| Crazy Climber Hardware | cclimber.cpp | True | cclimber | Crazy Climber (US set 1) | good | good | 3457.9 | 2664.2533333333336 |
| Cubo CD32 | cubo.cpp | True | cndypuzl | Candy Puzzle (v1.0) | imperfect | good | 415.02 | 263.44 |
| Data East 16-bit Hardware | dec0.cpp | True | baddudes | Bad Dudes vs. Dragonninja (US) | good | good | 957.19 | 651.3966666666666 |
| Data East 32-bit Hardware | deco32.cpp | True | dragngun | Dragon Gun (US) | imperfect | good | 895.4833333333333 | 513.29 |
| Data East 8-bit Hardware | dec8.cpp | True | lastmisn | Last Mission (World revision 8) | good | good | 1656.38 | 1126.2466666666667 |
| Data East MLC System | deco_mlc.cpp | True | avengrgs | Avengers In Galactic Storm (US/Europe 1.0) | imperfect | good | 1213.8366666666666 | 850.5833333333334 |
| Deco 156 | deco156.cpp | True | hvysmsh | Heavy Smash (Europe version -2) | good | good | 637.7900000000001 | 295.17 |
| Deco Casette | decocass.cpp | True | cbtime | Burger Time (DECO Cassette) (US) | good | good | 3367.42 | 2269.6466666666665 |
| Deco Simple 156 | simpl156.cpp | True | joemacr | Joe & Mac Returns (World, Version 1.1, 1994.05.27) | good | good | 3630.65 | 2095.81 |
| Destiny Hardware | deshoros.cpp | True | destiny | Destiny - The Fortuneteller (USA) | preliminary | preliminary | 5799.366666666667 | 3627.9366666666665 |
| dgPIX VRender0 | dgpix.cpp | True | kdynastg | King of Dynast Gear (version 1.8) | preliminary | good | 348.89666666666665 | 223.49333333333334 |
| Don Don Lover Hardware | ddenlovr.cpp | True | mmpanic | Monkey Mole Panic (USA) | good | good | 1367.02 | 906.7666666666667 |
| Donkey Kong Hardware | dkong.cpp | True | dkong | Donkey Kong (US set 1) | good | good | 3201.7633333333333 | 2108.8733333333334 |
| Enerdyne Technologies Trivia Hardware | ettrivia.cpp | True | promutrv | Progressive Music Trivia (Question set 1) | good | good | 3222.78 | 2510.3066666666664 |
| Entex Select-a-Game | hh_hmcs40.cpp | False | sag_bb4 | Select-A-Game: Baseball 4 | good | good | 19733.266666666666 | 11686.993333333334 |
| Eolith 16-bit Hardware | eolith16.cpp | True | klondkp | KlonDike+ | good | good | 230.62333333333333 | 154.20666666666668 |
| Eolith Ghost | ghosteo.cpp | True | bballoon | BnB Arcade | imperfect | good | 71.71333333333332 | 51.52 |
| Eolith Gradation 2D System | eolith.cpp | True | ironfort | Iron Fortress | imperfect | good | 298.77666666666664 | 197.51333333333332 |
| Eolith Vega | vegaeo.cpp | True | crazywar | Crazy War | imperfect | good | 461.3333333333333 | 283.9433333333333 |
| Erotictac Hardware | ertictac.cpp | True | ertictac | Erotictac/Tactic | imperfect | good | 654.6766666666667 | 429.63 |
| ESD 16-bit Hardware | esd16.cpp | True | jumppop | Jumping Pop (set 1) | good | good | 1883.61 | 1104.7766666666666 |
| Exidy 440 | exidy440.cpp | True | chiller | Chiller (version 3.0) | good | good | 4962.26 | 2959.923333333333 |
| Exidy Max-a-Flex | maxaflex.cpp | True | mf_bdash | Boulder Dash (Max-A-Flex) | good | good | 1571.7433333333333 | 1108.3033333333333 |
| Exidy Universal Game Board v1 | circus.cpp | True | circus | Circus / Acrobat TV | imperfect | good | 9662.013333333334 | 6674.78 |
| Exidy Universal Game Board v2 | exidy.cpp | True | hardhat | Hard Hat | good | good | 2400.2333333333336 | 1624.6633333333334 |
| FACE Linda | mcatadv.cpp | True | mcatadv | Magical Cat Adventure | good | good | 1467.9666666666667 | 916.9566666666667 |
| Famiclone VTxx plug & plays | nes_vt.cpp | False | vgpocket | VG Pocket (VG-2000) | preliminary | good | 884.8 | 645.79 |
| F-E1-32 | f-32.cpp | True | mosaicf2 | Mosaic (F2 System) | good | good | 388.9533333333333 | 250.24 |
| Final Crash Hardware | fcrash.cpp | True | sf2mdt | Street Fighter II': Magic Delta Turbo (bootleg, set 1) | imperfect | good | 1687.5366666666666 | 1112.7133333333334 |
| Fun World Series 7000 | funworld.cpp | True | lluck3x3 | Lucky Lady (3x3 deal) | good | good | 2819.213333333333 | 2036.95 |
| Fuuki FG-2 | fuukifg2.cpp | True | pbancho | Gyakuten!! Puzzle Bancho (Japan) | good | good | 1437.1366666666668 | 919.2233333333334 |
| Fuuki FG-3 | fuukifg3.cpp | True | asurabld | Asura Blade - Sword of Dynasty (Japan) | imperfect | good | 777.1533333333333 | 461.8 |
| Gaelco 3D Hardware | gaelco3d.cpp | True | surfplnt | Surf Planet (Version 4.1) | imperfect | good | 192.04 | 91.34 |
| Gaelco CG-1V-GAE1 | gaelco2.cpp | True | aligator | Alligator Hunt (World, protected) | good | good | 989.4833333333333 | 716.54 |
| Gaelco Hardware | gaelco.cpp | True | biomtoy | Biomechanical Toy (Ver. 1.0.1885) | good | good | 2563.29 | 1723.3566666666668 |
| Galaga Hardware | galaga.cpp | True | galaga | Galaga (Namco rev. B) | imperfect | good | 4242.123333333333 | 2620.04 |
| Galaxian Hardware | galaxian.cpp | True | galaxian | Galaxian (Namco set 1) | good | good | 2281.6833333333334 | 1900.7733333333333 |
| Game Plan Hardware | gameplan.cpp | True | challeng | Challenger | good | good | 3602.306666666667 | 2640.0333333333333 |
| Game & Watch | hh_sm510.cpp | False | gnw_fire | Game & Watch: Fire (wide screen) | good | good | 1147.3533333333332 | 898.6866666666666 |
| Go! Go! Connie Hardware | ggconnie.cpp | True | ggconnie | Go! Go! Connie chan Jaka Jaka Janken | preliminary | preliminary | 248.39333333333335 | 194.37666666666667 |
| Gottlieb Hardware | gottlieb.cpp | True | krull | Krull | good | good | 4179.993333333333 | 2659.383333333333 |
| Greyhound Electronics Hardware | gei.cpp | True | bigjoke | The Big Joke (Version 0.00) | imperfect | good | 10659.789999999999 | 5946.383333333333 |
| G-Stream G2020 Hardware | gstream.cpp | True | gstream | G-Stream G2020 | good | good | 564.5233333333333 | 351.5566666666667 |
| GTI Club Hardware | gticlub.cpp | True | slrasslt | Solar Assault (ver UAA) | imperfect | good | 300.1 | 191.3 |
| Hang-On Hardware | segahang.cpp | True | hangon | Hang-On (Rev A) | good | good | 1115.0133333333333 | 737.8033333333333 |
| Hard Drivin' Hardware | harddriv.cpp | True | harddriv | Hard Drivin' (cockpit, rev 7) | good | good | 504.49333333333334 | 329.08 |
| Home Data Hardware | homedata.cpp | True | battlcry | Battlecry (Version E) | imperfect | good | 1067.0733333333333 | 774.6333333333333 |
| Hyper Neo Geo 64 | hng64.cpp | True | xrally | Xtreme Rally / Off Beat Racer! | preliminary | preliminary | 172.9 | 113.53333333333333 |
| IBM PC-XT | pcxt.cpp | True | tetriskr | Tetris (Korean bootleg of Mirrorsoft PC-XT Tetris) | imperfect | good | 122.92666666666666 | 74.20666666666666 |
| IGS011 Blitter Based Hardware | igs011.cpp | True | drgnwrld | Dragon World (World, V040O) | good | good | 1652.7733333333333 | 1100.9666666666667 |
| Incredible Technologies 32-bit Blitter Hardware | itech32.cpp | True | bloodstm | Blood Storm (v2.22) | good | good | 1388.5366666666666 | 926.1466666666666 |
| Incredible Technologies 8-bit Blitter Hardware | itech8.cpp | True | ninclown | Ninja Clowns (27 oct 91) | good | good | 1563.8866666666668 | 1041.0966666666666 |
| Incredible Technologies Eagle | iteagle.cpp | True | carnking | Carnival King (v1.00.11) | good | good | 165.62 | 94.62666666666667 |
| Irem M107 | m107.cpp | True | airass | Air Assault (World) | good | good | 730.4966666666667 | 456.83 |
| Irem M10 | m10.cpp | True | ipminvad | IPM Invader | imperfect | good | 5791.743333333333 | 4438.766666666666 |
| Irem M52 | m52.cpp | True | mpatrol | Moon Patrol | good | good | 4092.4100000000003 | 2683.076666666667 |
| Irem M62 | m62.cpp | True | ldrun | Lode Runner (set 1) | imperfect | good | 522.7566666666667 | 357.9766666666667 |
| Irem M63 | m63.cpp | True | wilytowr | Wily Tower | good | good | 5559.536666666667 | 3472.226666666667 |
| Irem M72 | m72.cpp | True | rtype | R-Type (World) | good | good | 2108.5233333333335 | 1310.73 |
| Irem M75 | vigilant.cpp | True | kikcubic | Meikyu Jima (Japan) | good | good | 3095.5666666666666 | 2053.4533333333334 |
| Irem M90 | m90.cpp | True | bbmanw | Bomber Man World / New Dyna Blaster - Global Quest | good | good | 1999.9 | 1285.8866666666668 |
| Irem M92 | m92.cpp | True | bmaster | Blade Master (World) | good | good | 999.9133333333333 | 616.9866666666667 |
| Jaleco Mega System 1 | megasys1.cpp | True | avspirit | Avenging Spirit | good | good | 1746.0333333333333 | 1194.7066666666667 |
| Jaleco Mega System 32 | ms32.cpp | True | gratia | Gratia - Second Earth (ver 1.0, 92047-01 version) | imperfect | good | 520.48 | 334.68666666666667 |
| Kaneko 16-bit Hardware | kaneko16.cpp | True | bonkadv | B.C. Kid / Bonk's Adventure / Kyukyoku!! PC Genjin | good | good | 1444.2833333333333 | 879.3833333333333 |
| Kaneko EXPRO-02 | expro02.cpp | True | missw96 | Miss World '96 (Nude) (C-3000A PCB, set 1) | good | good | 3128.3966666666665 | 2024.4766666666667 |
| Kaneko Super Nova System | suprnova.cpp | True | cyvern | Cyvern - The Dragon Weapons (US) | imperfect | good | 1080.0033333333333 | 752.0066666666667 |
| Killer Instinct Hardware | kinst.cpp | True | kinst | Killer Instinct | good | good | 703.2933333333333 | 351.23333333333335 |
| Konami GQ | konamigq.cpp | True | cryptklr | Crypt Killer (GQ420 UAA) | imperfect | good | 230.85333333333332 | 124.04333333333334 |
| Konami GV | konamigv.cpp | True | simpbowl | Simpsons Bowling (GQ829 UAA) | imperfect | good | 547.63 | 229.57666666666665 |
| Konami GX | konamigx.cpp | True | fantjour | Fantastic Journey (ver EAA) | imperfect | good | 276.4266666666667 | 162.44 |
| Konami Hornet | hornet.cpp | True | gradius4 | Gradius IV: Fukkatsu (ver JAC) | imperfect | good | 241.96333333333334 | 145.86333333333332 |
| Konami M2 | konamim2.cpp | True | polystar | Tobe! Polystars (ver JAA) | imperfect | good | 45.03333333333333 | 30.763333333333332 |
| Konami NWK-TR | nwk-tr.cpp | True | thrilld | Thrill Drive (JAE) | imperfect | good | 139.30666666666667 | 80.55333333333333 |
| Konami System 573 | ksys573.cpp | True | hyperbbc | Hyper Bishi Bashi Champ (GQ876 VER. EAA) | imperfect | good | 510.75666666666666 | 259.81333333333333 |
| Konami Twin 16 | twin16.cpp | True | vulcan | Vulcan Venture (New) | good | good | 1483.0433333333333 | 935.1899999999999 |
| Konami Ultra Sports | ultrsprt.cpp | True | fiveside | Five a Side Soccer (ver UAA) | good | good | 1008.1566666666668 | 594.4833333333333 |
| Konami ZR107 | zr107.cpp | True | jetwave | Jet Wave (EAB, Euro v1.04) | imperfect | good | 218.49666666666667 | 159.89666666666668 |
| Leland Hardware | leland.cpp | True | offroad | Ironman Ivan Stewart's Super Off-Road (rev 4) | good | good | 873.0600000000001 | 609.3533333333334 |
| Lethal Justice Hardware | lethalj.cpp | True | lethalj | Lethal Justice (Version 2.3) | good | good | 2759.2166666666667 | 1923.3333333333333 |
| Liberation Hardware | liberate.cpp | True | liberate | Liberation | good | good | 2073.963333333333 | 1450.9366666666667 |
| Limenko Power System 2 | limenko.cpp | True | dynabomb | Dynamite Bomber (Korea, Rev 1.5) | imperfect | good | 503.87666666666667 | 322.36333333333334 |
| Master System | sms.cpp | False | sms | Master System II | good | good | 1992.6 | 1348.2633333333333 |
| Mattel Juice Box | juicebox.cpp | False | juicebox | Juice Box | good | good | 137.89333333333335 | 88.56666666666666 |
| Meadows S2650 Hardware | meadows.cpp | True | deadeye | Dead Eye | good | good | 20987.206666666665 | 13726.846666666666 |
| Mega Drive Bootleg | megadriv_acbl.cpp | True | aladmdb | Aladdin (bootleg of Japanese Megadrive version) | good | good | 1018.81 | 669.7633333333333 |
| Megadrive-on-a-chip Plug & Plays | megadriv_rad.cpp | False | rad_gen1 | Genesis Collection Volume 1 (Radica, Arcade Legends) (USA) | good | good | 1102.37 | 738.0233333333333 |
| Mega-Play | megaplay.cpp | True | mp_sonic | Sonic The Hedgehog (Mega Play) | preliminary | preliminary | 544.16 | 367.0866666666667 |
| Mega-Tech | megatech.cpp | True | mt_sonic | Sonic The Hedgehog (Mega-Tech, set 1) | preliminary | preliminary | 491.71 | 340.5966666666667 |
| Metro Hardware | metro.cpp | True | balcube | Bal Cube | good | good | 1006.5233333333333 | 633.9933333333333 |
| Microprose 3D Hardware | micro3d.cpp | True | botss | Battle of the Solar System (rev. 1.1a 7/23/92) | imperfect | good | 274.97333333333336 | 155.58666666666667 |
| Midway 8080 Black & White Hardware | mw8080bw.cpp | True | invaders | Space Invaders / Space Invaders M | good | good | 7446.42 | 4337.416666666667 |
| Midway Atlantis | atlantis.cpp | True | mwskins | Skins Game (1.06) | preliminary | preliminary | 141.03666666666666 | 88.02 |
| Midway MCR-1/MCR-2 | mcr.cpp | True | tron | Tron (8/9) | good | good | 4081.456666666667 | 2442.5533333333333 |
| Midway MCR-3 | mcr3.cpp | True | spyhunt | Spy Hunter | good | good | 1418.9966666666667 | 809.58 |
| Midway MCR-68k | mcr68.cpp | True | blasted | Blasted | good | good | 2385.5 | 1228.7233333333334 |
| Midway Seattle | seattle.cpp | True | sfrush | San Francisco Rush (boot rom L 1.0) | good | good | 196.68333333333334 | 96.81666666666666 |
| Midway T-Unit | midtunit.cpp | True | mk | Mortal Kombat (rev 5.0 T-Unit 03/19/93) | good | good | 1186.8700000000001 | 641.38 |
| Midway Vegas | vegas.cpp | True | sf2049 | San Francisco Rush 2049 | good | good | 125.66666666666667 | 68.8 |
| Midway V-Unit | midvunit.cpp | True | crusnusa | Cruis'n USA (rev L4.1) | good | good | 316.65 | 140.60666666666668 |
| Midway Wolf Unit | midwunit.cpp | True | rmpgwt | Rampage: World Tour (rev 1.3) | good | good | 651.4233333333333 | 274.64 |
| Midway X-Unit | midxunit.cpp | True | revx | Revolution X (rev 1.0 6/16/94) | good | good | 655.98 | 273.74666666666667 |
| Midway Y-Unit | midyunit.cpp | True | narc | Narc (rev 7.00) | good | good | 841.6533333333333 | 472.87333333333333 |
| Midway Zeus | midzeus.cpp | True | invasnab | Invasion - The Abductors (version 5.0) | imperfect | good | 297.9233333333333 | 144.10999999999999 |
| Namco Anniversary | 20pacgal.cpp | True | 20pacgal | Ms. Pac-Man/Galaga - 20th Anniversary Class of 1981 Reunion (V1.08) | imperfect | good | 981.5333333333333 | 588.15 |
| Namco NA-1 | namcona1.cpp | True | tinklpit | Tinkle Pit (Japan) | good | good | 605.6633333333333 | 336.62333333333333 |
| Namco NA-2 | namcona1.cpp | True | emeralda | Emeraldia (World) | good | good | 675.5966666666667 | 404.94 |
| Namco System 11 | namcos11.cpp | True | tekken | Tekken (World, TE2/VER.C) | imperfect | good | 434.3466666666667 | 208.70333333333332 |
| Namco System 12 | namcos12.cpp | True | ehrgeiz | Ehrgeiz (World, EG2/VER.A) | imperfect | good | 178.70666666666668 | 103.49333333333334 |
| Namco System 16 Universal | toypop.cpp | True | liblrabl | Libble Rabble | good | good | 2091.46 | 1393.8666666666668 |
| Namco System 1 | namcos1.cpp | True | pacmania | Pac-Mania | good | good | 928.8166666666666 | 591.9266666666666 |
| Namco System 21 | namcos21_c67.cpp | True | aircomb | Air Combat (AC2, US) | preliminary | preliminary | 153.50333333333333 | 90.39 |
| Namco System 22 | namcos22.cpp | True | timecris | Time Crisis (Rev. TS2 Ver.B, World) | imperfect | good | 253.84666666666666 | 149.77333333333334 |
| Namco System 23 | namcos23.cpp | True | timecrs2 | Time Crisis II (US, TSS3 Ver. B) | preliminary | preliminary | 106.83333333333333 | 68.29666666666667 |
| Namco System 2 | namcos2.cpp | True | luckywld | Lucky & Wild | good | good | 537.4166666666666 | 358.98 |
| Namco System FL | namcofl.cpp | True | finalapr | Final Lap R (Rev. B) | good | good | 413.50666666666666 | 234.87 |
| Namco System NB-1 | namconb1.cpp | True | outfxies | The Outfoxies (World, OU2) | good | good | 407.59333333333336 | 237.94 |
| Namco System ND-1 | namcond1.cpp | True | ncv1 | Namco Classic Collection Vol.1 | imperfect | good | 607.94 | 384.68666666666667 |
| Naomi | naomi.cpp | True | crzytaxi | Crazy Taxi | preliminary | preliminary | 59.51333333333333 | 40.77 |
| Nemesis Hardware | nemesis.cpp | True | nemesis | Nemesis (ROM version) | good | good | 1263.7 | 823.27 |
| Neo-Geo | neogeo.cpp | True | mslugx | Metal Slug X - Super Vehicle-001 (NGM-2500 ~ NGH-2500) | good | good | 990.23 | 712.61 |
| Newer Seta Hardware | seta2.cpp | True | penbros | Penguin Brothers (Japan) | good | good | 1244.53 | 804.7233333333334 |
| Newer Toaplan Hardware | toaplan2.cpp | True | kbash | Knuckle Bash | good | good | 1145.32 | 744.4466666666667 |
| Nintendo 8080 Hardware | n8080.cpp | True | sheriff | Sheriff | good | good | 7751.163333333334 | 4266.723333333333 |
| Nintendo Super System | nss.cpp | True | nss_fzer | F-Zero (Nintendo Super System) | preliminary | preliminary | 443.8 | 329.8566666666667 |
| NMK 16-bit Hardware | nmk16.cpp | True | bjtwin | Bombjack Twin (set 1) | good | good | 3550.8033333333333 | 2179.28 |
| Out Run Hardware | segaorun.cpp | True | outrun | Out Run (sitdown/upright, Rev B) | good | good | 702.92 | 509.47 |
| Pac-Man Hardware | pacman.cpp | True | pacman | Pac-Man (Midway) | good | good | 11428.706666666667 | 6599.5233333333335 |
| PCI PC | pcipc.cpp | False | pcipc | Sandbox PCI PC (440HX) | preliminary | good | 72.17666666666666 | 45.596666666666664 |
| Philips CD-i based hardware | cdi.cpp | True | quizard | Quizard (v1.8) | preliminary | good | 565.9066666666666 | 316.25333333333333 |
| Photon IK-3 | photon2.cpp | True | black | Czernyj Korabl (Arcade bootleg of ZX Spectrum 'Blackbeard') | good | good | 8532.476666666666 | 4274.293333333333 |
| Photon System | photon.cpp | True | phtetris | Tetris (Photon System) | good | good | 13002.46 | 6573.546666666667 |
| PlayChoice-10 | playch10.cpp | True | pc_smb | Super Mario Bros. (PlayChoice-10) | good | good | 1861.4066666666668 | 1134.6633333333334 |
| Playmark Hardware | playmark.cpp | True | excelsr | Excelsior (set 1) | good | good | 1350.0133333333333 | 669.6666666666666 |
| PolyGame Master 2 | pgm2.cpp | True | ddpdojt | DoDonPachi Dai-Ou-Jou Tamashii (V201, China) | good | good | 694.3866666666667 | 427.12 |
| PolyGame Master | pgm.cpp | True | ddp3 | DoDonPachi III (World, 2002.05.15 Master Ver) | imperfect | good | 695.5133333333333 | 435.55 |
| Pong Hardware | pong.cpp | True | rebound | Rebound (Rev B) [TTL] | good | good | 111.63666666666667 | 79.12 |
| Psikyo Hardware | psikyo.cpp | True | btlkroad | Battle K-Road | good | good | 970.3100000000001 | 621.6733333333333 |
| Psikyo PS3 | psikyosh.cpp | True | soldivid | Sol Divide - The Sword Of Darkness | good | good | 1765.2733333333333 | 1357.54 |
| Psikyo PS4 | psikyo4.cpp | True | loderndf | Lode Runner - The Dig Fight (ver. B) | good | good | 2075.133333333333 | 1619.1633333333334 |
| Psikyo PS5 | psikyosh.cpp | True | tgm2p | Tetris the Absolute The Grand Master 2 Plus | good | good | 1486.76 | 1083.54 |
| Qix Hardware | qix.cpp | True | qix | Qix (Rev 2) | good | good | 974.2933333333333 | 702.6233333333333 |
| Raiden 2 Hardware | raiden2.cpp | True | raiden2 | Raiden II (US, set 1) | good | good | 635.6533333333333 | 458.16 |
| Rally-X Hardware | rallyx.cpp | True | rallyx | Rally X (32k Ver.?) | imperfect | good | 9787.44 | 6439.06 |
| R-Zone | rzone.cpp | False | rzbatfor | R-Zone: Batman Forever | good | good | 2198.1433333333334 | 1796.4233333333334 |
| Scramble Hardware | scramble.cpp | True | cavelon | Cavelon | good | good | 5522.71 | 3359.98 |
| See See Find Out Hardware | ssfindo.cpp | True | ppcar | Pang Pang Car | preliminary | good | 118.22 | 84.68333333333334 |
| Sega G-80 Raster | segag80r.cpp | True | 005 | 005 | imperfect | good | 4905.9766666666665 | 3595.4133333333334 |
| Sega G-80 Vector | segag80v.cpp | True | spacfury | Space Fury (revision C) | imperfect | good | 5420.116666666667 | 3466.7066666666665 |
| Sega Model 1 | model1.cpp | True | vr | Virtua Racing | good | good | 205.21 | 136.80666666666667 |
| Sega Model 2 | model2.cpp | True | daytona | Daytona USA (Japan, Revision A) | preliminary | preliminary | 147.37 | 102.64333333333333 |
| Sega Model 3 | model3.cpp | True | bass | Sega Bass Fishing | preliminary | preliminary | 55.089999999999996 | 39.54333333333333 |
| Sega SG-1000 | sg1000a.cpp | True | chboxing | Champion Boxing | good | good | 3542.903333333333 | 2207.44 |
| Sega ST-V | stv.cpp | True | diehard | Die Hard Arcade (UET 960515 V1.000) | imperfect | good | 104.06666666666666 | 59.73 |
| Sega System 1 | system1.cpp | True | 4dwarrio | 4-D Warriors (315-5162) | good | good | 1677.1466666666668 | 857.24 |
| Sega System 16A | segas16a.cpp | True | alexkidd | Alex Kidd: The Lost Stars (set 2, unprotected) | good | good | 1952.6733333333334 | 944.6766666666666 |
| Sega System 16B | segas16b.cpp | True | aliensyn | Alien Syndrome (set 4, System 16B, unprotected) | good | good | 1658.5066666666667 | 775.4666666666666 |
| Sega System 18 | segas18.cpp | True | mwalk | Michael Jackson's Moonwalker (World) (FD1094/8751 317-0159) | good | good | 634.1666666666666 | 301.78333333333336 |
| Sega System 24 | segas24.cpp | True | hotrod | Hot Rod (World, 3 Players, Turbo set 1, Floppy Based) | good | good | 980.1066666666667 | 493.18666666666667 |
| Sega System 2 | system1.cpp | True | choplift | Choplifter (8751 315-5151) | good | good | 1321.7933333333333 | 618.3333333333334 |
| Sega System 32 | segas32.cpp | True | radm | Rad Mobile (World) | imperfect | good | 473.76666666666665 | 250.29666666666668 |
| Sega System C2 | segac2.cpp | True | puyopuy2 | Puyo Puyo 2 (Japan) | good | good | 1048.9133333333334 | 574.3666666666667 |
| Sega System E | segae.cpp | True | tetrisse | Tetris (Japan, System E) | good | good | 1184.06 | 720.1133333333333 |
| Sega System H1 | coolridr.cpp | True | coolridr | Cool Riders | imperfect | good | 357.11333333333334 | 182.34 |
| Sega UFO Board | segaufo.cpp | True | newufo | New UFO Catcher (standard) | preliminary | good | 3294.3866666666668 | 1685.7066666666667 |
| Sega X-Board | segaxbd.cpp | True | abcop | A.B. Cop (World) (FD1094 317-0169b) | good | good | 985.9166666666666 | 572.1133333333333 |
| Sega Y-Board | segaybd.cpp | True | rchase | Rail Chase (World) | good | good | 636.3233333333333 | 413.28 |
| Seibu SPI | seibuspi.cpp | True | rdft | Raiden Fighters (Germany) | imperfect | good | 791.6366666666667 | 544.6366666666667 |
| Semicom 68020 Hardware | dreamwld.cpp | True | dreamwld | Dream World | good | good | 1170.3833333333334 | 707.6166666666667 |
| Seta Aleck64 | aleck64.cpp | True | starsldr | Star Soldier: Vanishing Earth | imperfect | good | 79.53 | 34.406666666666666 |
| Seta Hardware | seta.cpp | True | msgundam | Mobile Suit Gundam | good | good | 1974.8 | 1269.0133333333333 |
| Seta ST-0016 Based Hardware | simple_st0016.cpp | True | nratechu | Neratte Chu | good | good | 2104.9866666666667 | 1299.3033333333333 |
| Sigma B-98 | sigmab98.cpp | True | pepsiman | PEPSI Man | good | good | 3286.67 | 2210.366666666667 |
| Slap Shot Hardware | slapshot.cpp | True | opwolf3 | Operation Wolf 3 (World) | good | good | 990.05 | 650.0666666666667 |
| SNES Bootleg | snesb.cpp | True | ffight2b | Final Fight 2 (SNES bootleg) | imperfect | good | 610.7466666666667 | 449.34333333333336 |
| SNK Alpha 68K Hardware | alpha68k.cpp | True | paddlema | Paddle Mania | good | good | 2756.4266666666667 | 1798.0866666666666 |
| SNK Hardware | snk.cpp | True | ikari | Ikari Warriors (US JAMMA) | good | good | 2618.4666666666667 | 1636.2066666666667 |
| Snow Bros Hardware | snowbros.cpp | True | cookbib2 | Cookie & Bibi 2 (set 1) | good | good | 2021.8433333333332 | 1322.4833333333333 |
| Sony ZN1/ZN2 | zn.cpp | True | raystorm | Ray Storm (Ver 2.06A) | imperfect | good | 167.07999999999998 | 96.01666666666667 |
| Space Invaders / Qix Silver Anniversary Edition Hardware | invqix.cpp | True | invqix | Space Invaders / Qix Silver Anniversary Edition (Ver. 2.03) | good | good | 580.5466666666666 | 257.32666666666665 |
| SSV | ssv.cpp | True | cairblad | Change Air Blade (Japan) | good | good | 894.0033333333333 | 556.5833333333334 |
| Status Trivia Hardware | statriv2.cpp | True | hangman | Hangman | good | good | 8685.656666666668 | 3375.6433333333334 |
| SunPlus plug & plays | vii.cpp | False | vii | Vii | imperfect | good | 442.9533333333333 | 257.7133333333333 |
| Super Casette Vision | scv.cpp | False | scv | Super Cassette Vision | imperfect | good | 9105.0 | 5428.5633333333335 |
| Taito Air System | taitoair.cpp | True | topland | Top Landing (World) | imperfect | good | 267.1766666666667 | 188.33666666666667 |
| Taito B System | taito_b.cpp | True | pbobble | Puzzle Bobble (Japan, B-System) | good | good | 1726.3233333333333 | 1147.3666666666668 |
| Taito F2 System | taito_f2.cpp | True | cameltry | Cameltry (US, YM2610) | good | good | 1340.3466666666666 | 909.4866666666667 |
| Taito F3 System | taito_f3.cpp | True | puchicar | Puchi Carat (Ver 2.02O 1997/10/29) | imperfect | good | 317.35 | 204.34666666666666 |
| Taito G-NET | taitogn.cpp | True | chaoshea | Chaos Heat (V2.09O 1998/10/02 17:00) | imperfect | good | 138.00333333333333 | 91.54666666666667 |
| Taito H System | taito_h.cpp | True | syvalion | Syvalion (Japan) | good | good | 1846.4366666666667 | 1200.7 |
| Taito JC | taitojc.cpp | True | dendego | Densha de GO! (Ver 2.2 J) | imperfect | good | 332.32 | 235.92666666666668 |
| Taito L System | taito_l.cpp | True | horshoes | American Horseshoes (US) | good | good | 3300.94 | 2119.24 |
| Taito O System | taito_o.cpp | False | parentj | Parent Jack (Japan) | preliminary | preliminary | 2012.4766666666667 | 1190.8333333333333 |
| Taito Power-JC | taitopjc.cpp | True | optiger | Operation Tiger (Ver 2.14 O) | preliminary | preliminary | 124.48 | 71.22666666666666 |
| Taito SJ | taitosj.cpp | True | alpine | Alpine Ski (set 1) | good | good | 2705.34 | 1790.98 |
| Taito X System | taito_x.cpp | True | ballbros | Balloon Brothers | good | good | 2330.6 | 1487.04 |
| Taito Z System | taito_z.cpp | True | racingb | Racing Beat (World) | imperfect | good | 810.23 | 452.05 |
| The NewZealand Story Hardware | tnzs.cpp | True | tnzs | The NewZealand Story (World, new version) (P0-043A PCB) | good | good | 786.7433333333333 | 536.2466666666667 |
| TIA-MC1 | tiamc1.cpp | True | kot | Kot-Rybolov | imperfect | good | 772.11 | 465.9866666666667 |
| Toaplan Hardware | toaplan1.cpp | True | zerowing | Zero Wing (2P set) | good | good | 1030.3333333333333 | 535.2166666666667 |
| Tournament Table Hardware | tourtabl.cpp | True | tourtabl | Tournament Table (set 1) | good | good | 1770.5066666666667 | 1082.34 |
| Tumble Pop Bootleg Hardware | tumbleb.cpp | True | metlsavr | Metal Saver | good | good | 1761.59 | 866.6733333333333 |
| TV test pattern generator | testpat.cpp | False | tp1985 | TV Test Pattern Generator 1985 | good | good | 86.25 | 50.44 |
| TX-1 Hardware | tx1.cpp | True | tx1 | TX-1 (World) | imperfect | good | 583.8266666666666 | 291.50333333333333 |
| Unico Hardware | unico.cpp | True | burglarx | Burglar X | good | good | 2164.77 | 993.86 |
| Vamp x1/2 Hardware | vamphalf.cpp | True | toyland | Toy Land Adventure | good | good | 1259.2033333333334 | 577.3366666666667 |
| Vectrex based hardware | vectrex.cpp | True | raaspec | Spectrum I+ | preliminary | preliminary | 2779.3133333333335 | 1413.1433333333334 |
| Vectrex | vectrex.cpp | False | vectrex | Vectrex | good | good | 2325.72 | 1216.2 |
| VIC Dual | vicdual.cpp | True | pulsar | Pulsar | imperfect | good | 6435.88 | 3358.4333333333334 |
| VS Unisystem | vsnes.cpp | True | suprmrio | Vs. Super Mario Bros. (set SM4-4 E) | good | good | 1801.8366666666666 | 1003.6 |
| Wheels & Fire Hardware | wheelfir.cpp | True | wheelfir | Wheels & Fire | imperfect | good | 868.82 | 451.00666666666666 |
| Williams 6809 Hardware | williams.cpp | True | defender | Defender (Red label) | good | good | 4588.416666666666 | 2462.6266666666666 |
| XaviX plug & plays | xavix.cpp | False | namcons1 | Let's! TV Play Classic - Namco Nostalgia 1 (Japan) | imperfect | good | 251.10999999999999 | 167.02 |
| Zaxxon Hardware | zaxxon.cpp | True | zaxxon | Zaxxon (set 1, rev D) | imperfect | good | 7076.986666666667 | 3869.2333333333336 |

Was not tested:  
Turret Tower: Requires pressing buttons to boot the game, so I can't really get a good benchmark out of it unless I used autoboot scripts I guess  
Atari GT: tmek20 isn't marked as non-working but it seems to hang MAME completely after a few seconds of being on the title screen
Konami NWK-TR: Crashed on me once, don't trust it