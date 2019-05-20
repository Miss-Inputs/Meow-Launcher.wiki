This should help with using the skipped_source_files argument, I guess. I think that was the idea of me doing this in the first place.

Generated using this: https://gist.github.com/Zowayix/95f83946c5170d0c8f2359e74c9d3dab (if you want to try that yourself, note that it took me about 13 hours to run)

The games here are selected to test every possible arcade system in the most practical and demanding way possible; so if some arcade system has multiple games but one has a long boot process and one doesn't, we go with the second one; or if a game has more action or 3D rendering going on in the attract mode, it would be more demanding to benchmark and so we go with that one. We also go with games that work over games that don't or are imperfect, and games that work imperfectly over games that don't work at all, and parent sets over child sets (unless the parent sets don't work as well).

All tests are from MAME 0.209, which I compiled myself with these parameters:  
`make NOWERROR='1' OPTIMIZE='3' TOOLS='1' ARCHOPTS='-flifetime-dse=1 -mtune=native -march=native -fomit-frame-pointer' -j2`  
(I don't even know if this is a good way to compile for optimized performance but it seemed like a good idea at the time)

System 1:  
CPU - Intel i3-8100 @ 3.6 GHz  
OS - Ubuntu MATE 19.04  
RAM - 8GB DDR4 @ 2400 MHz  
Graphics - RX 570  

TODO: Test with this and other things I have lying around, too:  
CPU - Intel i7-3720QM @ 2.6 GHz  
OS - Antergos Linux  
RAM - 16 GB DDR3 @ 1600 MHz
Graphics - Intel Ivy Bridge Mobile

TODO: Definitely re-test this once MAME 0.210 arrives

| System | Source file | Is arcade | Machine name | Machine fullname | Machine overall status | Machine emulation status | Min speed | Average speed | Max speed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arcadia System | arsystems.cpp | True | ar_rdwr | RoadWars (Arcadia, V 2.3) | good | good | 671.2 | 674.88 | 677.29 |
| Aristocrat MK5 | aristmk5.cpp | True | chickna5 | Chicken (0100351V, NSW/ACT) | imperfect | good | 430.14 | 435.34 | 441.1 |
| Arkanoid Hardware | arkanoid.cpp | True | arkanoid | Arkanoid (World, older) | good | good | 5313.85 | 5369.546666666667 | 5422.51 |
| Armed Formation Hardware | armedf.cpp | True | armedf | Armed Formation | good | good | 3233.76 | 3244.4733333333334 | 3262.46 |
| Art & Magic Hardware | artmagic.cpp | True | cheesech | Cheese Chase | good | good | 1304.14 | 1309.71 | 1318.44 |
| Astrocade | astrocde.cpp | True | robby | The Adventures of Robby Roto! | good | good | 2553.81 | 2555.653333333333 | 2559.1 |
| Atari CoJag | jaguar.cpp | True | area51 | Area 51 (R3000) | good | good | 621.77 | 634.4266666666666 | 644.77 |
| Atari G1 | atarig1.cpp | True | hydra | Hydra | good | good | 1400.78 | 1403.6033333333332 | 1408.02 |
| Atari G42 | atarig42.cpp | True | guardian | Guardians of the 'Hood | good | good | 1136.32 | 1156.93 | 1175.65 |
| Atari GX2 | atarigx2.cpp | True | motofren | Moto Frenzy | good | good | 972.08 | 972.8666666666667 | 974.4 |
| Atari System 1 | atarisy1.cpp | True | marble | Marble Madness (set 1) | good | good | 1288.71 | 1290.7766666666666 | 1294.52 |
| Atari System 2 | atarisy2.cpp | True | 720 | 720 Degrees (rev 4) | good | good | 924.28 | 926.4866666666667 | 930.76 |
| Atari System 4 | atarisy4.cpp | False | airrace | Air Race (prototype) | imperfect | good | 925.93 | 929.4333333333333 | 931.83 |
| ATILLA Video System | policetr.cpp | True | policetr10 | Police Trainer (Rev 1.0) | good | good | 175.77 | 178.33666666666667 | 180.24 |
| Atomiswave | naomi.cpp | True | dolphin | Dolphin Blue | preliminary | preliminary | 52.92 | 52.93 | 52.95 |
| Backfire! Hardware | backfire.cpp | True | backfire | Backfire! (Japan, set 1) | good | good | 1186.37 | 1206.9366666666667 | 1217.41 |
| Bally/Sente SAC-1 | balsente.cpp | True | nstocker | Night Stocker (10/6/86) | good | good | 531.05 | 534.7533333333333 | 541.03 |
| Battle Rangers Hardware | battlera.cpp | True | battlera | Battle Rangers (World) | imperfect | good | 286.07 | 286.64666666666665 | 286.97 |
| Battletoads Hardware | btoads.cpp | True | btoads | Battletoads | good | good | 638.17 | 642.6233333333333 | 648.54 |
| Bemani DJ Main | djmain.cpp | True | bm1stmix | beatmania (ver JA-B) | good | good | 2462.15 | 2468.8933333333334 | 2473.87 |
| Bishi Bashi Champ Hardware | bishi.cpp | True | bishi | Bishi Bashi Championship Mini Game Senshuken (ver JAA, 3 Players) | imperfect | good | 2549.6 | 2592.84 | 2665.69 |
| Brezzasoft Crystal System | crystal.cpp | True | topbladv | Top Blade V | good | good | 504.7 | 507.42333333333335 | 510.39 |
| BurgerTime Hardware | btime.cpp | True | btime | Burger Time (Data East set 1) | good | good | 3068.34 | 3111.0133333333333 | 3169.08 |
| Cave 68K Hardware | cave.cpp | True | donpachi | DonPachi (US) | good | good | 1552.13 | 1590.5066666666667 | 1611.31 |
| Cave CV1000B | cv1k.cpp | True | mushitam | Puzzle! Mushihime-Tama (2005/09/09.MASTER VER) | imperfect | good | 1487.22 | 1506.51 | 1516.7 |
| Cedar Magnet System | cedar_magnet.cpp | True | mag_exzi | Exzisus (EX 1.0, Magnet System) | imperfect | good | 587.25 | 593.2466666666667 | 602.04 |
| Century CVS System | cvs.cpp | True | radarzon | Radar Zone | imperfect | good | 1406.68 | 1411.51 | 1418.63 |
| Cinematronics Vector Hardware | cinemat.cpp | True | armora | Armor Attack | imperfect | good | 5838.66 | 5954.85 | 6022.37 |
| Cisco Heat Hardware | cischeat.cpp | True | bigrun | Big Run (11th Rallye version) | good | good | 744.11 | 746.65 | 750.87 |
| Cool Pool Hardware | coolpool.cpp | True | coolpool | Cool Pool | good | good | 1184.69 | 1194.7066666666667 | 1203.81 |
| CPS-1 | cps1.cpp | True | sf2 | Street Fighter II: The World Warrior (World 910522) | good | good | 2089.93 | 2107.2766666666666 | 2120.45 |
| CPS-2 | cps2.cpp | True | mvsc | Marvel Vs. Capcom: Clash of Super Heroes (Euro 980123) | good | good | 1449.48 | 1460.9333333333334 | 1471.59 |
| CPS-3 | cps3.cpp | True | jojobane | JoJo's Bizarre Adventure (Euro 990927, NO CD) | imperfect | good | 1068.66 | 1075.1 | 1080.29 |
| Crazy Climber Hardware | cclimber.cpp | True | cclimber | Crazy Climber (US set 1) | good | good | 3438.34 | 3449.5666666666666 | 3470.22 |
| Cubo CD32 | cubo.cpp | True | cndypuzl | Candy Puzzle (v1.0) | imperfect | good | 405.51 | 406.2133333333333 | 406.95 |
| Data East 16-bit Hardware | dec0.cpp | True | baddudes | Bad Dudes vs. Dragonninja (US) | good | good | 914.76 | 923.1166666666667 | 928.2 |
| Data East 32-bit Hardware | deco32.cpp | True | dragngun | Dragon Gun (US) | imperfect | good | 880.37 | 885.6 | 889.79 |
| Data East 8-bit Hardware | dec8.cpp | True | lastmisn | Last Mission (World revision 8) | good | good | 1633.95 | 1653.15 | 1679.21 |
| Data East MLC System | deco_mlc.cpp | True | avengrgs | Avengers In Galactic Storm (US/Europe 1.0) | imperfect | good | 1211.06 | 1212.6533333333332 | 1213.86 |
| Deco 156 | deco156.cpp | True | hvysmsh | Heavy Smash (Europe version -2) | good | good | 640.7 | 641.48 | 642.63 |
| Deco Casette | decocass.cpp | True | cbtime | Burger Time (DECO Cassette) (US) | good | good | 3315.96 | 3320.92 | 3330.61 |
| Deco Simple 156 | simpl156.cpp | True | joemacr | Joe & Mac Returns (World, Version 1.1, 1994.05.27) | good | good | 3605.27 | 3617.23 | 3626.94 |
| Destiny Hardware | deshoros.cpp | True | destiny | Destiny - The Fortuneteller (USA) | preliminary | preliminary | 5813.22 | 5863.5633333333335 | 5907.91 |
| dgPIX VRender0 | dgpix.cpp | True | kdynastg | King of Dynast Gear (version 1.8) | preliminary | good | 356.73 | 357.60333333333335 | 358.99 |
| Don Don Lover Hardware | ddenlovr.cpp | True | mmpanic | Monkey Mole Panic (USA) | good | good | 1411.95 | 1412.8333333333335 | 1413.88 |
| Donkey Kong Hardware | dkong.cpp | True | dkong | Donkey Kong (US set 1) | good | good | 3166.96 | 3214.06 | 3251.15 |
| Enerdyne Technologies Trivia Hardware | ettrivia.cpp | True | promutrv | Progressive Music Trivia (Question set 1) | good | good | 3210.62 | 3222.0566666666664 | 3228.6 |
| Entex Select-a-Game | hh_hmcs40.cpp | False | sag_bb4 | Select-A-Game: Baseball 4 | good | good | 19159.55 | 19240.333333333332 | 19358.22 |
| Eolith 16-bit Hardware | eolith16.cpp | True | klondkp | KlonDike+ | good | good | 227.89 | 228.51333333333332 | 229.09 |
| Eolith Gradation 2D System | eolith.cpp | True | ironfort | Iron Fortress | imperfect | good | 285.73 | 290.9633333333333 | 294.28 |
| Erotictac Hardware | ertictac.cpp | True | ertictac | Erotictac/Tactic | imperfect | good | 668.42 | 669.5333333333333 | 671.29 |
| ESD 16-bit Hardware | esd16.cpp | True | jumppop | Jumping Pop (set 1) | good | good | 1868.9 | 1923.2733333333333 | 1952.75 |
| Exidy 440 | exidy440.cpp | True | chiller | Chiller (version 3.0) | good | good | 4880.5 | 4907.046666666666 | 4933.53 |
| Exidy Max-a-Flex | maxaflex.cpp | True | mf_bdash | Boulder Dash (Max-A-Flex) | good | good | 1563.52 | 1576.3766666666668 | 1586.48 |
| Exidy Universal Game Board v1 | circus.cpp | True | circus | Circus / Acrobat TV | imperfect | good | 9041.27 | 9696.84 | 10042.69 |
| Exidy Universal Game Board v2 | exidy.cpp | True | hardhat | Hard Hat | good | good | 2402.96 | 2414.0666666666666 | 2432.09 |
| FACE Linda | mcatadv.cpp | True | mcatadv | Magical Cat Adventure | good | good | 1495.26 | 1510.0466666666666 | 1522.83 |
| Famiclone VTxx plug & plays | nes_vt.cpp | False | vgpocket | VG Pocket (VG-2000) | preliminary | good | 853.13 | 865.0766666666667 | 886.6 |
| F-E1-32 | f-32.cpp | True | mosaicf2 | Mosaic (F2 System) | good | good | 383.33 | 386.2033333333333 | 391.5 |
| Final Crash Hardware | fcrash.cpp | True | sf2mdt | Street Fighter II': Magic Delta Turbo (bootleg, set 1) | imperfect | good | 1719.09 | 1735.1066666666666 | 1753.22 |
| Fun World Series 7000 | funworld.cpp | True | lluck3x3 | Lucky Lady (3x3 deal) | good | good | 2981.63 | 2994.556666666667 | 3004.11 |
| Fuuki FG-2 | fuukifg2.cpp | True | pbancho | Gyakuten!! Puzzle Bancho (Japan) | good | good | 1467.58 | 1492.42 | 1505.96 |
| Fuuki FG-3 | fuukifg3.cpp | True | asurabld | Asura Blade - Sword of Dynasty (Japan) | imperfect | good | 787.59 | 789.6633333333333 | 793.61 |
| Gaelco 3D Hardware | gaelco3d.cpp | True | surfplnt | Surf Planet (Version 4.1) | imperfect | good | 192.95 | 193.98 | 195.52 |
| Gaelco CG-1V-GAE1 | gaelco2.cpp | True | aligator | Alligator Hunt (World, protected) | good | good | 1019.94 | 1035.7666666666667 | 1050.4 |
| Gaelco Hardware | gaelco.cpp | True | biomtoy | Biomechanical Toy (Ver. 1.0.1885) | good | good | 3587.28 | 3589.2200000000003 | 3592.87 |
| Galaga Hardware | galaga.cpp | True | galaga | Galaga (Namco rev. B) | imperfect | good | 4248.47 | 4257.673333333333 | 4274.38 |
| Galaxian Hardware | galaxian.cpp | True | galaxian | Galaxian (Namco set 1) | good | good | 2282.38 | 2287.9366666666665 | 2295.94 |
| Game Plan Hardware | gameplan.cpp | True | challeng | Challenger | good | good | 3184.36 | 3451.9900000000002 | 3590.94 |
| Game & Watch | hh_sm510.cpp | False | gnw_fire | Game & Watch: Fire (wide screen) | good | good | 1140.18 | 1142.36 | 1144.29 |
| Go! Go! Connie Hardware | ggconnie.cpp | True | ggconnie | Go! Go! Connie chan Jaka Jaka Janken | preliminary | preliminary | 218.51 | 218.92666666666668 | 219.5 |
| Gottlieb Hardware | gottlieb.cpp | True | krull | Krull | good | good | 4229.42 | 4254.453333333333 | 4284.69 |
| Greyhound Electronics Hardware | gei.cpp | True | bigjoke | The Big Joke (Version 0.00) | imperfect | good | 9980.0 | 10233.28 | 10382.49 |
| GTI Club Hardware | gticlub.cpp | True | slrasslt | Solar Assault (ver UAA) | imperfect | good | 300.07 | 301.29 | 302.12 |
| Hang-On Hardware | segahang.cpp | True | hangon | Hang-On (Rev A) | good | good | 1128.45 | 1131.5533333333333 | 1136.55 |
| Hard Drivin' Hardware | harddriv.cpp | True | harddriv | Hard Drivin' (cockpit, rev 7) | good | good | 512.24 | 512.9433333333334 | 513.73 |
| Home Data Hardware | homedata.cpp | True | battlcry | Battlecry (Version E) | imperfect | good | 1064.4 | 1068.8066666666666 | 1073.16 |
| Hyper Neo Geo 64 | hng64.cpp | True | xrally | Xtreme Rally / Off Beat Racer! | preliminary | preliminary | 163.69 | 164.18333333333334 | 164.62 |
| IBM PC-XT | pcxt.cpp | True | tetriskr | Tetris (Korean bootleg of Mirrorsoft PC-XT Tetris) | imperfect | good | 120.17 | 123.59 | 129.87 |
| IGS011 Blitter Based Hardware | igs011.cpp | True | drgnwrld | Dragon World (World, V040O) | good | good | 1650.2 | 1660.8633333333332 | 1666.79 |
| Incredible Technologies 32-bit Blitter Hardware | itech32.cpp | True | bloodstm | Blood Storm (v2.22) | good | good | 1380.46 | 1399.3333333333333 | 1412.26 |
| Incredible Technologies 8-bit Blitter Hardware | itech8.cpp | True | ninclown | Ninja Clowns (27 oct 91) | good | good | 1596.07 | 1597.1666666666667 | 1598.64 |
| Irem M107 | m107.cpp | True | airass | Air Assault (World) | good | good | 715.94 | 717.4433333333334 | 720.26 |
| Irem M10/M11/M15 | m10.cpp | True | ipminvad | IPM Invader | imperfect | good | 5559.39 | 5693.426666666666 | 5779.03 |
| Irem M52 | m52.cpp | True | mpatrol | Moon Patrol | good | good | 4046.79 | 4080.943333333333 | 4115.8 |
| Irem M62 | m62.cpp | True | ldrun | Lode Runner (set 1) | imperfect | good | 515.62 | 524.68 | 532.61 |
| Irem M63 | m63.cpp | True | wilytowr | Wily Tower | good | good | 5515.22 | 5529.253333333333 | 5545.51 |
| Irem M72 | m72.cpp | True | rtype | R-Type (World) | good | good | 1963.24 | 2021.1933333333334 | 2058.71 |
| Irem M75 | vigilant.cpp | True | kikcubic | Meikyu Jima (Japan) | good | good | 3054.55 | 3096.34 | 3119.03 |
| Irem M90 | m90.cpp | True | bbmanw | Bomber Man World / New Dyna Blaster - Global Quest | good | good | 1981.36 | 1987.58 | 1990.98 |
| Irem M92 | m92.cpp | True | bmaster | Blade Master (World) | good | good | 977.31 | 981.1933333333333 | 984.43 |
| Jaleco Mega System 1 | megasys1.cpp | True | avspirit | Avenging Spirit | good | good | 1797.75 | 1813.82 | 1822.66 |
| Jaleco Mega System 32 | ms32.cpp | True | gratia | Gratia - Second Earth (ver 1.0, 92047-01 version) | imperfect | good | 502.15 | 517.4499999999999 | 526.4 |
| Kaneko 16-bit Hardware | kaneko16.cpp | True | bonkadv | B.C. Kid / Bonk's Adventure / Kyukyoku!! PC Genjin | good | good | 1424.53 | 1439.3 | 1447.2 |
| Kaneko EXPRO-02 | expro02.cpp | True | missw96 | Miss World '96 (Nude) (C-3000A PCB, set 1) | good | good | 3137.85 | 3212.0633333333335 | 3252.63 |
| Kaneko Super Nova System | suprnova.cpp | True | cyvern | Cyvern - The Dragon Weapons (US) | imperfect | good | 1079.19 | 1082.0366666666666 | 1085.72 |
| Killer Instinct Hardware | kinst.cpp | True | kinst | Killer Instinct | good | good | 709.35 | 710.8 | 713.27 |
| Konami GQ | konamigq.cpp | True | cryptklr | Crypt Killer (GQ420 UAA) | imperfect | good | 219.71 | 229.86666666666667 | 235.78 |
| Konami GV | konamigv.cpp | True | simpbowl | Simpsons Bowling (GQ829 UAA) | imperfect | good | 565.18 | 569.1899999999999 | 571.48 |
| Konami GX | konamigx.cpp | True | fantjour | Fantastic Journey (ver EAA) | imperfect | good | 253.8 | 267.90000000000003 | 277.04 |
| Konami Hornet | hornet.cpp | True | gradius4 | Gradius IV: Fukkatsu (ver JAC) | imperfect | good | 245.13 | 246.28 | 247.22 |
| Konami M2 | konamim2.cpp | True | polystar | Tobe! Polystars (ver JAA) | imperfect | good | 43.73 | 44.553333333333335 | 44.99 |
| Konami NWK-TR | nwk-tr.cpp | True | thrilld | Thrill Drive (JAE) | imperfect | good | 139.76 | 140.52666666666667 | 141.33 |
| Konami System 573 | ksys573.cpp | True | hyperbbc | Hyper Bishi Bashi Champ (GQ876 VER. EAA) | imperfect | good | 536.04 | 536.3966666666666 | 537.11 |
| Konami Twin 16 | twin16.cpp | True | vulcan | Vulcan Venture (New) | good | good | 1521.49 | 1544.4133333333334 | 1566.15 |
| Konami Ultra Sports | ultrsprt.cpp | True | fiveside | Five a Side Soccer (ver UAA) | good | good | 1004.72 | 1013.29 | 1019.42 |
| Konami ZR107 | zr107.cpp | True | jetwave | Jet Wave (EAB, Euro v1.04) | imperfect | good | 216.27 | 218.6 | 220.84 |
| Leland Hardware | leland.cpp | True | offroad | Ironman Ivan Stewart's Super Off-Road (rev 4) | good | good | 948.77 | 954.9 | 963.3 |
| Lethal Justice Hardware | lethalj.cpp | True | lethalj | Lethal Justice (Version 2.3) | good | good | 2653.06 | 2727.193333333333 | 2764.7 |
| Liberation Hardware | liberate.cpp | True | liberate | Liberation | good | good | 2050.67 | 2086.6866666666665 | 2117.02 |
| Master System | sms.cpp | False | sms | Master System II | good | good | 1987.12 | 1987.8833333333332 | 1988.84 |
| Mattel Juice Box | juicebox.cpp | False | juicebox | Juice Box | good | good | 137.36 | 137.53333333333333 | 137.78 |
| Meadows S2650 Hardware | meadows.cpp | True | deadeye | Dead Eye | good | good | 21860.27 | 22051.413333333334 | 22200.84 |
| Mega Drive Bootleg | megadriv_acbl.cpp | True | aladmdb | Aladdin (bootleg of Japanese Megadrive version) | good | good | 997.92 | 1000.65 | 1003.05 |
| Megadrive-on-a-chip Plug & Plays | megadriv_rad.cpp | False | rad_gen1 | Genesis Collection Volume 1 (Radica, Arcade Legends) (USA) | good | good | 1109.65 | 1113.4633333333334 | 1115.77 |
| Mega-Play | megaplay.cpp | True | mp_sonic | Sonic The Hedgehog (Mega Play) | preliminary | preliminary | 537.8 | 540.7266666666667 | 543.72 |
| Mega-Tech | megatech.cpp | True | mt_sonic | Sonic The Hedgehog (Mega-Tech, set 1) | preliminary | preliminary | 489.05 | 490.08 | 491.45 |
| Metro Hardware | metro.cpp | True | balcube | Bal Cube | good | good | 1015.49 | 1019.47 | 1021.68 |
| Microprose 3D Hardware | micro3d.cpp | True | botss | Battle of the Solar System (rev. 1.1a 7/23/92) | imperfect | good | 272.2 | 275.0133333333333 | 279.88 |
| Midway 8080 Black & White Hardware | mw8080bw.cpp | True | invaders | Space Invaders / Space Invaders M | good | good | 7214.41 | 7293.233333333334 | 7368.92 |
| Midway Atlantis | atlantis.cpp | True | mwskins | Skins Game (1.06) | preliminary | preliminary | 142.16 | 143.79666666666665 | 145.64 |
| Midway MCR-1/MCR-2 | mcr.cpp | True | tron | Tron (8/9) | good | good | 4032.75 | 4104.83 | 4200.69 |
| Midway MCR-3 | mcr3.cpp | True | spyhunt | Spy Hunter | good | good | 1443.78 | 1450.8433333333332 | 1459.02 |
| Midway MCR-68k | mcr68.cpp | True | blasted | Blasted | good | good | 2349.48 | 2409.3233333333333 | 2441.44 |
| Midway Seattle | seattle.cpp | True | sfrush | San Francisco Rush (boot rom L 1.0) | good | good | 197.41 | 199.10999999999999 | 201.25 |
| Midway T-Unit | midtunit.cpp | True | mk | Mortal Kombat (rev 5.0 T-Unit 03/19/93) | good | good | 1166.02 | 1184.3933333333332 | 1194.12 |
| Midway Vegas | vegas.cpp | True | sf2049 | San Francisco Rush 2049 | good | good | 124.15 | 126.94333333333334 | 130.06 |
| Midway V-Unit | midvunit.cpp | True | crusnusa | Cruis'n USA (rev L4.1) | good | good | 313.67 | 316.5 | 318.75 |
| Midway Wolf Unit | midwunit.cpp | True | rmpgwt | Rampage: World Tour (rev 1.3) | good | good | 601.59 | 631.7966666666667 | 647.57 |
| Midway X-Unit | midxunit.cpp | True | revx | Revolution X (rev 1.0 6/16/94) | good | good | 642.61 | 651.0699999999999 | 655.42 |
| Midway Y-Unit | midyunit.cpp | True | narc | Narc (rev 7.00) | good | good | 839.83 | 848.5333333333333 | 855.93 |
| Midway Zeus | midzeus.cpp | True | invasnab | Invasion - The Abductors (version 5.0) | imperfect | good | 288.58 | 291.4633333333333 | 292.94 |
| Namco Anniversary | 20pacgal.cpp | True | 20pacgal | Ms. Pac-Man/Galaga - 20th Anniversary Class of 1981 Reunion (V1.08) | imperfect | good | 973.89 | 975.76 | 978.9 |
| Namco System 11 | namcos11.cpp | True | tekken | Tekken (World, TE2/VER.C) | imperfect | good | 446.21 | 446.99666666666667 | 447.61 |
| Namco System 12 | namcos12.cpp | True | ehrgeiz | Ehrgeiz (World, EG2/VER.A) | imperfect | good | 183.86 | 184.01333333333335 | 184.28 |
| Namco System 16 Universal | toypop.cpp | True | liblrabl | Libble Rabble | good | good | 2135.09 | 2148.78 | 2164.87 |
| Namco System 1 | namcos1.cpp | True | pacmania | Pac-Mania | good | good | 922.16 | 936.9766666666667 | 944.46 |
| Namco System 21 | namcos21_c67.cpp | True | aircomb | Air Combat (AC2, US) | preliminary | preliminary | 138.46 | 138.87 | 139.08 |
| Namco System 22 | namcos22.cpp | True | timecris | Time Crisis (Rev. TS2 Ver.B, World) | imperfect | good | 252.69 | 255.60999999999999 | 257.99 |
| Namco System 23 | namcos23.cpp | True | timecrs2 | Time Crisis II (US, TSS3 Ver. B) | preliminary | preliminary | 108.18 | 109.37333333333333 | 110.34 |
| Namco System 2 | namcos2.cpp | True | luckywld | Lucky & Wild | good | good | 543.15 | 543.7966666666666 | 544.55 |
| Namco System FL | namcofl.cpp | True | finalapr | Final Lap R (Rev. B) | good | good | 405.65 | 409.02 | 411.73 |
| Namco System NB-1 | namconb1.cpp | True | outfxies | The Outfoxies (World, OU2) | good | good | 397.81 | 406.8233333333333 | 421.13 |
| Namco System ND-1 | namcond1.cpp | True | ncv1 | Namco Classic Collection Vol.1 | imperfect | good | 606.1 | 611.9566666666667 | 615.41 |
| Naomi | naomi.cpp | True | crzytaxi | Crazy Taxi | preliminary | preliminary | 58.88 | 58.973333333333336 | 59.14 |
| Nemesis Hardware | nemesis.cpp | True | nemesis | Nemesis (ROM version) | good | good | 1259.19 | 1259.8766666666668 | 1260.49 |
| Neo-Geo | neogeo.cpp | True | mslugx | Metal Slug X - Super Vehicle-001 (NGM-2500 ~ NGH-2500) | good | good | 996.55 | 998.9599999999999 | 1002.92 |
| Newer Seta Hardware | seta2.cpp | True | penbros | Penguin Brothers (Japan) | good | good | 1250.48 | 1251.9266666666667 | 1252.87 |
| Newer Toaplan Hardware | toaplan2.cpp | True | kbash | Knuckle Bash | good | good | 1153.43 | 1159.0066666666667 | 1163.15 |
| Nintendo 8080 Hardware | n8080.cpp | True | sheriff | Sheriff | good | good | 7622.78 | 7698.073333333334 | 7761.39 |
| NMK 16-bit Hardware | nmk16.cpp | True | bjtwin | Bombjack Twin (set 1) | good | good | 3409.29 | 3506.2066666666665 | 3660.6 |
| Out Run Hardware | segaorun.cpp | True | outrun | Out Run (sitdown/upright, Rev B) | good | good | 757.88 | 760.2366666666667 | 762.52 |
| Pac-Man Hardware | pacman.cpp | True | pacman | Pac-Man (Midway) | good | good | 11513.8 | 11553.67 | 11614.96 |
| PCI PC | pcipc.cpp | False | pcipc | Sandbox PCI PC (440HX) | preliminary | good | 68.09 | 70.34666666666666 | 73.58 |
| Philips CD-i based hardware | cdi.cpp | True | quizard | Quizard (v1.8) | preliminary | good | 562.27 | 562.4933333333333 | 562.92 |
| Photon IK-3 | photon2.cpp | True | black | Czernyj Korabl (Arcade bootleg of ZX Spectrum 'Blackbeard') | good | good | 8311.55 | 8415.876666666667 | 8470.68 |
| Photon System | photon.cpp | True | phtetris | Tetris (Photon System) | good | good | 13011.66 | 13064.083333333334 | 13096.86 |
| PlayChoice-10 | playch10.cpp | True | pc_smb | Super Mario Bros. (PlayChoice-10) | good | good | 1873.19 | 1892.8133333333333 | 1904.35 |
| Playmark Hardware | playmark.cpp | True | excelsr | Excelsior (set 1) | good | good | 1351.28 | 1362.5866666666666 | 1377.94 |
| PolyGame Master 2 | pgm2.cpp | True | ddpdojt | DoDonPachi Dai-Ou-Jou Tamashii (V201, China) | good | good | 657.33 | 694.2800000000001 | 713.82 |
| PolyGame Master | pgm.cpp | True | ddp3 | DoDonPachi III (World, 2002.05.15 Master Ver) | imperfect | good | 716.53 | 722.5 | 727.81 |
| Pong Hardware | pong.cpp | True | rebound | Rebound (Rev B) [TTL] | good | good | 112.78 | 114.52333333333333 | 115.66 |
| Psikyo Hardware | psikyo.cpp | True | btlkroad | Battle K-Road | good | good | 968.16 | 995.6066666666667 | 1011.87 |
| Psikyo PS4 | psikyo4.cpp | True | loderndf | Lode Runner - The Dig Fight (ver. B) | good | good | 2069.61 | 2070.75 | 2071.69 |
| Qix Hardware | qix.cpp | True | qix | Qix (Rev 2) | good | good | 960.73 | 963.9566666666667 | 966.89 |
| Raiden 2 Hardware | raiden2.cpp | True | raiden2 | Raiden II (US, set 1) | good | good | 616.62 | 628.89 | 637.19 |
| Rally-X Hardware | rallyx.cpp | True | rallyx | Rally X (32k Ver.?) | imperfect | good | 9964.22 | 10175.526666666667 | 10322.79 |
| R-Zone | rzone.cpp | False | rzbatfor | R-Zone: Batman Forever | good | good | 2175.9 | 2186.5466666666666 | 2202.64 |
| Scramble Hardware | scramble.cpp | True | cavelon | Cavelon | good | good | 5498.97 | 5508.8 | 5517.43 |
| See See Find Out Hardware | ssfindo.cpp | True | ppcar | Pang Pang Car | preliminary | good | 118.28 | 118.76 | 119.07 |
| Sega G-80 Raster | segag80r.cpp | True | 005 | 005 | imperfect | good | 4970.61 | 5001.623333333333 | 5034.31 |
| Sega G-80 Vector | segag80v.cpp | True | spacfury | Space Fury (revision C) | imperfect | good | 5557.7 | 5668.463333333333 | 5729.21 |
| Sega Model 1 | model1.cpp | True | vr | Virtua Racing | good | good | 203.0 | 204.81333333333333 | 206.04 |
| Sega Model 2 | model2.cpp | True | daytona | Daytona USA (Japan, Revision A) | preliminary | preliminary | 147.76 | 150.06666666666666 | 151.39 |
| Sega Model 3 | model3.cpp | True | bass | Sega Bass Fishing | preliminary | preliminary | 56.51 | 56.68 | 56.89 |
| Sega SG-1000 | sg1000a.cpp | True | chboxing | Champion Boxing | good | good | 3574.12 | 3592.883333333333 | 3605.65 |
| Sega ST-V | stv.cpp | True | diehard | Die Hard Arcade (UET 960515 V1.000) | imperfect | good | 111.84 | 112.15 | 112.44 |
| Sega System 1/2 | system1.cpp | True | 4dwarrio | 4-D Warriors (315-5162) | good | good | 1685.37 | 1692.21 | 1698.65 |
| Sega System 16A | segas16a.cpp | True | alexkidd | Alex Kidd: The Lost Stars (set 2, unprotected) | good | good | 2025.83 | 2049.52 | 2070.14 |
| Sega System 16B | segas16b.cpp | True | aliensyn | Alien Syndrome (set 4, System 16B, unprotected) | good | good | 1681.82 | 1692.6633333333334 | 1698.9 |
| Sega System 18 | segas18.cpp | True | mwalk | Michael Jackson's Moonwalker (World) (FD1094/8751 317-0159) | good | good | 661.55 | 663.9166666666666 | 667.24 |
| Sega System 24 | segas24.cpp | True | hotrod | Hot Rod (World, 3 Players, Turbo set 1, Floppy Based) | good | good | 931.51 | 933.13 | 935.27 |
| Sega System 32 | segas32.cpp | True | radm | Rad Mobile (World) | imperfect | good | 479.95 | 480.31333333333333 | 480.82 |
| Sega System C2 | segac2.cpp | True | puyopuy2 | Puyo Puyo 2 (Japan) | good | good | 1116.72 | 1122.7033333333334 | 1128.85 |
| Sega System E | segae.cpp | True | tetrisse | Tetris (Japan, System E) | good | good | 1188.81 | 1195.5533333333333 | 1199.4 |
| Sega System H1 | coolridr.cpp | True | coolridr | Cool Riders | imperfect | good | 356.91 | 357.7766666666667 | 358.55 |
| Sega UFO Board | segaufo.cpp | True | newufo | New UFO Catcher (standard) | preliminary | good | 3434.92 | 3457.3433333333332 | 3478.37 |
| Sega X-Board | segaxbd.cpp | True | abcop | A.B. Cop (World) (FD1094 317-0169b) | good | good | 1020.58 | 1029.3600000000001 | 1037.7 |
| Sega Y-Board | segaybd.cpp | True | rchase | Rail Chase (World) | good | good | 651.92 | 656.4066666666666 | 659.81 |
| Seibu SPI | seibuspi.cpp | True | rdft | Raiden Fighters (Germany) | imperfect | good | 788.92 | 798.4466666666667 | 809.6 |
| Semicom 68020 Hardware | dreamwld.cpp | True | cutefght | Cute Fighter | good | good | 1287.46 | 1309.32 | 1329.81 |
| Seta Aleck64 | aleck64.cpp | True | starsldr | Star Soldier: Vanishing Earth | imperfect | good | 80.49 | 80.92333333333333 | 81.33 |
| Seta Hardware | seta.cpp | True | msgundam | Mobile Suit Gundam | good | good | 2052.27 | 2068.6566666666668 | 2077.8 |
| Seta ST-0016 Based Hardware | simple_st0016.cpp | True | nratechu | Neratte Chu | good | good | 2083.01 | 2109.1766666666667 | 2125.8 |
| Sigma B-98 | sigmab98.cpp | True | pepsiman | PEPSI Man | good | good | 3328.65 | 3395.2333333333336 | 3458.54 |
| Slap Shot Hardware | slapshot.cpp | True | opwolf3 | Operation Wolf 3 (World) | good | good | 1003.44 | 1009.63 | 1016.15 |
| SNES Bootleg | snesb.cpp | True | ffight2b | Final Fight 2 (SNES bootleg) | imperfect | good | 611.87 | 613.7 | 615.26 |
| SNK Alpha 68K Hardware | alpha68k.cpp | True | paddlema | Paddle Mania | good | good | 2810.01 | 2830.34 | 2859.02 |
| SNK Hardware | snk.cpp | True | ikari | Ikari Warriors (US JAMMA) | good | good | 2650.26 | 2665.09 | 2679.34 |
| Snow Bros Hardware | snowbros.cpp | True | cookbib2 | Cookie & Bibi 2 (set 1) | good | good | 2099.92 | 2104.7433333333333 | 2109.09 |
| Sony ZN1/ZN2 | zn.cpp | True | raystorm | Ray Storm (Ver 2.06A) | imperfect | good | 167.8 | 168.26333333333335 | 169.18 |
| Space Invaders / Qix Silver Anniversary Edition Hardware | invqix.cpp | True | invqix | Space Invaders / Qix Silver Anniversary Edition (Ver. 2.03) | good | good | 607.44 | 607.9233333333334 | 608.44 |
| SSV | ssv.cpp | True | cairblad | Change Air Blade (Japan) | good | good | 929.38 | 931.2933333333333 | 932.84 |
| Status Trivia Hardware | statriv2.cpp | True | hangman | Hangman | good | good | 8652.07 | 8666.276666666667 | 8677.88 |
| SunPlus plug & plays | vii.cpp | False | vii | Vii | imperfect | good | 438.62 | 439.6566666666667 | 440.93 |
| Taito Air System | taitoair.cpp | True | topland | Top Landing (World) | imperfect | good | 255.96 | 259.41999999999996 | 261.27 |
| Taito B System | taito_b.cpp | True | pbobble | Puzzle Bobble (Japan, B-System) | good | good | 1748.18 | 1777.67 | 1797.19 |
| Taito F2 System | taito_f2.cpp | True | cameltry | Cameltry (US, YM2610) | good | good | 1334.12 | 1356.04 | 1370.89 |
| Taito F3 System | taito_f3.cpp | True | puchicar | Puchi Carat (Ver 2.02O 1997/10/29) | imperfect | good | 322.29 | 324.35333333333335 | 327.69 |
| Taito G-NET | taitogn.cpp | True | spuzbobl | Super Puzzle Bobble (V2.05O 1999/2/24 18:00) | imperfect | good | 147.4 | 148.49 | 149.59 |
| Taito H System | taito_h.cpp | True | syvalion | Syvalion (Japan) | good | good | 1861.12 | 1878.3366666666666 | 1893.8 |
| Taito JC | taitojc.cpp | True | dendego | Densha de GO! (Ver 2.2 J) | imperfect | good | 143.32 | 145.23666666666665 | 146.26 |
| Taito L System | taito_l.cpp | True | horshoes | American Horseshoes (US) | good | good | 3491.61 | 3517.5033333333336 | 3537.15 |
| Taito O System | taito_o.cpp | False | parentj | Parent Jack | preliminary | preliminary | 2062.54 | 2084.8033333333333 | 2110.49 |
| Taito Power-JC | taitopjc.cpp | True | optiger | Operation Tiger (Ver 2.14 O) | preliminary | preliminary | 120.85 | 123.01333333333334 | 124.65 |
| Taito SJ | taitosj.cpp | True | alpine | Alpine Ski (set 1) | good | good | 2651.75 | 2670.91 | 2683.41 |
| Taito X System | taito_x.cpp | True | ballbros | Balloon Brothers | good | good | 2367.37 | 2390.5166666666664 | 2414.02 |
| Taito Z System | taito_z.cpp | True | racingb | Racing Beat (World) | imperfect | good | 824.62 | 829.04 | 832.73 |
| The NewZealand Story Hardware | tnzs.cpp | True | tnzs | The NewZealand Story (World, new version) (P0-043A PCB) | good | good | 822.12 | 824.04 | 826.28 |
| TIA-MC1 | tiamc1.cpp | True | kot | Kot-Rybolov | imperfect | good | 767.52 | 771.9566666666667 | 774.2 |
| Toaplan Hardware | toaplan1.cpp | True | zerowing | Zero Wing (2P set) | good | good | 1243.31 | 1247.6433333333332 | 1250.78 |
| Tournament Table Hardware | tourtabl.cpp | True | tourtabl | Tournament Table (set 1) | good | good | 1592.34 | 1594.7933333333333 | 1597.44 |
| Tumble Pop Bootleg Hardware | tumbleb.cpp | True | metlsavr | Metal Saver | good | good | 1818.49 | 1824.9 | 1831.9 |
| Turret Tower Hardware | turrett.cpp | True | turrett | Turret Tower | good | good | 321.48 | 321.55333333333334 | 321.64 |
| TV test pattern generator | testpat.cpp | False | tp1985 | TV Test Pattern Generator 1985 | good | good | 85.26 | 85.6 | 86.19 |
| TX-1 Hardware | tx1.cpp | True | tx1 | TX-1 (World) | imperfect | good | 589.28 | 589.7166666666667 | 590.02 |
| Unico Hardware | unico.cpp | True | burglarx | Burglar X | good | good | 2159.87 | 2214.6633333333334 | 2255.17 |
| Vamp x1/2 Hardware | vamphalf.cpp | True | toyland | Toy Land Adventure | good | good | 1265.75 | 1270.21 | 1273.03 |
| Vectrex based hardware | vectrex.cpp | True | raaspec | Spectrum I+ | preliminary | preliminary | 2746.01 | 2769.7566666666667 | 2782.83 |
| Vectrex | vectrex.cpp | False | vectrex | Vectrex | good | good | 2285.34 | 2317.443333333333 | 2348.62 |
| VIC Dual | vicdual.cpp | True | pulsar | Pulsar | imperfect | good | 6518.68 | 6547.573333333334 | 6569.38 |
| VS Unisystem | vsnes.cpp | True | suprmrio | Vs. Super Mario Bros. (set SM4-4 E) | good | good | 1781.76 | 1796.7533333333333 | 1804.55 |
| Williams 6809 Hardware | williams.cpp | True | defender | Defender (Red label) | good | good | 4551.54 | 4617.98 | 4672.19 |
| XaviX plug & plays | xavix.cpp | False | namcons1 | Let's! TV Play Classic - Namco Nostalgia 1 (Japan) | imperfect | good | 220.65 | 252.95333333333335 | 274.97 |
| Zaxxon Hardware | zaxxon.cpp | True | zaxxon | Zaxxon (set 1, rev D) | imperfect | good | 6972.49 | 7097.116666666667 | 7176.54 |
