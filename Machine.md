Registry Nameの `{PREFIX}` は、[Tier](Tier)項の各「このTierのPrefix」の2番目が入ります。

**オリジナル**では、`tile.block{Unlocalized Name}.name`でTranslation Keyが、  
**リメイク**では、`tile.{Unlocalized Name}.name`でTranslation Keyが取得できます。

ブロックのモデルは、フルブロック状態では基本的に内側から、筐体→識別板→搬入出口。  
パイプ状態は未定。

***

## Tier 0 ~
### Clay Work Table / 粘土作業台
|               | Registry Name             | Meta   | Unlocalized Name |
| ------------- | ------------------------- | ------ | ---------------- |
| **オリジナル** | `clayium:clayworktable`   | 未使用 | ClayWorkTable
| **リメイク**   | `clayium:clay_work_table` | 未使用 | clay_work_table


Tooltips:  
 | Shift Upped     | Shift Downed |
 | --------------- | ------------ |
 | 工業化への第一歩 | (同文)        |


### Clay Crafting Board / 粘土作業板
|               | Registry Name                 | Meta   |
| ------------- | ----------------------------- | ------ |
| **オリジナル** | `clayium:claycraftingtable`   | 未使用 |
| **リメイク**   | `clayium:clay_crafting_board` | 未使用 |

Tooltips:
 | Shift Upped                                  | Shift Downed                                            |
 | -------------------------------------------- | ------------------------------------------------------- |
 | ちょっと便利な作業台<br>--詳細は**Shift**キー-- | ちょっと便利な作業台<br>クラフト時隣接チェストにアクセス可能 |


***

## Tier 1 ~
### Machine Hull / マシン筐体
|               | Registry Name                   | Meta   |
| ------------- | ------------------------------- | ------ |
| **オリジナル** | `clayium:machinehull`           | 0 ~ 12 |
| **リメイク**   | `clayium:{PREFIX}_machine_hull` | 未使用 |

その他、AZ91DおよびZK60Aのものもあります。
|               | Registry Name                                              | Meta   |
| ------------- | ---------------------------------------------------------- | ------ |
| **オリジナル** | AZ91D: `clayium:az91dhull`<br>ZK60A: `clayium:zk60ahull`   | 未使用 |
| **リメイク**   | AZ91D: `clayium:az91d_hull`<br>ZK60A: `clayium:zk60a_hull` | 未使用 |


### Milling Machine / フライス盤
**オリジナル**のTier 1のものは、`clayium:elementalmillingmachine`ですが、**リメイク**では`clayium:clay_milling_machine`です。

|               | Registry Name                      | Meta   |
| ------------- | ---------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}millingmachine`   | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_milling_machine` | 未使用 |

Tooltips:  
 |        | Shift Upped | Shift Downed |
 | ------ | ----------- | ------------ |
 | Tier 1 | 初めての回路 | (同文)        |


### Bending Machine / プレート作成機
|               | Registry Name                      | Meta   |
| ------------- | ---------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}bendingmachine`   | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_bending_machine` | 未使用 |

Tooltips:  
 |        | Shift Upped | Shift Downed |
 | ------ | ----------- | ------------ |
 | Tier 1 | 初めての機械 | (同文)       |


### Wire Drawing Machine / ワイヤー圧延機
|               | Registry Name                           | Meta   |
| ------------- | --------------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}wiredraingmachine`     | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_wire_drawing_machine` | 未使用 |


### Pipe Drawing Machine / パイプ圧延機
|               | Registry Name                           | Meta   |
| ------------- | --------------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}pipedraingmachine`     | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_pipe_drawing_machine` | 未使用 |


### Cutting Machine / 切断機
|               | Registry Name                      | Meta   |
| ------------- | ---------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}cuttingmachine`   | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_cutting_machine` | 未使用 |


### Lathe / 旋盤
|               | Registry Name            | Meta   |
| ------------- | ------------------------ | ------ |
| **オリジナル** | `clayium:{PREFIX}lathe`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_lathe` | 未使用 |


### Cobblestone Generator / 丸石製造機
|               | Registry Name                            | Meta   |
| ------------- | ---------------------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}cobblestonegenerator`   | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_cobblestone_generator` | 未使用 |


### Water Wheel / 水車
|               | Registry Name                  | Meta   |
| ------------- | ------------------------------ | ------ |
| **オリジナル** | `clayium:{PREFIX}waterwheel`   | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_water_wheel` | 未使用 |

Tooltips:  
 | Shift Upped                                                      | Shift Downed |
 | ---------------------------------------------------------------- | ------------ |
 | 隣接する Tier 2, 3 機械にエネルギーを送る<br>--詳細は**Shift**キー-- | 隣接する Tier 2, 3 機械にエネルギーを送る<br>周囲 3x3x3 にある水流の数により<br>発生するエネルギーの強度が決まる |


***


## Tier 2 ~
### Condenser / コンデンサー
|               | Registry Name                | Meta   |
| ------------- | ---------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}condenser`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_condenser` | 未使用 |


### Grinder / 粉砕機
|               | Registry Name              | Meta   |
| ------------- | -------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}grinder`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_grinder` | 未使用 |

Tooltips:  
 |        | Shift Upped              | Shift Downed |
 | ------ | ------------------------ | ------------ |
 | Tier 1 | 高密度粘土鉱石を粉砕しよう | (同文)        |


### Decomposer / 分解機
|               | Registry Name                 | Meta   |
| ------------- | ----------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}decomposer`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_decomposer` | 未使用 |


***


## Tier 3 ~
### Energetic Clay Condenser / エネルギー粘土凝縮機
|               | Registry Name                                                                              | Meta   |
| ------------- | ------------------------------------------------------------------------------------------ | ------ |
| **オリジナル** | Mk1: `clayium:energeticclaycondenser`<br>Mk2: `clayium:energeticclaycondensermk2`          | 未使用 |
| **リメイク**   | Mk1: `clayium:energetic_clay_condenser_mk1`<br>Mk2: `clayium:energetic_clay_condenser_mk2` | 未使用 |

Tooltips:  
 |      | Shift Upped          | Shift Downed |
 | ---- | -------------------- | ------------ |
 | Mk 1 | 初めてのエネルギー粘土 | (同文)        |


### Assembler / 組立機
|               | Registry Name                | Meta   |
| ------------- | ---------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}assembler`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_assembler` | 未使用 |

Tooltips:  
 | Shift Upped                     | Shift Downed |
 | ------------------------------- | ------------ |
 | 複雑なレシピにウンザリしたあなたへ | (同文)        |


### Inscriber / 印刷機
|               | Registry Name                | Meta   |
| ------------- | ---------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}inscriber`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_inscriber` | 未使用 |


### Centrifuge/ 遠心分離機
|               | Registry Name                 | Meta   |
| ------------- | ----------------------------- | ------ |
| **オリジナル** | `clayium:{PREFIX}centrifuge`  | 未使用 |
| **リメイク**   | `clayium:{PREFIX}_centrifuge` | 未使用 |

Tooltips:  
 | Shift Upped          | Shift Downed |
 | -------------------- | ------------ |
 | 全自動粘土工場を作ろう | (同文)        |
