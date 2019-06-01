This should help with using the skipped_source_files argument, I guess. I think that was the idea of me doing this in the first place.

Generated using this: https://gist.github.com/Zowayix/95f83946c5170d0c8f2359e74c9d3dab

This script _could_ run the same benchmark multiple times and then average the results to be more accurate, but I didn't do that, because it would take too dang long.

The games here are selected to test every possible arcade system in the most practical and demanding way possible; so if some arcade system has multiple games but one has a long boot process and one doesn't, we go with the second one; or if a game has more action or 3D rendering going on in the attract mode, it would be more demanding to benchmark and so we go with that one. We also go with games that work over games that don't or are imperfect, and games that work imperfectly over games that don't work at all, and parent sets over child sets (unless the parent sets don't work as well).

All tests are from MAME 0.209, which is compiled from each system (except System C, which is incapable of compiling things itself so it was compiled by System B but with -mtune=btver1 -march=btver1) with these parameters:  
`make NOWERROR='1' OPTIMIZE='3' TOOLS='1' ARCHOPTS='-flifetime-dse=1 -mtune=native -march=native -fomit-frame-pointer' -j2`  
(I don't even know if this is a good way to compile for optimized performance but it seemed like a good idea at the time)

(Gonna update this with MAME 0.210 results once that's done running)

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

TODO: Update with System C's benchmark results

| System | Source file | Is arcade | Machine name | Machine fullname | Machine overall status | Machine emulation status | System A | System B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arcadia System | arsystems.cpp | True | ar_rdwr | RoadWars (Arcadia, V 2.3) | good | good | 678.54 | 374.57 |
| Aristocrat MK5 | aristmk5.cpp | True | chickna5 | Chicken (0100351V, NSW/ACT) | imperfect | good | 440.99 | 292.35 |
| Arkanoid Hardware | arkanoid.cpp | True | arkanoid | Arkanoid (World, older) | good | good | 5450.27 | 2543.77 |
| Armed Formation Hardware | armedf.cpp | True | armedf | Armed Formation | good | good | 3298.05 | 1877.83 |
| Art & Magic Hardware | artmagic.cpp | True | cheesech | Cheese Chase | good | good | 1326.11 | 790.58 |
| Astrocade | astrocde.cpp | True | robby | The Adventures of Robby Roto! | good | good | 2572.57 | 1546.03 |
| Atari 8-bit computers | atari400.cpp | False | xegs | Atari XE Game System | imperfect | good | 1564.08 | 1156.94 |
| Atari CoJag | jaguar.cpp | True | area51 | Area 51 (R3000) | good | good | 638.74 | 351.85 |
| Atari G1 | atarig1.cpp | True | hydra | Hydra | good | good | 1397.56 | 979.28 |
| Atari G42 | atarig42.cpp | True | guardian | Guardians of the 'Hood | good | good | 1183.16 | 757.1 |
| Atari GX2 | atarigx2.cpp | True | motofren | Moto Frenzy | good | good | 981.61 | 634.39 |
| Atari System 1 | atarisy1.cpp | True | indytemp | Indiana Jones and the Temple of Doom (set 1) | good | good | 1287.69 | 825.28 |
| Atari System 2 | atarisy2.cpp | True | 720 | 720 Degrees (rev 4) | good | good | 938.27 | 489.71 |
| Atari System 4 | atarisy4.cpp | False | airrace | Air Race (prototype) | imperfect | good | 951.16 | 525.85 |
| ATILLA Video System | policetr.cpp | True | policetr10 | Police Trainer (Rev 1.0) | good | good | 181.83 | 97.65 |
| Atomiswave | naomi.cpp | True | dolphin | Dolphin Blue | preliminary | preliminary | 53.28 | 33.11 |
| Backfire! Hardware | backfire.cpp | True | backfire | Backfire! (Japan, set 1) | good | good | 1224.69 | 520.27 |
| Bally/Sente SAC-1 | balsente.cpp | True | nstocker | Night Stocker (10/6/86) | good | good | 536.84 | 420.08 |
| Battle Rangers Hardware | battlera.cpp | True | battlera | Battle Rangers (World) | imperfect | good | 286.79 | 255.9 |
| Battletoads Hardware | btoads.cpp | True | btoads | Battletoads | good | good | 650.99 | 422.11 |
| Bemani DJ Main | djmain.cpp | True | bm1stmix | beatmania (ver JA-B) | good | good | 2471.59 | 1606.08 |
| Billiard Academy Real Break Hardware | realbrk.cpp | True | realbrk | Billiard Academy Real Break (Europe) | imperfect | good | 2303.71 | 1493.43 |
| Bishi Bashi Champ Hardware | bishi.cpp | True | bishi | Bishi Bashi Championship Mini Game Senshuken (ver JAA, 3 Players) | imperfect | good | 2700.34 | 2104.56 |
| Brezzasoft Crystal System | crystal.cpp | True | topbladv | Top Blade V | good | good | 510.42 | 334.38 |
| BurgerTime Hardware | btime.cpp | True | btime | Burger Time (Data East set 1) | good | good | 3215.55 | 2150.3 |
| Cave 68K Hardware | cave.cpp | True | donpachi | DonPachi (US) | good | good | 1588.95 | 1094.68 |
| Cave CV1000B | cv1k.cpp | True | mushitam | Puzzle! Mushihime-Tama (2005/09/09.MASTER VER) | imperfect | good | 1371.87 | 935.99 |
| Cedar Magnet System | cedar_magnet.cpp | True | mag_exzi | Exzisus (EX 1.0, Magnet System) | imperfect | good | 598.77 | 464.03 |
| Century CVS System | cvs.cpp | True | radarzon | Radar Zone | imperfect | good | 1421.58 | 1369.36 |
| Cinematronics Vector Hardware | cinemat.cpp | True | armora | Armor Attack | imperfect | good | 5699.81 | 2777.57 |
| Cisco Heat Hardware | cischeat.cpp | True | bigrun | Big Run (11th Rallye version) | good | good | 758.35 | 544.46 |
| Cool Pool Hardware | coolpool.cpp | True | coolpool | Cool Pool | good | good | 1210.0 | 867.15 |
| CPS-1 | cps1.cpp | True | sf2 | Street Fighter II: The World Warrior (World 910522) | good | good | 2138.62 | 1482.96 |
| CPS-2 | cps2.cpp | True | mvsc | Marvel Vs. Capcom: Clash of Super Heroes (Euro 980123) | good | good | 1465.35 | 927.95 |
| CPS-3 | cps3.cpp | True | jojobane | JoJo's Bizarre Adventure (Euro 990927, NO CD) | imperfect | good | 1090.28 | 825.41 |
| Craft (Atmega88 demoscene prod) | craft.cpp | False | craft | Craft | preliminary | preliminary | 234.48 | 184.59 |
| Crazy Climber Hardware | cclimber.cpp | True | cclimber | Crazy Climber (US set 1) | good | good | 3457.85 | 2490.73 |
| Cubo CD32 | cubo.cpp | True | cndypuzl | Candy Puzzle (v1.0) | imperfect | good | 408.09 | 254.13 |
| Data East 16-bit Hardware | dec0.cpp | True | baddudes | Bad Dudes vs. Dragonninja (US) | good | good | 936.24 | 715.75 |
| Data East 32-bit Hardware | deco32.cpp | True | dragngun | Dragon Gun (US) | imperfect | good | 899.0 | 548.28 |
| Data East 8-bit Hardware | dec8.cpp | True | lastmisn | Last Mission (World revision 8) | good | good | 1689.08 | 1183.69 |
| Data East MLC System | deco_mlc.cpp | True | avengrgs | Avengers In Galactic Storm (US/Europe 1.0) | imperfect | good | 1219.08 | 911.85 |
| Deco 156 | deco156.cpp | True | hvysmsh | Heavy Smash (Europe version -2) | good | good | 644.81 | 324.33 |
| Deco Casette | decocass.cpp | True | cbtime | Burger Time (DECO Cassette) (US) | good | good | 3316.39 | 2304.82 |
| Deco Simple 156 | simpl156.cpp | True | joemacr | Joe & Mac Returns (World, Version 1.1, 1994.05.27) | good | good | 3617.53 | 2043.43 |
| Destiny Hardware | deshoros.cpp | True | destiny | Destiny - The Fortuneteller (USA) | preliminary | preliminary | 5909.68 | 3933.38 |
| dgPIX VRender0 | dgpix.cpp | True | kdynastg | King of Dynast Gear (version 1.8) | preliminary | good | 362.77 | 235.47 |
| Don Don Lover Hardware | ddenlovr.cpp | True | mmpanic | Monkey Mole Panic (USA) | good | good | 1420.69 | 979.05 |
| Donkey Kong Hardware | dkong.cpp | True | dkong | Donkey Kong (US set 1) | good | good | 3255.66 | 2230.33 |
| Enerdyne Technologies Trivia Hardware | ettrivia.cpp | True | promutrv | Progressive Music Trivia (Question set 1) | good | good | 3233.09 | 2637.48 |
| Entex Select-a-Game | hh_hmcs40.cpp | False | sag_bb4 | Select-A-Game: Baseball 4 | good | good | 19074.85 | 13133.6 |
| Eolith 16-bit Hardware | eolith16.cpp | True | klondkp | KlonDike+ | good | good | 229.43 | 161.32 |
| Eolith Ghost | ghosteo.cpp | True | bballoon | BnB Arcade | imperfect | good | 71.8 | 54.95 |
| Eolith Gradation 2D System | eolith.cpp | True | ironfort | Iron Fortress | imperfect | good | 296.13 | 198.29 |
| Eolith Vega | vegaeo.cpp | True | crazywar | Crazy War | imperfect | good | 454.22 | 318.9 |
| Erotictac Hardware | ertictac.cpp | True | ertictac | Erotictac/Tactic | imperfect | good | 670.42 | 424.63 |
| ESD 16-bit Hardware | esd16.cpp | True | jumppop | Jumping Pop (set 1) | good | good | 1968.33 | 1146.84 |
| Exidy 440 | exidy440.cpp | True | chiller | Chiller (version 3.0) | good | good | 4583.17 | 3195.21 |
| Exidy Max-a-Flex | maxaflex.cpp | True | mf_bdash | Boulder Dash (Max-A-Flex) | good | good | 1590.65 | 1200.33 |
| Exidy Universal Game Board v1 | circus.cpp | True | circus | Circus / Acrobat TV | imperfect | good | 10021.55 | 7428.99 |
| Exidy Universal Game Board v2 | exidy.cpp | True | hardhat | Hard Hat | good | good | 2429.52 | 1689.85 |
| FACE Linda | mcatadv.cpp | True | mcatadv | Magical Cat Adventure | good | good | 1521.43 | 1032.96 |
| Famiclone VTxx plug & plays | nes_vt.cpp | False | vgpocket | VG Pocket (VG-2000) | preliminary | good | 897.49 | 657.86 |
| F-E1-32 | f-32.cpp | True | mosaicf2 | Mosaic (F2 System) | good | good | 385.39 | 269.3 |
| Final Crash Hardware | fcrash.cpp | True | sf2mdt | Street Fighter II': Magic Delta Turbo (bootleg, set 1) | imperfect | good | 1764.93 | 1255.82 |
| Fun World Series 7000 | funworld.cpp | True | lluck3x3 | Lucky Lady (3x3 deal) | good | good | 2997.25 | 2041.38 |
| Fuuki FG-2 | fuukifg2.cpp | True | pbancho | Gyakuten!! Puzzle Bancho (Japan) | good | good | 1468.51 | 1028.33 |
| Fuuki FG-3 | fuukifg3.cpp | True | asurabld | Asura Blade - Sword of Dynasty (Japan) | imperfect | good | 796.08 | 468.99 |
| Gaelco 3D Hardware | gaelco3d.cpp | True | surfplnt | Surf Planet (Version 4.1) | imperfect | good | 190.85 | 95.11 |
| Gaelco CG-1V-GAE1 | gaelco2.cpp | True | aligator | Alligator Hunt (World, protected) | good | good | 1024.14 | 820.67 |
| Gaelco Hardware | gaelco.cpp | True | biomtoy | Biomechanical Toy (Ver. 1.0.1885) | good | good | 3610.62 | 2557.53 |
| Galaga Hardware | galaga.cpp | True | galaga | Galaga (Namco rev. B) | imperfect | good | 4308.82 | 2750.67 |
| Galaxian Hardware | galaxian.cpp | True | galaxian | Galaxian (Namco set 1) | good | good | 2328.12 | 2010.26 |
| Game Plan Hardware | gameplan.cpp | True | challeng | Challenger | good | good | 3644.16 | 2767.64 |
| Game & Watch | hh_sm510.cpp | False | gnw_fire | Game & Watch: Fire (wide screen) | good | good | 1155.79 | 927.02 |
| Go! Go! Connie Hardware | ggconnie.cpp | True | ggconnie | Go! Go! Connie chan Jaka Jaka Janken | preliminary | preliminary | 220.29 | 190.21 |
| Gottlieb Hardware | gottlieb.cpp | True | krull | Krull | good | good | 4315.55 | 2550.73 |
| Greyhound Electronics Hardware | gei.cpp | True | bigjoke | The Big Joke (Version 0.00) | imperfect | good | 10693.43 | 6273.66 |
| G-Stream G2020 Hardware | gstream.cpp | True | gstream | G-Stream G2020 | good | good | 565.9 | 350.66 |
| GTI Club Hardware | gticlub.cpp | True | slrasslt | Solar Assault (ver UAA) | imperfect | good | 299.2 | 200.2 |
| Hang-On Hardware | segahang.cpp | True | hangon | Hang-On (Rev A) | good | good | 1153.63 | 783.61 |
| Hard Drivin' Hardware | harddriv.cpp | True | harddriv | Hard Drivin' (cockpit, rev 7) | good | good | 517.42 | 355.42 |
| Home Data Hardware | homedata.cpp | True | battlcry | Battlecry (Version E) | imperfect | good | 1072.36 | 829.56 |
| Hyper Neo Geo 64 | hng64.cpp | True | xrally | Xtreme Rally / Off Beat Racer! | preliminary | preliminary | 166.85 | 119.48 |
| IBM PC-XT | pcxt.cpp | True | tetriskr | Tetris (Korean bootleg of Mirrorsoft PC-XT Tetris) | imperfect | good | 119.52 | 85.5 |
| IGS011 Blitter Based Hardware | igs011.cpp | True | drgnwrld | Dragon World (World, V040O) | good | good | 1650.27 | 1128.96 |
| Incredible Technologies 32-bit Blitter Hardware | itech32.cpp | True | bloodstm | Blood Storm (v2.22) | good | good | 1436.44 | 1038.31 |
| Incredible Technologies 8-bit Blitter Hardware | itech8.cpp | True | ninclown | Ninja Clowns (27 oct 91) | good | good | 1612.32 | 1045.55 |
| Incredible Technologies Eagle | iteagle.cpp | True | carnking | Carnival King (v1.00.11) | good | good | 172.44 | 106.35 |
| Irem M107 | m107.cpp | True | airass | Air Assault (World) | good | good | 720.58 | 503.89 |
| Irem M10 | m10.cpp | True | ipminvad | IPM Invader | imperfect | good | 5748.83 | 4792.53 |
| Irem M52 | m52.cpp | True | mpatrol | Moon Patrol | good | good | 4180.49 | 2944.31 |
| Irem M62 | m62.cpp | True | ldrun | Lode Runner (set 1) | imperfect | good | 518.37 | 379.01 |
| Irem M63 | m63.cpp | True | wilytowr | Wily Tower | good | good | 5548.57 | 3767.13 |
| Irem M72 | m72.cpp | True | rtype | R-Type (World) | good | good | 2092.16 | 1409.61 |
| Irem M75 | vigilant.cpp | True | kikcubic | Meikyu Jima (Japan) | good | good | 3157.6 | 1994.87 |
| Irem M90 | m90.cpp | True | bbmanw | Bomber Man World / New Dyna Blaster - Global Quest | good | good | 2004.35 | 1401.97 |
| Irem M92 | m92.cpp | True | bmaster | Blade Master (World) | good | good | 981.48 | 612.24 |
| Jaleco Mega System 1 | megasys1.cpp | True | avspirit | Avenging Spirit | good | good | 1839.04 | 1325.14 |
| Jaleco Mega System 32 | ms32.cpp | True | gratia | Gratia - Second Earth (ver 1.0, 92047-01 version) | imperfect | good | 526.97 | 351.79 |
| Kaneko 16-bit Hardware | kaneko16.cpp | True | bonkadv | B.C. Kid / Bonk's Adventure / Kyukyoku!! PC Genjin | good | good | 1441.33 | 934.6 |
| Kaneko EXPRO-02 | expro02.cpp | True | missw96 | Miss World '96 (Nude) (C-3000A PCB, set 1) | good | good | 3244.34 | 1963.18 |
| Kaneko Super Nova System | suprnova.cpp | True | cyvern | Cyvern - The Dragon Weapons (US) | imperfect | good | 1093.34 | 812.11 |
| Killer Instinct Hardware | kinst.cpp | True | kinst | Killer Instinct | good | good | 709.09 | 472.27 |
| Konami GQ | konamigq.cpp | True | cryptklr | Crypt Killer (GQ420 UAA) | imperfect | good | 236.52 | 126.05 |
| Konami GV | konamigv.cpp | True | simpbowl | Simpsons Bowling (GQ829 UAA) | imperfect | good | 574.37 | 284.0 |
| Konami GX | konamigx.cpp | True | fantjour | Fantastic Journey (ver EAA) | imperfect | good | 279.39 | 164.99 |
| Konami Hornet | hornet.cpp | True | gradius4 | Gradius IV: Fukkatsu (ver JAC) | imperfect | good | 250.09 | 154.29 |
| Konami M2 | konamim2.cpp | True | polystar | Tobe! Polystars (ver JAA) | imperfect | good | 45.27 | 32.32 |
| Konami NWK-TR | nwk-tr.cpp | True | thrilld | Thrill Drive (JAE) | imperfect | good | 144.04 | 85.64 |
| Konami System 573 | ksys573.cpp | True | hyperbbc | Hyper Bishi Bashi Champ (GQ876 VER. EAA) | imperfect | good | 540.83 | 263.11 |
| Konami Twin 16 | twin16.cpp | True | vulcan | Vulcan Venture (New) | good | good | 1563.08 | 1050.24 |
| Konami Ultra Sports | ultrsprt.cpp | True | fiveside | Five a Side Soccer (ver UAA) | good | good | 1012.49 | 640.54 |
| Konami ZR107 | zr107.cpp | True | jetwave | Jet Wave (EAB, Euro v1.04) | imperfect | good | 219.36 | 170.82 |
| Leland Hardware | leland.cpp | True | offroad | Ironman Ivan Stewart's Super Off-Road (rev 4) | good | good | 968.47 | 675.04 |
| Lethal Justice Hardware | lethalj.cpp | True | lethalj | Lethal Justice (Version 2.3) | good | good | 2784.21 | 1843.88 |
| Liberation Hardware | liberate.cpp | True | liberate | Liberation | good | good | 2107.09 | 1531.92 |
| Limenko Power System 2 | limenko.cpp | True | dynabomb | Dynamite Bomber (Korea, Rev 1.5) | imperfect | good | 499.24 | 341.41 |
| Master System | sms.cpp | False | sms | Master System II | good | good | 1987.29 | 1488.03 |
| Mattel Juice Box | juicebox.cpp | False | juicebox | Juice Box | good | good | 138.21 | 96.24 |
| Meadows S2650 Hardware | meadows.cpp | True | deadeye | Dead Eye | good | good | 21312.7 | 13744.91 |
| Mega Drive Bootleg | megadriv_acbl.cpp | True | aladmdb | Aladdin (bootleg of Japanese Megadrive version) | good | good | 1008.12 | 718.19 |
| Megadrive-on-a-chip Plug & Plays | megadriv_rad.cpp | False | rad_gen1 | Genesis Collection Volume 1 (Radica, Arcade Legends) (USA) | good | good | 1115.58 | 777.45 |
| Mega-Play | megaplay.cpp | True | mp_sonic | Sonic The Hedgehog (Mega Play) | preliminary | preliminary | 545.89 | 358.78 |
| Mega-Tech | megatech.cpp | True | mt_sonic | Sonic The Hedgehog (Mega-Tech, set 1) | preliminary | preliminary | 492.64 | 363.56 |
| Metro Hardware | metro.cpp | True | balcube | Bal Cube | good | good | 1025.56 | 707.43 |
| Microprose 3D Hardware | micro3d.cpp | True | botss | Battle of the Solar System (rev. 1.1a 7/23/92) | imperfect | good | 278.04 | 173.07 |
| Midway 8080 Black & White Hardware | mw8080bw.cpp | True | invaders | Space Invaders / Space Invaders M | good | good | 7181.91 | 4119.87 |
| Midway Atlantis | atlantis.cpp | True | mwskins | Skins Game (1.06) | preliminary | preliminary | 146.19 | 102.4 |
| Midway MCR-1/MCR-2 | mcr.cpp | True | tron | Tron (8/9) | good | good | 4142.79 | 3100.6 |
| Midway MCR-3 | mcr3.cpp | True | spyhunt | Spy Hunter | good | good | 1471.24 | 1111.79 |
| Midway MCR-68k | mcr68.cpp | True | blasted | Blasted | good | good | 2446.64 | 1683.79 |
| Midway Seattle | seattle.cpp | True | sfrush | San Francisco Rush (boot rom L 1.0) | good | good | 206.59 | 118.67 |
| Midway T-Unit | midtunit.cpp | True | mk | Mortal Kombat (rev 5.0 T-Unit 03/19/93) | good | good | 1191.59 | 749.35 |
| Midway Vegas | vegas.cpp | True | sf2049 | San Francisco Rush 2049 | good | good | 132.19 | 81.08 |
| Midway V-Unit | midvunit.cpp | True | crusnusa | Cruis'n USA (rev L4.1) | good | good | 321.47 | 164.37 |
| Midway Wolf Unit | midwunit.cpp | True | rmpgwt | Rampage: World Tour (rev 1.3) | good | good | 654.23 | 411.03 |
| Midway X-Unit | midxunit.cpp | True | revx | Revolution X (rev 1.0 6/16/94) | good | good | 658.2 | 421.83 |
| Midway Y-Unit | midyunit.cpp | True | narc | Narc (rev 7.00) | good | good | 855.96 | 610.31 |
| Midway Zeus | midzeus.cpp | True | invasnab | Invasion - The Abductors (version 5.0) | imperfect | good | 295.26 | 154.64 |
| Namco Anniversary | 20pacgal.cpp | True | 20pacgal | Ms. Pac-Man/Galaga - 20th Anniversary Class of 1981 Reunion (V1.08) | imperfect | good | 979.95 | 718.99 |
| Namco NA-1 | namcona1.cpp | True | tinklpit | Tinkle Pit (Japan) | good | good | 551.82 | 414.2 |
| Namco NA-2 | namcona1.cpp | True | emeralda | Emeraldia (World) | good | good | 678.11 | 454.18 |
| Namco System 11 | namcos11.cpp | True | tekken | Tekken (World, TE2/VER.C) | imperfect | good | 452.22 | 264.12 |
| Namco System 12 | namcos12.cpp | True | ehrgeiz | Ehrgeiz (World, EG2/VER.A) | imperfect | good | 185.93 | 111.05 |
| Namco System 16 Universal | toypop.cpp | True | liblrabl | Libble Rabble | good | good | 2163.56 | 1334.11 |
| Namco System 1 | namcos1.cpp | True | pacmania | Pac-Mania | good | good | 911.32 | 637.95 |
| Namco System 21 | namcos21_c67.cpp | True | aircomb | Air Combat (AC2, US) | preliminary | preliminary | 140.02 | 97.84 |
| Namco System 22 | namcos22.cpp | True | timecris | Time Crisis (Rev. TS2 Ver.B, World) | imperfect | good | 259.74 | 160.0 |
| Namco System 23 | namcos23.cpp | True | timecrs2 | Time Crisis II (US, TSS3 Ver. B) | preliminary | preliminary | 111.04 | 72.54 |
| Namco System 2 | namcos2.cpp | True | luckywld | Lucky & Wild | good | good | 547.32 | 410.78 |
| Namco System FL | namcofl.cpp | True | finalapr | Final Lap R (Rev. B) | good | good | 403.17 | 237.62 |
| Namco System NB-1 | namconb1.cpp | True | outfxies | The Outfoxies (World, OU2) | good | good | 426.96 | 254.24 |
| Namco System ND-1 | namcond1.cpp | True | ncv1 | Namco Classic Collection Vol.1 | imperfect | good | 610.55 | 444.61 |
| Naomi | naomi.cpp | True | crzytaxi | Crazy Taxi | preliminary | preliminary | 59.62 | 43.45 |
| Nemesis Hardware | nemesis.cpp | True | nemesis | Nemesis (ROM version) | good | good | 1262.34 | 912.77 |
| Neo-Geo | neogeo.cpp | True | mslugx | Metal Slug X - Super Vehicle-001 (NGM-2500 ~ NGH-2500) | good | good | 1006.27 | 774.71 |
| Newer Seta Hardware | seta2.cpp | True | penbros | Penguin Brothers (Japan) | good | good | 1253.04 | 877.11 |
| Newer Toaplan Hardware | toaplan2.cpp | True | kbash | Knuckle Bash | good | good | 1160.83 | 819.75 |
| Nintendo 8080 Hardware | n8080.cpp | True | sheriff | Sheriff | good | good | 7729.09 | 4167.43 |
| Nintendo Super System | nss.cpp | True | nss_fzer | F-Zero (Nintendo Super System) | preliminary | preliminary | 455.63 | 335.14 |
| NMK 16-bit Hardware | nmk16.cpp | True | bjtwin | Bombjack Twin (set 1) | good | good | 3610.58 | 2219.89 |
| Out Run Hardware | segaorun.cpp | True | outrun | Out Run (sitdown/upright, Rev B) | good | good | 757.56 | 561.36 |
| Pac-Man Hardware | pacman.cpp | True | pacman | Pac-Man (Midway) | good | good | 11558.19 | 7311.72 |
| PCI PC | pcipc.cpp | False | pcipc | Sandbox PCI PC (440HX) | preliminary | good | 68.78 | 47.17 |
| Philips CD-i based hardware | cdi.cpp | True | quizard | Quizard (v1.8) | preliminary | good | 565.61 | 396.89 |
| Photon IK-3 | photon2.cpp | True | black | Czernyj Korabl (Arcade bootleg of ZX Spectrum 'Blackbeard') | good | good | 8531.16 | 5510.69 |
| Photon System | photon.cpp | True | phtetris | Tetris (Photon System) | good | good | 13292.74 | 7192.71 |
| PlayChoice-10 | playch10.cpp | True | pc_smb | Super Mario Bros. (PlayChoice-10) | good | good | 1910.54 | 1407.97 |
| Playmark Hardware | playmark.cpp | True | excelsr | Excelsior (set 1) | good | good | 1371.41 | 769.05 |
| PolyGame Master 2 | pgm2.cpp | True | ddpdojt | DoDonPachi Dai-Ou-Jou Tamashii (V201, China) | good | good | 708.32 | 524.7 |
| PolyGame Master | pgm.cpp | True | ddp3 | DoDonPachi III (World, 2002.05.15 Master Ver) | imperfect | good | 687.25 | 484.76 |
| Pong Hardware | pong.cpp | True | rebound | Rebound (Rev B) [TTL] | good | good | 116.7 | 89.79 |
| Psikyo Hardware | psikyo.cpp | True | btlkroad | Battle K-Road | good | good | 1013.55 | 688.78 |
| Psikyo PS3 | psikyosh.cpp | True | soldivid | Sol Divide - The Sword Of Darkness | good | good | 1771.88 | 1376.97 |
| Psikyo PS4 | psikyo4.cpp | True | loderndf | Lode Runner - The Dig Fight (ver. B) | good | good | 2093.79 | 1705.52 |
| Psikyo PS5 | psikyosh.cpp | True | tgm2p | Tetris the Absolute The Grand Master 2 Plus | good | good | 1497.83 | 1142.78 |
| Qix Hardware | qix.cpp | True | qix | Qix (Rev 2) | good | good | 928.3 | 740.89 |
| Raiden 2 Hardware | raiden2.cpp | True | raiden2 | Raiden II (US, set 1) | good | good | 640.97 | 492.85 |
| Rally-X Hardware | rallyx.cpp | True | rallyx | Rally X (32k Ver.?) | imperfect | good | 10157.04 | 5900.5 |
| R-Zone | rzone.cpp | False | rzbatfor | R-Zone: Batman Forever | good | good | 2224.93 | 1759.28 |
| Scramble Hardware | scramble.cpp | True | cavelon | Cavelon | good | good | 5429.24 | 3596.35 |
| See See Find Out Hardware | ssfindo.cpp | True | ppcar | Pang Pang Car | preliminary | good | 120.17 | 92.86 |
| Sega G-80 Raster | segag80r.cpp | True | 005 | 005 | imperfect | good | 4942.55 | 3574.45 |
| Sega G-80 Vector | segag80v.cpp | True | spacfury | Space Fury (revision C) | imperfect | good | 5681.56 | 3753.12 |
| Sega Model 1 | model1.cpp | True | vr | Virtua Racing | good | good | 202.58 | 147.53 |
| Sega Model 2 | model2.cpp | True | daytona | Daytona USA (Japan, Revision A) | preliminary | preliminary | 152.96 | 109.57 |
| Sega Model 3 | model3.cpp | True | bass | Sega Bass Fishing | preliminary | preliminary | 58.06 | 43.2 |
| Sega SG-1000 | sg1000a.cpp | True | chboxing | Champion Boxing | good | good | 3592.46 | 2571.77 |
| Sega ST-V | stv.cpp | True | diehard | Die Hard Arcade (UET 960515 V1.000) | imperfect | good | 112.67 | 78.54 |
| Sega System 1 | system1.cpp | True | 4dwarrio | 4-D Warriors (315-5162) | good | good | 1691.28 | 1159.93 |
| Sega System 16A | segas16a.cpp | True | alexkidd | Alex Kidd: The Lost Stars (set 2, unprotected) | good | good | 2065.63 | 1194.78 |
| Sega System 16B | segas16b.cpp | True | aliensyn | Alien Syndrome (set 4, System 16B, unprotected) | good | good | 1712.0 | 1198.93 |
| Sega System 18 | segas18.cpp | True | mwalk | Michael Jackson's Moonwalker (World) (FD1094/8751 317-0159) | good | good | 657.95 | 468.6 |
| Sega System 24 | segas24.cpp | True | hotrod | Hot Rod (World, 3 Players, Turbo set 1, Floppy Based) | good | good | 926.76 | 654.42 |
| Sega System 2 | system1.cpp | True | choplift | Choplifter (8751 315-5151) | good | good | 1314.5 | 936.18 |
| Sega System 32 | segas32.cpp | True | radm | Rad Mobile (World) | imperfect | good | 481.56 | 333.61 |
| Sega System C2 | segac2.cpp | True | puyopuy2 | Puyo Puyo 2 (Japan) | good | good | 1121.82 | 782.78 |
| Sega System E | segae.cpp | True | tetrisse | Tetris (Japan, System E) | good | good | 1186.84 | 896.99 |
| Sega System H1 | coolridr.cpp | True | coolridr | Cool Riders | imperfect | good | 355.12 | 247.67 |
| Sega UFO Board | segaufo.cpp | True | newufo | New UFO Catcher (standard) | preliminary | good | 3487.0 | 2440.51 |
| Sega X-Board | segaxbd.cpp | True | abcop | A.B. Cop (World) (FD1094 317-0169b) | good | good | 1029.13 | 712.17 |
| Sega Y-Board | segaybd.cpp | True | rchase | Rail Chase (World) | good | good | 657.0 | 451.67 |
| Seibu SPI | seibuspi.cpp | True | rdft | Raiden Fighters (Germany) | imperfect | good | 792.9 | 576.73 |
| Semicom 68020 Hardware | dreamwld.cpp | True | dreamwld | Dream World | good | good | 1211.84 | 787.98 |
| Seta Aleck64 | aleck64.cpp | True | starsldr | Star Soldier: Vanishing Earth | imperfect | good | 81.17 | 36.47 |
| Seta Hardware | seta.cpp | True | msgundam | Mobile Suit Gundam | good | good | 2079.74 | 1471.73 |
| Seta ST-0016 Based Hardware | simple_st0016.cpp | True | nratechu | Neratte Chu | good | good | 2110.73 | 1296.83 |
| Sigma B-98 | sigmab98.cpp | True | pepsiman | PEPSI Man | good | good | 3366.65 | 2384.39 |
| Slap Shot Hardware | slapshot.cpp | True | opwolf3 | Operation Wolf 3 (World) | good | good | 1013.49 | 741.24 |
| SNES Bootleg | snesb.cpp | True | ffight2b | Final Fight 2 (SNES bootleg) | imperfect | good | 611.41 | 480.47 |
| SNK Alpha 68K Hardware | alpha68k.cpp | True | paddlema | Paddle Mania | good | good | 2829.42 | 1995.74 |
| SNK Hardware | snk.cpp | True | ikari | Ikari Warriors (US JAMMA) | good | good | 2676.67 | 1781.97 |
| Snow Bros Hardware | snowbros.cpp | True | cookbib2 | Cookie & Bibi 2 (set 1) | good | good | 2102.49 | 1494.89 |
| Sony ZN1/ZN2 | zn.cpp | True | raystorm | Ray Storm (Ver 2.06A) | imperfect | good | 167.7 | 108.43 |
| Space Invaders / Qix Silver Anniversary Edition Hardware | invqix.cpp | True | invqix | Space Invaders / Qix Silver Anniversary Edition (Ver. 2.03) | good | good | 609.0 | 280.44 |
| SSV | ssv.cpp | True | cairblad | Change Air Blade (Japan) | good | good | 929.57 | 647.37 |
| Status Trivia Hardware | statriv2.cpp | True | hangman | Hangman | good | good | 8376.0 | 3559.98 |
| SunPlus plug & plays | vii.cpp | False | vii | Vii | imperfect | good | 442.83 | 317.09 |
| Super Casette Vision | scv.cpp | False | scv | Super Cassette Vision | imperfect | good | 9110.1 | 6241.07 |
| Taito Air System | taitoair.cpp | True | topland | Top Landing (World) | imperfect | good | 246.61 | 207.04 |
| Taito B System | taito_b.cpp | True | pbobble | Puzzle Bobble (Japan, B-System) | good | good | 1779.31 | 1126.99 |
| Taito F2 System | taito_f2.cpp | True | cameltry | Cameltry (US, YM2610) | good | good | 1359.37 | 867.99 |
| Taito F3 System | taito_f3.cpp | True | puchicar | Puchi Carat (Ver 2.02O 1997/10/29) | imperfect | good | 321.67 | 210.02 |
| Taito G-NET | taitogn.cpp | True | chaoshea | Chaos Heat (V2.09O 1998/10/02 17:00) | imperfect | good | 140.9 | 90.99 |
| Taito H System | taito_h.cpp | True | syvalion | Syvalion (Japan) | good | good | 1867.84 | 1305.28 |
| Taito JC | taitojc.cpp | True | dendego | Densha de GO! (Ver 2.2 J) | imperfect | good | 144.77 | 85.32 |
| Taito L System | taito_l.cpp | True | horshoes | American Horseshoes (US) | good | good | 3353.36 | 2256.41 |
| Taito O System | taito_o.cpp | False | parentj | Parent Jack | preliminary | preliminary | 2082.71 | 1303.56 |
| Taito Power-JC | taitopjc.cpp | True | optiger | Operation Tiger (Ver 2.14 O) | preliminary | preliminary | 121.62 | 78.64 |
| Taito SJ | taitosj.cpp | True | alpine | Alpine Ski (set 1) | good | good | 2677.73 | 1946.66 |
| Taito X System | taito_x.cpp | True | ballbros | Balloon Brothers | good | good | 2365.44 | 1666.92 |
| Taito Z System | taito_z.cpp | True | racingb | Racing Beat (World) | imperfect | good | 828.82 | 591.42 |
| The NewZealand Story Hardware | tnzs.cpp | True | tnzs | The NewZealand Story (World, new version) (P0-043A PCB) | good | good | 841.65 | 693.15 |
| TIA-MC1 | tiamc1.cpp | True | kot | Kot-Rybolov | imperfect | good | 774.42 | 629.48 |
| Toaplan Hardware | toaplan1.cpp | True | zerowing | Zero Wing (2P set) | good | good | 1243.0 | 842.49 |
| Tournament Table Hardware | tourtabl.cpp | True | tourtabl | Tournament Table (set 1) | good | good | 1597.41 | 1485.68 |
| Tumble Pop Bootleg Hardware | tumbleb.cpp | True | metlsavr | Metal Saver | good | good | 1629.67 | 1196.58 |
| TV test pattern generator | testpat.cpp | False | tp1985 | TV Test Pattern Generator 1985 | good | good | 85.6 | 61.06 |
| TX-1 Hardware | tx1.cpp | True | tx1 | TX-1 (World) | imperfect | good | 591.0 | 445.53 |
| Unico Hardware | unico.cpp | True | burglarx | Burglar X | good | good | 2264.54 | 1376.78 |
| Vamp x1/2 Hardware | vamphalf.cpp | True | toyland | Toy Land Adventure | good | good | 1273.17 | 826.39 |
| Vectrex based hardware | vectrex.cpp | True | raaspec | Spectrum I+ | preliminary | preliminary | 2777.7 | 1929.63 |
| Vectrex | vectrex.cpp | False | vectrex | Vectrex | good | good | 2280.72 | 1563.41 |
| VIC Dual | vicdual.cpp | True | pulsar | Pulsar | imperfect | good | 6529.57 | 4455.1 |
| VS Unisystem | vsnes.cpp | True | suprmrio | Vs. Super Mario Bros. (set SM4-4 E) | good | good | 1799.99 | 1378.33 |
| Wheels & Fire Hardware | wheelfir.cpp | True | wheelfir | Wheels & Fire | imperfect | good | 944.18 | 647.19 |
| Williams 6809 Hardware | williams.cpp | True | defender | Defender (Red label) | good | good | 4639.23 | 3418.91 |
| XaviX plug & plays | xavix.cpp | False | namcons1 | Let's! TV Play Classic - Namco Nostalgia 1 (Japan) | imperfect | good | 282.07 | 213.45 |
| Zaxxon Hardware | zaxxon.cpp | True | zaxxon | Zaxxon (set 1, rev D) | imperfect | good | 7151.14 | 4838.38 |

Was not tested:  
Turret Tower: Requires pressing buttons to boot the game, so I can't really get a good benchmark out of it unless I used autoboot scripts I guess  
Atari GT: tmek20 isn't marked as non-working but it seems to hang MAME completely after a few seconds of being on the title screen