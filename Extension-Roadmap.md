This page lists extensions and other features that are not yet supported. See [the README](https://github.com/riscv/sail-riscv?tab=readme-ov-file#the-sail-specification-currently-captures-the-following-isa-extensions-and-features) for supported extensions.

## RVA23 Profile Extensions

The following extensions are included in the [RVA23 Profile](https://github.com/riscv/riscv-profiles/blob/main/src/rva23-profile.adoc) but have not yet been merged into the RISC-V Sail Model.

The table shows the PRs for each extension where available.  If a developer has been assigned an extension, but no PR is noted, it is likely that work hasn't yet started on that extension.

### Mandatory Extensions
##### Unprivileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Ziccif  | PR in review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#1245](https://github.com/riscv/sail-riscv/pull/1245) |
| Ziccrse |  | [Prashanth Mundkur](https://github.com/pmundkur) |  | 
| Ziccamoa |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Zicclsm | PR in review | [tongjiacheng](https://github.com/challenger1024) | [#1468](https://github.com/riscv/sail-riscv/pull/1468) | 

##### Privileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| H/Sha | [More detailed status](https://github.com/riscv/sail-riscv/wiki/Hypervisor-Implementation-Status) | [Mingzhu Yan](https://github.com/trdthg), [Prashanth Mundkur](https://github.com/pmundkur), [Lowie Deferme](https://github.com/defermelowie) | [#612](https://github.com/riscv/sail-riscv/pull/612) |
| Sm1p13 |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Ss1p13 |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Ssnpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404), [Nadime Barhoumi](https://github.com/nadime15) | [#969](https://github.com/riscv/sail-riscv/pull/969) |
| Supm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404), [Nadime Barhoumi](https://github.com/nadime15) | [#969](https://github.com/riscv/sail-riscv/pull/969) |
| Ssstateen | PR in Review | [Nadime Barhoumi](https://github.com/nadime15), [MingZhu Yan](https://github.com/trdthg) | [#910](https://github.com/riscv/sail-riscv/pull/910) |
| Svade | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#725](https://github.com/riscv/sail-riscv/pull/725) |
| Svnapot | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#393](https://github.com/riscv/sail-riscv/pull/393) |
| Svpbmt | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#393](https://github.com/riscv/sail-riscv/pull/393) |
| Ssccptr | | [Prashanth Mundkur](https://github.com/pmundkur) | |
| Sscounterenw | |[Prashanth Mundkur](https://github.com/pmundkur) | |


### Optional Extensions
##### Unprivileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Zicfiss | PR in Review | [Prashanth Mundkur](https://github.com/pmundkur) | [#1408](https://github.com/riscv/sail-riscv/pull/1408) |
| Zama16b | Just an architectural option, not really an extension. <br>Support will be added with config system. | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Ziccamoc | | [Prashanth Mundkur](https://github.com/pmundkur) | |


##### Privileged Extensions
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sdtrig | PR in Review | [Yazan Hussnain](https://github.com/YazanHussnain-10x) | [#573](https://github.com/riscv/sail-riscv/pull/573) |
| Sspm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404), [Nadime Barhoumi](https://github.com/nadime15) | [#969](https://github.com/riscv/sail-riscv/pull/969) |
| Ssstrict | PR in Review | [Prashanth Mundkur](https://github.com/pmundkur) | [#1383](https://github.com/riscv/sail-riscv/pull/1383) |
| Svadu | PR in Review | [MingZhu Yan](https://github.com/trdthg) | [#725](https://github.com/riscv/sail-riscv/pull/725) |
| Svvptc | | [Prashanth Mundkur](https://github.com/pmundkur) | |


## Other Unprivileged Extensions

### Miscellaneous
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Q | PR in Review | [Jordan Carlin](https://github.com/jordancarlin) | [#445](https://github.com/riscv/sail-riscv/pull/445) |
| Zilsd | PR in Review | [Mingzhu Yan](https://github.com/trdthg) | [#765](https://github.com/riscv/sail-riscv/pull/765) |
| Zclsd | PR in Review | [Mingzhu Yan](https://github.com/trdthg) | [#765](https://github.com/riscv/sail-riscv/pull/765) |
| Zcmp | PR in Review | [Nadime Barhoumi](https://github.com/nadime15) | [#730](https://github.com/riscv/sail-riscv/pull/730) |
| Zcmt | PR in Review | [Nadime Barhoumi](https://github.com/nadime15) | [#757](https://github.com/riscv/sail-riscv/pull/757) |
| Zalasr | PR in Review | [Brendan Sweeney](https://github.com/mehnadnerd) | [#328](https://github.com/riscv/sail-riscv/pull/328) |


## Other Privileged Extensions
### Machine Mode
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sm1p12 |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Smaia |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Smcdeleg | PR in Review | [Andrew de los Reyes](https://github.com/adlr) | [#396](https://github.com/riscv/sail-riscv/pull/369) |
| Smcsrind | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos), [@KotorinMinami](https://github.com/KotorinMinami) | [#956](https://github.com/riscv/sail-riscv/pull/956) |
| Smctr | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#491](https://github.com/riscv/sail-riscv/pull/491) |
| Smdbltrp | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#416](https://github.com/riscv/sail-riscv/pull/416) |
| Smepmp | PR in Review | [@KotorinMinami](https://github.com/KotorinMinami) | [#601](https://github.com/riscv/sail-riscv/pull/601) |
| Smmpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#969](https://github.com/riscv/sail-riscv/pull/969) |
| Smnpm | PR in Review | [HAMZA-AFZAL404](https://github.com/HAMZA-AFZAL404) | [#969](https://github.com/riscv/sail-riscv/pull/969) |
| Smrnmi | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#396](https://github.com/riscv/sail-riscv/pull/396) |
| Smstateen | PR in Review | [Nadime Barhoumi](https://github.com/nadime15), [MingZhu Yan](https://github.com/trdthg) | [#910](https://github.com/riscv/sail-riscv/pull/910) |

### Supervisor Mode
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Ss1p12 |  | [Prashanth Mundkur](https://github.com/pmundkur)  |  |
| Ssaia |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |
| Ssccfg | PR in Review | [Andrew de los Reyes](https://github.com/adlr) | [#396](https://github.com/riscv/sail-riscv/pull/369) |
| Sscsrind | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos), [@KotorinMinami](https://github.com/KotorinMinami) | [#956](https://github.com/riscv/sail-riscv/pull/956) |
| Ssdbltrp | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#416](https://github.com/riscv/sail-riscv/pull/416) |
| Ssqosid | PR in Review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#379](https://github.com/riscv/sail-riscv/pull/379) |

### Debug Mode/Other
| Extension | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Sdext | PR in Review | [Prashanth Mundkur](https://github.com/pmundkur) |  [#954](https://github.com/riscv/sail-riscv/pull/954)|


## Other Features (Not Extension Specific)
| Feature | Status | Developer | PR/Issue |
| :--------- | :--------: | :---------------------- | :------: |
| Big Endian | PR in Review | [Muhammad Hammad Bashir](https://github.com/MuhammadHammad001) | [#751](https://github.com/riscv/sail-riscv/pull/751) |
| Mutable XLEN |  | [Prashanth Mundkur](https://github.com/pmundkur) |  |

## Unratified Extensions
| Feature| Extension Development Stage | Status | Developer | PR/Issue |
| :--------- | :--------- | :--------: | :---------------------- | :------: |
| Sspmp & related extensions | Under ARC Review | PR in Review | [@Fly0307](https://github.com/Fly0307) | [#1457](https://github.com/riscv/sail-riscv/pull/1457) |
| Zvzip  | Under Development | PR in review | [Ved Shanbhogue](https://github.com/ved-rivos) | [#1449](https://github.com/riscv/sail-riscv/pull/1449) |
| Zvabd  | Under Development | PR in review | [TinyuengKwan](https://github.com/TinyuengKwan) | [#1478](https://github.com/riscv/sail-riscv/pull/1478) |
