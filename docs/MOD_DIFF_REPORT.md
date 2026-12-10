# 宝可梦银 汉化 v1.5 AI 改版 — 完整底层字节改动报告

- **基准 ROM**：宝可梦银 汉化 v1.5（MD5: `1e4933a08e73649a24b525791b71bd9a`）
- **改版后 ROM MD5**：`e85651af12cbc24d0f09d16db88e1df3`
- **总改动区域**：156 处，共 2405 字节
- **用途**：方便人类开发者或未来任何 AI 助手直接结合 `pokesilver.sym` 符号表快速复盘、理解并二次修改每一处汇编钩子。

| # | 文件偏移 | 大小 | 所属符号 (Bank:Addr) | 原字节 (前12B) | 改后字节 (前12B) |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | `0x009062` | 3B | `CheckShininess+0x0` (02:5062) | `69 60 7e` | `c3 a0 7c` |
| 2 | `0x00BCA0` | 20B | `SlotMachinePals+0x83` (02:7c1d) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `69 60 2a fe ff 20 07 7e fe ff 20 02 ...` |
| 3 | `0x00DA08` | 3B | `GeneratePartyMonStats.next+0x27` (03:59e1) | `af 06 0a` | `cd 90 7c` |
| 4 | `0x00DABE` | 1B | `GeneratePartyMonStats.initstats+0x4` (03:5aba) | `20` | `18` |
| 5 | `0x00DAD2` | 1B | `GeneratePartyMonStats.generatestats+0x6` (03:5acc) | `00` | `01` |
| 6 | `0x00DD07` | 5B | `SendGetMonIntoFromBox.okay12+0x3d` (03:5cca) | `06 01 cd f7 61` | `cd b0 7c 00 00` |
| 7 | `0x00DF73` | 3B | `SendMonIntoBox.loop+0x5d` (03:5f16) | `af 06 0a` | `cd a0 7c` |
| 8 | `0x00E9BF` | 3B | `PokeBallEffect+0x4` (03:69bb) | `c2 70 78` | `00 00 00` |
| 9 | `0x00E9D5` | 5B | `PokeBallEffect+0x1a` (03:69bb) | `fa 6c ad fe 14` | `cd b8 7b 00 00` |
| 10 | `0x00EB61` | 3B | `PokeBallEffect.load_data+0x21` (03:6b40) | `21 4f cb` | `cd 00 7b` |
| 11 | `0x00EB80` | 3B | `PokeBallEffect.Transformed+0x0` (03:6b80) | `fa ef d0` | `cd 70 7c` |
| 12 | `0x00EC43` | 5B | `PokeBallEffect.SendToPC+0x3` (03:6c40) | `3e 09 cd 55 2d` | `cd d4 7b 00 00` |
| 13 | `0x00EC54` | 5B | `PokeBallEffect.SendToPC+0x14` (03:6c40) | `21 e9 cf cb fe` | `cd 30 7b 00 00` |
| 14 | `0x00ECC1` | 3B | `PokeBallEffect.SkipBoxMonNickname+0x14` (03:6cad) | `21 a4 6e` | `cd 21 7c` |
| 15 | `0x00ED01` | 2B | `PokeBallEffect.toss+0x8` (03:6cf9) | `60 2f` | `e0 7c` |
| 16 | `0x00EE8B` | 11B | `Text_GotchaMonWasCaught+0x9` (03:6e82) | `11 00 00 cd 3a 3c cd 37 03 11 4c` | `cd 10 7b 00 00 00 00 00 00 00 00` |
| 17 | `0x00EE97` | 3B | `Text_GotchaMonWasCaught+0x15` (03:6e82) | `cd 3a 3c` | `00 00 00` |
| 18 | `0x00FB00` | 13B | `KnowsMove.KnowsMoveText+0x3e` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `21 4f cb fa 16 d1 3d c8 21 0c 7b c9 ...` |
| 19 | `0x00FB10` | 6B | `KnowsMove.KnowsMoveText+0x4e` (03:7ac2) | `00 00 00 00 00 00` | `fa 16 d1 3d c0 11` |
| 20 | `0x00FB18` | 8B | `KnowsMove.KnowsMoveText+0x56` (03:7ac2) | `00 00 00 00 00 00 00 00` | `cd 3a 3c cd 37 03 11 4c` |
| 21 | `0x00FB21` | 4B | `KnowsMove.KnowsMoveText+0x5f` (03:7ac2) | `00 00 00 00` | `cd 3a 3c c9` |
| 22 | `0x00FB30` | 11B | `KnowsMove.KnowsMoveText+0x6e` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00` | `21 e9 cf fa 16 d1 3d c0 cb fe c9` |
| 23 | `0x00FB40` | 1B | `KnowsMove.KnowsMoveText+0x7e` (03:7ac2) | `00` | `02` |
| 24 | `0x00FB42` | 20B | `KnowsMove.KnowsMoveText+0x80` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `a0 02 50 a4 02 a0 a8 02 f0 ac 02 40 ...` |
| 25 | `0x00FB57` | 21B | `KnowsMove.KnowsMoveText+0x95` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `a0 03 50 a4 03 a0 a8 03 f0 ac 03 40 ...` |
| 26 | `0x00FB6D` | 19B | `KnowsMove.KnowsMoveText+0xab` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `21 40 7b 19 19 19 2a 47 2a 66 6f c9 ...` |
| 27 | `0x00FB81` | 7B | `KnowsMove.KnowsMoveText+0xbf` (03:7ac2) | `00 00 00 00 00 00 00` | `40 2a f5 fa 59 ce ea` |
| 28 | `0x00FB89` | 23B | `KnowsMove.KnowsMoveText+0xc7` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `40 f1 12 13 0b 78 b1 20 ea c9 fa bc ...` |
| 29 | `0x00FBA1` | 7B | `KnowsMove.KnowsMoveText+0xdf` (03:7ac2) | `00 00 00 00 00 00 00` | `c5 79 cd 6a 7b 78 ea` |
| 30 | `0x00FBA9` | 30B | `KnowsMove.KnowsMoveText+0xe7` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `40 7e c1 fe 14 38 05 05 20 e6 37 c9 ...` |
| 31 | `0x00FBC8` | 157B | `KnowsMove.KnowsMoveText+0x106` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `40 e1 d1 c1 38 04 3e 01 b7 c9 af c9 ...` |
| 32 | `0x00FC70` | 18B | `KnowsMove.KnowsMoveText+0x1ae` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `fa ef d0 fe c9 c8 3e ff ea f5 d0 ea ...` |
| 33 | `0x00FC90` | 13B | `KnowsMove.KnowsMoveText+0x1ce` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `06 0a fa 16 d1 a7 c8 fa 5f ce e6 0f ...` |
| 34 | `0x00FC9E` | 12B | `KnowsMove.KnowsMoveText+0x1dc` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00` | `c0 3e 06 0a fa 16 d1 a7 c8 3e ff c9` |
| 35 | `0x00FCB0` | 23B | `KnowsMove.KnowsMoveText+0x1ee` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `fa 08 d0 a7 20 1d fa 04 d0 fe fd 28 ...` |
| 36 | `0x00FCC8` | 16B | `KnowsMove.KnowsMoveText+0x206` (03:7ac2) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `19 3e ff 1e 0c 22 1d 20 fc d1 e1 06 ...` |
| 37 | `0x00FCE0` | 9B | `KnowsMove.KnowsMoveText+0x21e` (03:7ac2) | `00 00 00 00 00 00 00 00 00` | `fa 02 d0 fe 01 c8 c3 60 2f` |
| 38 | `0x01039E` | 3B | `DoPlayerMovement.CheckLandPerms+0x0` (04:439e) | `fa a7 ce` | `c3 60 7e` |
| 39 | `0x012B1A` | 2B | `StartMenu.Items+0x24` (04:6af6) | `8f 6c` | `b0 7e` |
| 40 | `0x012B49` | 4B | `StartMenu.ExitString+0x0` (04:6b49) | `08 c0 05 73` | `07 23 0d 47` |
| 41 | `0x013E60` | 75B | `ContestReturnMons.done+0x11` (04:7e4f) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `f0 aa e6 02 28 3f fa 0b d2 e6 f0 fe ...` |
| 42 | `0x013EB0` | 11B | `ContestReturnMons.done+0x61` (04:7e4f) | `00 00 00 00 00 00 00 00 00 00 00` | `3e 40 21 45 41 cd 15 33 3e 04 c9` |
| 43 | `0x02C127` | 1B | `DrawPlayerPartyIconHUDBorder.tiles_end+0x19` (0b:410e) | `c0` | `00` |
| 44 | `0x0351B0` | 5B | `BattleCommand_ApplyDamage+0x0` (0d:51b0) | `3e 05 cd b9 3a` | `cd 9b 7f 00 00` |
| 45 | `0x037F9B` | 101B | `AppearUserRaiseSub+0x7` (0d:7f94) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `fa 98 d9 a7 28 5a f0 e6 a7 28 55 fa ...` |
| 46 | `0x03978A` | 2B | `ReadTrainerParty.done+0x1` (0e:5789) | `d4 58` | `fa 74` |
| 47 | `0x0397C5` | 3B | `TrainerType2.loop+0x4` (0e:57c1) | `ea 40 d0` | `cd c0 74` |
| 48 | `0x039BEE` | 2B | `WillGroup+0x8` (0e:5be6) | `62 f8` | `5e ca` |
| 49 | `0x039BF1` | 1B | `WillGroup+0xb` (0e:5be6) | `5e` | `d8` |
| 50 | `0x039BF4` | 4B | `WillGroup+0xe` (0e:5be6) | `03 8e 08 5e` | `8e 3b 5e 8a` |
| 51 | `0x039BFA` | 4B | `WillGroup+0x14` (0e:5be6) | `73 49 79 5e` | `5f 5e ca bc` |
| 52 | `0x039C00` | 4B | `WillGroup+0x1a` (0e:5be6) | `ae 85 22 5e` | `85 5e 39 7e` |
| 53 | `0x039C06` | 2B | `WillGroup+0x20` (0e:5be6) | `62 f8` | `5e ca` |
| 54 | `0x039C09` | 1B | `WillGroup+0x23` (0e:5be6) | `5e` | `d8` |
| 55 | `0x039C3A` | 3B | `BrunoGroup+0x8` (0e:5c32) | `e4 62 5b` | `a7 5b d8` |
| 56 | `0x039C40` | 4B | `BrunoGroup+0xe` (0e:5c32) | `cf 18 88 c1` | `88 19 aa b3` |
| 57 | `0x039C46` | 4B | `BrunoGroup+0x14` (0e:5c32) | `09 08 07 b7` | `df b7 d8 09` |
| 58 | `0x039C4C` | 4B | `BrunoGroup+0x1a` (0e:5c32) | `14 59 c9 9d` | `59 58 e7 ae` |
| 59 | `0x039C52` | 4B | `BrunoGroup+0x20` (0e:5c32) | `9d c1 e9 ee` | `ee 59 d8 ae` |
| 60 | `0x039C5F` | 1B | `KarenGroup+0x8` (0e:5c57) | `1c` | `b9` |
| 61 | `0x039C61` | 2B | `KarenGroup+0xa` (0e:5c57) | `b9 d4` | `5c ec` |
| 62 | `0x039C65` | 4B | `KarenGroup+0xe` (0e:5c57) | `4e 33 ec 50` | `50 bc 4e ca` |
| 63 | `0x039C6B` | 4B | `KarenGroup+0x14` (0e:5c57) | `7a b4 ae c2` | `5f 57 08 5e` |
| 64 | `0x039C71` | 4B | `KarenGroup+0x1a` (0e:5c57) | `62 12 e4 b9` | `b9 f7 d8 c4` |
| 65 | `0x039C77` | 2B | `KarenGroup+0x20` (0e:5c57) | `2e e4` | `7e f2` |
| 66 | `0x039C7A` | 1B | `KarenGroup+0x23` (0e:5c57) | `f2` | `bc` |
| 67 | `0x039C84` | 3B | `KogaGroup+0x8` (0e:5c7c) | `68 a9 e2` | `bc 5b 5e` |
| 68 | `0x039C8A` | 4B | `KogaGroup+0xe` (0e:5c7c) | `30 10 5e 5c` | `5e 4f bc ca` |
| 69 | `0x039C90` | 4B | `KogaGroup+0x14` (0e:5c7c) | `b6 81 99 bf` | `bf 99 26 5c` |
| 70 | `0x039C96` | 4B | `KogaGroup+0x1a` (0e:5c7c) | `6b 97 bc 5c` | `bc 7e 57 08` |
| 71 | `0x039C9C` | 3B | `KogaGroup+0x20` (0e:5c7c) | `68 62 11` | `11 d8 6d` |
| 72 | `0x039CA9` | 4B | `ChampionGroup+0x8` (0e:5ca1) | `af f0 39 3f` | `38 d8 57 3b` |
| 73 | `0x039CB0` | 1B | `ChampionGroup+0xf` (0e:5ca1) | `ef` | `c8` |
| 74 | `0x039CB2` | 1B | `ChampionGroup+0x11` (0e:5ca1) | `3f` | `d8` |
| 75 | `0x039CB5` | 3B | `ChampionGroup+0x14` (0e:5ca1) | `56 ef 3b` | `c8 3b 7e` |
| 76 | `0x039CBB` | 1B | `ChampionGroup+0x1a` (0e:5ca1) | `11` | `59` |
| 77 | `0x039CBD` | 1B | `ChampionGroup+0x1c` (0e:5ca1) | `9d` | `11` |
| 78 | `0x039CC1` | 4B | `ChampionGroup+0x20` (0e:5ca1) | `35 11 a3 3f` | `7e 59 11 a3` |
| 79 | `0x039CC7` | 4B | `ChampionGroup+0x26` (0e:5ca1) | `7e db c8 3f` | `c8 57 7e d8` |
| 80 | `0x03B4C0` | 84B | `GruntFGroup+0x4d` (0e:7473) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `c5 47 cd cf 74 20 02 06 64 78 ea 40 ...` |
| 81 | `0x03B515` | 7B | `GruntFGroup+0xa2` (0e:7473) | `00 00 00 00 00 00 00` | `19 cd 24 75 e1 11 30` |
| 82 | `0x03B51D` | 27B | `GruntFGroup+0xaa` (0e:7473) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `19 0d 20 eb c3 d4 58 c5 2a 57 7e 5f ...` |
| 83 | `0x03B539` | 59B | `GruntFGroup+0xc6` (0e:7473) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `21 71 75 09 46 af 4f 67 6f 3e 08 f5 ...` |
| 84 | `0x03B580` | 22B | `GruntFGroup+0x10d` (0e:7473) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `cd cf 74 c0 fa 97 d9 a7 c8 21 03 d1 ...` |
| 85 | `0x03CD23` | 1B | `HandleEnemyMonFaint+0x27` (0f:4cfc) | `3c` | `0a` |
| 86 | `0x03CF6E` | 1B | `WinTrainerBattle+0x29` (0f:4f45) | `28` | `0a` |
| 87 | `0x03CFD5` | 3B | `WinTrainerBattle.done+0x1c` (0f:4fb9) | `c3 8a 3b` | `c9 00 00` |
| 88 | `0x03CFDB` | 3B | `WinTrainerBattle.KeepItAll+0x3` (0f:4fd8) | `c3 8a 3b` | `c9 00 00` |
| 89 | `0x03E140` | 3B | `BattleMenu_Pack.UseItem+0x0` (0f:6140) | `fa 4f d1` | `cd b2 7f` |
| 90 | `0x03E971` | 5B | `LoadEnemyMon.Happiness+0x13` (0f:695e) | `3e 0c cd 55 2d` | `cd e1 6c 00 00` |
| 91 | `0x03ECD4` | 25B | `LoadHPExpBarGFX+0x0` (0f:6cd4) | `11 d4 4b 21 c0 96 01 04 3e cd 28 0e ...` | `cd 2a 7e 28 05 3e 02 cd 55 2d c3 a6 ...` |
| 92 | `0x03EE2F` | 3B | `GiveExperiencePoints.no_boost+0x2c` (0f:6e03) | `cd d8 0e` | `00 00 00` |
| 93 | `0x03EE3D` | 3B | `GiveExperiencePoints.no_boost+0x3a` (0f:6e03) | `cd 50 70` | `00 00 00` |
| 94 | `0x03F56B` | 2B | `ExitBattle.CleanUpBattleRAM+0x1` (0f:756a) | `a6 77` | `d4 6c` |
| 95 | `0x03FFB2` | 78B | `BattleCommandPointers+0x15f` (0f:7e53) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `fa 16 d1 3d 28 44 fa 4f d1 a7 c8 af ...` |
| 96 | `0x09615E` | 2B | `IndigoPlateauPokecenter1F_MapAttributes+0x9` (25:6155) | `5d 4a` | `40 64` |
| 97 | `0x0E19B2` | 2B | `_UnownPuzzle+0x36` (38:597c) | `8f 5f` | `90 7f` |
| 98 | `0x0E1C0B` | 3B | `PlaceUnownPuzzlePieceGFX+0x0` (38:5c0b) | `3e 02 cd` | `c3 9f 7f` |
| 99 | `0x0E1C2D` | 3B | `FillUnoccupiedPuzzleSpace+0x0` (38:5c2d) | `3e 02 cd` | `c3 bf 7f` |
| 100 | `0x0E3F90` | 7B | `BillsPC_PlaceChangeBoxString+0x21` (38:7f6f) | `00 00 00 00 00 00 00` | `cd 8f 5f 11 c4 46 21` |
| 101 | `0x0E3F98` | 51B | `BillsPC_PlaceChangeBoxString+0x29` (38:7f6f) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `8c 01 0a 3e c3 28 0e 3e 02 cd 4f 5c ...` |
| 102 | `0x0E3FCC` | 38B | `BillsPC_PlaceChangeBoxString+0x5d` (38:7f6f) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `fe 06 38 05 d6 06 04 18 f7 a7 c8 fe ...` |
| 103 | `0x16A000` | 105B | `HallOfFame_MapEvents+0x6f5` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `6a 47 4c da 61 4e 08 40 60 4c 4e 62 ...` |
| 104 | `0x16A06A` | 38B | `HallOfFame_MapEvents+0x75f` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `21 f1 60 09 7e ea 95 d9 fa 92 d9 fe ...` |
| 105 | `0x16A091` | 19B | `HallOfFame_MapEvents+0x786` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `09 46 fa 93 d9 a0 20 ed fa 93 d9 b0 ...` |
| 106 | `0x16A0A5` | 76B | `HallOfFame_MapEvents+0x79a` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `09 7e ea 18 d1 3e 01 ea 1b d1 3e 81 ...` |
| 107 | `0x16A0F2` | 97B | `HallOfFame_MapEvents+0x7e7` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `1e 3c 5a 64 6a 47 4c 0f 63 4e 08 40 ...` |
| 108 | `0x16A154` | 23B | `HallOfFame_MapEvents+0x849` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `60 69 29 54 5d 29 29 19 7c a7 7d 28 ...` |
| 109 | `0x16A16C` | 36B | `HallOfFame_MapEvents+0x861` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `60 69 29 29 54 5d 29 29 29 e5 29 c1 ...` |
| 110 | `0x16A191` | 73B | `HallOfFame_MapEvents+0x886` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `21 eb 60 09 7e ea 18 d1 3e 01 ea 1b ...` |
| 111 | `0x16A1DB` | 115B | `HallOfFame_MapEvents+0x8d0` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `18 7a 0b c3 0f bf 10 be 11 2d 18 a4 ...` |
| 112 | `0x16A24F` | 15B | `HallOfFame_MapEvents+0x944` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `09 0d 01 d7 10 c6 18 40 0b 06 0f b4 ...` |
| 113 | `0x16A25F` | 17B | `HallOfFame_MapEvents+0x954` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `10 be 11 2d 18 a4 10 72 01 01 07 12 ...` |
| 114 | `0x16A271` | 22B | `HallOfFame_MapEvents+0x966` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `05 df 01 d7 4f 07 84 0f ce 08 8d 09 ...` |
| 115 | `0x16A288` | 3B | `HallOfFame_MapEvents+0x97d` (5a:590b) | `00 00 00` | `01 db 57` |
| 116 | `0x16A28C` | 13B | `HallOfFame_MapEvents+0x981` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `01 0d 01 0d 18 7e 0b cb 08 ec 01 03 ...` |
| 117 | `0x16A29A` | 11B | `HallOfFame_MapEvents+0x98f` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00` | `09 7b 05 ea 13 01 07 1e 01 d7 57` |
| 118 | `0x16A2A6` | 49B | `HallOfFame_MapEvents+0x99b` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `08 8f 11 bc 01 d7 10 be 11 2d 18 a4 ...` |
| 119 | `0x16A2D8` | 35B | `HallOfFame_MapEvents+0x9cd` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `09 2a 13 0b 08 fc 01 0d 01 0d 4f 11 ...` |
| 120 | `0x16A2FC` | 19B | `HallOfFame_MapEvents+0x9f1` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `10 45 0f a9 09 78 13 6b 13 f5 0b 88 ...` |
| 121 | `0x16A310` | 154B | `HallOfFame_MapEvents+0xa05` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `18 7a 0b c3 0f bf 11 8a 0a 9b 10 be ...` |
| 122 | `0x16A3AB` | 16B | `HallOfFame_MapEvents+0xaa0` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `05 df 01 03 51 12 ec 10 c6 18 40 0c ...` |
| 123 | `0x16A3BC` | 19B | `HallOfFame_MapEvents+0xab1` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `11 8a 0a 9b 10 be 11 2d 10 72 01 01 ...` |
| 124 | `0x16A3D0` | 20B | `HallOfFame_MapEvents+0xac5` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `05 df 01 d7 4f 07 84 0f ce 0f 65 08 ...` |
| 125 | `0x16A3E5` | 3B | `HallOfFame_MapEvents+0xada` (5a:590b) | `00 00 00` | `01 db 57` |
| 126 | `0x16A3E9` | 26B | `HallOfFame_MapEvents+0xade` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `10 c6 18 40 0a 7d 0f f0 01 d7 4f 18 ...` |
| 127 | `0x16A404` | 25B | `HallOfFame_MapEvents+0xaf9` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00 ...` | `05 df 01 03 51 19 60 08 69 09 ed 0c ...` |
| 128 | `0x16A41E` | 5B | `HallOfFame_MapEvents+0xb13` (5a:590b) | `00 00 00 00 00` | `05 df 01 03 57` |
| 129 | `0x16A442` | 12B | `HallOfFame_MapEvents+0xb37` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00 00` | `04 0d 05 01 10 01 0d 06 02 10 01 0d` |
| 130 | `0x16A44F` | 9B | `HallOfFame_MapEvents+0xb44` (5a:590b) | `00 00 00 00 00 00 00 00 00` | `01 14 01 03 0e 01 10 03 02` |
| 131 | `0x16A459` | 2B | `HallOfFame_MapEvents+0xb4e` (5a:590b) | `00 00` | `04 10` |
| 132 | `0x16A45C` | 2B | `HallOfFame_MapEvents+0xb51` (5a:590b) | `00 00` | `fe 46` |
| 133 | `0x16A461` | 2B | `HallOfFame_MapEvents+0xb56` (5a:590b) | `00 00` | `04 11` |
| 134 | `0x16A464` | 2B | `HallOfFame_MapEvents+0xb59` (5a:590b) | `00 00` | `3f 47` |
| 135 | `0x16A469` | 5B | `HallOfFame_MapEvents+0xb5e` (5a:590b) | `00 00 00 00 00` | `07 37 0b 07 06` |
| 136 | `0x16A46F` | 2B | `HallOfFame_MapEvents+0xb64` (5a:590b) | `00 00` | `ff ff` |
| 137 | `0x16A473` | 8B | `HallOfFame_MapEvents+0xb68` (5a:590b) | `00 00 00 00 00 00 00 00` | `d7 47 ff ff 39 0b 0f 06` |
| 138 | `0x16A47C` | 2B | `HallOfFame_MapEvents+0xb71` (5a:590b) | `00 00` | `ff ff` |
| 139 | `0x16A480` | 11B | `HallOfFame_MapEvents+0xb75` (5a:590b) | `00 00 00 00 00 00 00 00 00 00 00` | `da 47 ff ff 23 0f 0f 02 22 ff ff` |
| 140 | `0x16A48D` | 8B | `HallOfFame_MapEvents+0xb82` (5a:590b) | `00 00 00 00 00 00 00 00` | `e1 47 ff ff 04 0d 14 07` |
| 141 | `0x16A496` | 2B | `HallOfFame_MapEvents+0xb8b` (5a:590b) | `00 00` | `ff ff` |
| 142 | `0x16A49A` | 8B | `HallOfFame_MapEvents+0xb8f` (5a:590b) | `00 00 00 00 00 00 00 00` | `29 27 7b 07 2f 0d 05 06` |
| 143 | `0x16A4A3` | 3B | `HallOfFame_MapEvents+0xb98` (5a:590b) | `00 00 00` | `ff ff 90` |
| 144 | `0x16A4A7` | 8B | `HallOfFame_MapEvents+0xb9c` (5a:590b) | `00 00 00 00 00 00 00 00` | `e4 47 7c 07 91 0d 04 16` |
| 145 | `0x16A4B0` | 3B | `HallOfFame_MapEvents+0xba5` (5a:590b) | `00 00 00` | `ff ff b0` |
| 146 | `0x16A4B4` | 8B | `HallOfFame_MapEvents+0xba9` (5a:590b) | `00 00 00 00 00 00 00 00` | `05 48 7c 07 3c 06 14 06` |
| 147 | `0x16A4BD` | 2B | `HallOfFame_MapEvents+0xbb2` (5a:590b) | `00 00` | `ff ff` |
| 148 | `0x16A4C1` | 4B | `HallOfFame_MapEvents+0xbb6` (5a:590b) | `00 00 00 00` | `f6 60 ff ff` |
| 149 | `0x1C5C2C` | 7B | `Menu6Desc+0x0` (71:5c2c) | `44 28 7c 10 fe 28 c6` | `26 54 f6 00 76 54 b6` |
| 150 | `0x1C5C34` | 4B | `Menu6Desc+0x8` (71:5c2c) | `be 0a fe 9a` | `28 ae ba aa` |
| 151 | `0x1C5C39` | 2B | `Menu6Desc+0xd` (71:5c2c) | `ca 9a` | `e4 3a` |
| 152 | `0x1C5C3C` | 7B | `Menu6Desc+0x10` (71:5c2c) | `10 fe 10 38 54 ba 10` | `48 be 6a aa f6 22 e2` |
| 153 | `0x1C5C44` | 1B | `Menu6Desc+0x18` (71:5c2c) | `28` | `10` |
| 154 | `0x1C5C46` | 5B | `Menu6Desc+0x1a` (71:5c2c) | `54 08 fe 38 d6` | `ba 10 38 14 fe` |
| 155 | `0x1C5C4C` | 7B | `Menu6Desc+0x20` (71:5c2c) | `28 7c 54 7c 54 fe 10` | `fe 04 74 54 74 04 0c` |
| 156 | `0x1C5C54` | 7B | `Menu6Desc+0x28` (71:5c2c) | `00 00 00 00 00 00 00` | `24 fe 6c be 64 18 e0` |
