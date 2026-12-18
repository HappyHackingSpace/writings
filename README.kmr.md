
# Happy Hacking Space - Navenda Gotaran

[English](README.md) · Kurmancî

## Depoyê amade bike
 - **Pelên Markdownê li gorî kategoriyan birêxistin bike**:
    - Di depoyê de ji bo nîşandana kategoriyan pelrêçan çêke, wekî mînak, 
 - **IoT**
	- Otomasyona mala biaqil
	- IoTya pîşesaziyê
	- ...
 - **Hackkirina etîk**
	- Ewlehiya torê
	 - Ewlehiya sepanên webê
	 - ...
 - **Bernamesazî**
	- Pêşdebirina webê
	- Bernamesaziya sîsteman
	- ...

##  GitHubê bi GitBookê re hevdem bike

- **Hesabekî GitBook.io saz bike**:
    - Heke hesabê te tune be, li [GitBook.io](https://www.gitbook.com/) hesabekî çêke.
- **Cîhekî GitBookê yê nû çêke**:
    - Di GitBookê de ji bo gotarên xwe cîhekî (space) çêke.
- **GitHubê bi GitBookê ve girê bide**:
    - Di cîhê GitBookê de:
        - Here **Settings**.
        - Di bin **Integrations** de, **GitHub Sync** hilbijêre.
        - Depoya xwe hilbijêre û bi cîhê ve girê bide.
    - Niha GitBook dê naverokê bi xweber ji depoya te bikişîne.
- **Naverokê li gorî kategoriyan birêxistin bike**:
    - Divê GitBook li gorî avahiya pelrêçên di depoyê de bi xweber beşan çêke.

### Di dawiyê de girêdana me ya gitbook.io heye: `hhs.gitbook.io`

## Şandina postan bo Daily.devê otomatîk bike
Niha **daily.dev** şandina rasterast a bi APIyê piştgirî nake. Li şûna wê, divê tu:

1. **Ji bo GitHub an GitBookê feedeke RSSê saz bike**:
    - Heke tu GitBookê bi kar tînî, ew bi xweber feedeke RSSê çêdike. Li vir bibîne:
    
```
https://hhs.gitbook.io/rss.xml
```

- Ji bo GitHubê, dibe ku hewce be tu bi amûrên wekî `rss-generator` an skrîpteke taybet bi destan ji depoya xwe feedeke RSSê çêkî.
- **Feeda RSSê bi daily.devê re entegre bike**:
    
    - Here mîhengên hesabê xwe yê **daily.dev**.
    - URLya feeda RSSê di bin beşa **Content Sources** de zêde bike.

## Workflowê bi GitHub Actionsê otomatîk bike

Ji bo otomatîkkirina barkirina gotaran û agahdariyan **GitHub Actions** bi kar bîne.
1. **Workflowekî GitHubê çêke**:

    - Di depoya xwe de pelekî `.github/workflows/publish.yml` çêke:
      
```
name: Publish Articles

on:
  push:
    branches:
      - main

jobs:
  sync_gitbook:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Sync with GitBook
        run: |
          echo "GitBook sync triggered"

```

-  **Not:** Gava ku API an amûrên din peyda bibin, beşên `run` bi mantiqa entegrasyonê ya rast biguherîne.
    
- **Commit û push bike**:
    - Piştî ku workflowê tomar dikî, wê commit bike û bişîne (push) depoya xwe. GitHub Actions dê li ser her pushekê bo branchê `main` bi xweber bixebite.
