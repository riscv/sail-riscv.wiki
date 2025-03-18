This page lists extensions and other features that are not yet supported. See [the README](https://github.com/riscv/sail-riscv?tab=readme-ov-file#the-sail-specification-currently-captures-the-following-isa-extensions-and-features) for supported extensions.

## RVA23 Profile Extensions

The following extensions are included in the RVA23 Profile but have not yet been merged into the RISC-V Sail Model

### Mandatory Extensions
##### Unprivileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Zawrs | PR in Review | [Prashanth Mundkur](https://github.com/pmundkur) | [#777](https://github.com/riscv/sail-riscv/pull/777) |
| Zic64b | Just an architectural option, not really an extension. <br>Support will be added with config system. |  |  |
| Zicbop | Just hints. Assembly will be added with module system. | [MingZhu Yan](https://github.com/trdthg) | [#538](https://github.com/riscv/sail-riscv/pull/538) |
| Zihintntl | Just hints. Assembly will be added with module system. | [Jordan Carlin](https://github.com/jordancarlin) |  |
| Zihintpause | Just hints. Assembly will be added with module system. | [Jordan Carlin](https://github.com/jordancarlin) |  |
| Zimop | PR in Review | [Jordan Carlin](https://github.com/jordancarlin) | [#723](https://github.com/riscv/sail-riscv/pull/723) |
| Zcmop | PR in Review | [Jordan Carlin](https://github.com/jordancarlin) | [#723](https://github.com/riscv/sail-riscv/pull/723) |
| Zvfhmin | PR in Review | [Wenyu Huang](https://github.com/wwwwwwOwO) | [#785](https://github.com/riscv/sail-riscv/pull/785) |
| Zvbb | See [Vector Crypto Extensions](Extension-Roadmap#vector-crypto-extensions) | X | X |

##### Privileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| H/Sha | PR in Review | [Lowie Deferme](https://github.com/defermelowie) | [#612](https://github.com/riscv/sail-riscv/pull/612) |
| Sm1p13 | Developing | [Bill McSpadden](https://github.com/billmcspadden-riscv) |  |
| Ss1p13 | Developing | [Bill McSpadden](https://github.com/billmcspadden-riscv) |  |
| Ssnpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Supm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Ssstateen | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#694](https://github.com/riscv/sail-riscv/pull/694) |
| Svade | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#725](https://github.com/riscv/sail-riscv/pull/725) |
| Svnapot | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#393](https://github.com/riscv/sail-riscv/pull/393) |
| Svpbmt | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#393](https://github.com/riscv/sail-riscv/pull/393) |

### Optional Extensions
##### Unprivileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Zicfilp | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#361](https://github.com/riscv/sail-riscv/pull/361) |
| Zicfiss | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#377](https://github.com/riscv/sail-riscv/pull/377) |
| Zacas | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#285](https://github.com/riscv/sail-riscv/pull/285) |
| Zama16b | PR in Review | [Alasdair Armstrong](https://github.com/Alasdair) | [#467](https://github.com/riscv/sail-riscv/pull/467) |
| Zfbfmin | PR in Review |  |  |
| Zvfbfmin | PR in Review |  |  |
| Zvfbfwma | PR in Review |  |  |
| Zvfh | PR in Review | [Wenyu Huang](https://github.com/wwwwwwOwO) | [#785](https://github.com/riscv/sail-riscv/pull/785) |
| Zvbc | See [Vector Crypto Extensions](Extension-Roadmap#vector-crypto-extensions) | X | X |
| Zvkng | See [Vector Crypto Extensions](Extension-Roadmap#vector-crypto-extensions) | X | X |
| Zvksg | See [Vector Crypto Extensions](Extension-Roadmap#vector-crypto-extensions) | X | X |

##### Privileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sdtrig | PR in Review | [Yazan Hussnain](https://github.com/YazanHussnain-10x) | [#573](https://github.com/riscv/sail-riscv/pull/573) |
| Sspm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Ssstrict |  |  |  |
| Svadu | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#725](https://github.com/riscv/sail-riscv/pull/725) |


## Other Unprivileged Extensions

### Vector Crypto Extensions
| Extension | Status | Developer | PR/Issue |
| ----------| ----- | -----| --- |
| Zvbb | PR in Review | [Guan Jian](https://github.com/rez5427), [Nadime Barhoumi](https://github.com/nadime15) | [#790](https://github.com/riscv/sail-riscv/pull/790) |
| Zvbc | PR in Review | [Guan Jian](https://github.com/rez5427) | [#550](https://github.com/riscv/sail-riscv/pull/550) |
| Zvkb | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro), [Mingzhu Yan](https://github.com/trdthg), [Nadime Barhoumi](https://github.com/nadime15) | [#790](https://github.com/riscv/sail-riscv/pull/790) |
| Zvkg | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro) | [#241](https://github.com/riscv/sail-riscv/pull/241) |
| Zvkned | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro), [@KotorinMinami](https://github.com/KotorinMinami)| [#752](https://github.com/riscv/sail-riscv/pull/752) |
| Zvknh(ab) | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro) | [#235](https://github.com/riscv/sail-riscv/pull/235) |
| Zvksed | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro)  | [#245](https://github.com/riscv/sail-riscv/pull/245) |
| Zvksh | PR in Review | [Charalampos Mitrodimas](https://github.com/charmitro) | [#248](https://github.com/riscv/sail-riscv/pull/248) |
| Zvkn | Zvkned + Zvknhb + Zvkb + Zvkt | x | x |
| Zvknc | Zvkn + Zvbc | x | x |
| Zvkng | Zvkn + Zvkg | x | x |
| Zvks | Zvksed + Zvksh + Zvkb + Zvkt | x | x |
| Zvksc | Zvks + Zvbc | x | x |
| Zvksg | Zvks + Zvkg | x | x |
| Zvkt | Probably not relevant to the Sail model | | |

### Miscellaneous
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| E | Several PRs in Review | [Nathaniel Wesley Filardo](https://github.com/nwf) | [#646](https://github.com/riscv/sail-riscv/pull/646) |
| Zilsd | PR in Review | [Mingzhu Yan](https://github.com/trdthg) | [#765](https://github.com/riscv/sail-riscv/pull/765) |
| Zclsd | PR in Review | [Mingzhu Yan](https://github.com/trdthg) | [#765](https://github.com/riscv/sail-riscv/pull/765) |
| Zcmp | PR in Review | [Nadime Barhoumi](https://github.com/nadime15) | [#730](https://github.com/riscv/sail-riscv/pull/730) |
| Zcmt | PR in Review | [Nadime Barhoumi](https://github.com/nadime15) | [#757](https://github.com/riscv/sail-riscv/pull/757) |
| Zhinxmin | PR in Review | [Jordan Carlin](https://github.com/jordancarlin) | [#753](https://github.com/riscv/sail-riscv/pull/753) |


## Other Privileged Extensions
### Machine Mode
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sm1p12 |  |  |  |
| Smaia |  |  |  |
| Smcdeleg | PR in Review | [Andrew de los Reyes](https://github.com/adlr) | [#396](https://github.com/riscv/sail-riscv/pull/369) |
| Smcntrpmf | PR in Review | [Andrew de los Reyes](https://github.com/adlr) | [#265](https://github.com/riscv/sail-riscv/pull/265) |
| Smcsrind | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#491](https://github.com/riscv/sail-riscv/pull/491) |
| Smctr | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#491](https://github.com/riscv/sail-riscv/pull/491) |
| Smdbltrp | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#416](https://github.com/riscv/sail-riscv/pull/416) |
| Smepmp | PR in Review | [@KotorinMinami](https://github.com/KotorinMinami) | [#601](https://github.com/riscv/sail-riscv/pull/601) |
| Smmpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Smnpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Smrnmi |  PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#396](https://github.com/riscv/sail-riscv/pull/396) |
| Smstateen | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#694](https://github.com/riscv/sail-riscv/pull/694) |

### Supervisor Mode
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Ss1p12 |  |  |  |
| Ssaia |  |  |  |
| Ssccfg | PR in Review | [Andrew de los Reyes](https://github.com/adlr) | [#396](https://github.com/riscv/sail-riscv/pull/369) |
| Sscsrind | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#491](https://github.com/riscv/sail-riscv/pull/491) |
| Ssdbltrp | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#416](https://github.com/riscv/sail-riscv/pull/416) |
| Sspm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#454](https://github.com/riscv/sail-riscv/pull/454) |
| Ssqosid | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#379](https://github.com/riscv/sail-riscv/pull/379) |

### Debug Mode/Other
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sdext | Developing | [Prashanth Mundkur](https://github.com/pmundkur) |  |


## Other Features (Not Extension Specific)
| Feature | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Big Endian | PR in Review | [Muhammad Hammad Bashir](https://github.com/MuhammadHammad001) | [#751](https://github.com/riscv/sail-riscv/pull/751) |
| Mutable XLEN |  |  |  |
| PMAs |  |  |  |
