# Krydsordbogen – kilder, licens og bearbejdning

## Datasættet

Teknisk kandidatdatabase med 133.833 unikke ledetråd/løsningsord-par (version 11, 1. december 2026). Den består af 130.070 oprindelige ordpar og 3.763 tilføjede ordpar. Ingen data fra krydsord.net. Ordparrene er ikke samlet redaktionelt godkendt.

## DanNet

DanNet 2026-10-02 (CSV), The Danish WordNet – <https://wordnet.dk/dannet>.

Copyright © Det Danske Sprog- og Litteraturselskab (DSL) and Center for Sprogteknologi (CST), University of Copenhagen.

DanNet og den afledte DanNet-bearbejdning distribueres under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). Den fulde licenstekst findes i `LICENSE_DanNet.txt`. Ved videreformidling af bearbejdningen skal kreditering og licens bevares, og ændringer angives. Licensen indebærer ikke, at DanNet eller dets udgivere har godkendt krydsordbogen.

DanNets ønskede reference:

Pedersen, Bolette S., Sanni Nimb, Jørg Asmussen, Nicolai H. Sørensen, Lars Trap-Jensen & Henrik Lorentzen (2009). DanNet – the challenge of compiling a WordNet for Danish by reusing a monolingual dictionary. Language Resources & Evaluation 43:269–299.

Denne udgave af DanNet er finansieret af Carlsbergfondet (jf. DanNets originale README).

## Det Centrale Ordregister (COR)

COR 1.5.1.0, Dansk Sprognævn – <https://ordregister.dk/>. [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Anvendt til normerede ordformer, ordklasser, bøjninger og forkortelser.

## Øvrige kilder til udvidelsen

- Danmarks Statistik, lande (ISO 3166): <https://www.dst.dk/da/Statistik/dokumentation/nomenklaturer/lande-iso>.
- Danmarks Statistiks offentliggjorte navnetoplister, gengivet af Åbne oplysninger: <https://offentligeoplysninger.com/navne>.
- Børne- og Undervisningsministeriet, litteraturkanon (8. oktober 2025): <https://uvm.dk/aktuelt/nyheder/2025/oktober/251008-minister-vil-have-nexoe-med-i-gymnasiets-danskkanon/>.
- Kongehuset, Kongerækken: <https://www.kongehuset.dk/monarkiet-i-danmark/kongerakken>.
- NobelPrize.org: <https://www.nobelprize.org/>.
- Dansk Kemisk Nomenklatur, periodesystem: <https://kemisknomenklatur.dk/PS_IUPAC_DK.pdf>.
- Lex: <https://lex.dk/>.
- Dansk Sprognævn, Retskrivningsordbogen: <https://dsn.dk/>.

De konkrete kildehenvisninger fremgår af kildedokumentationen. De øvrige tilføjelser består ifølge projektets dokumentation af faktuelle navne, symboler og relationer; DanNets licens er ikke en generel licens til tredjeparts kildemateriale. Eventuelle selvstændige tredjepartsrettigheder og vilkår skal respekteres. Disse er ikke alle særskilt verificeret i denne dokumentation.

## Bearbejdning og begrænsninger

DanNet-relationer og definitioner er udtrukket og kombineret med opslag i COR. Der er tilføjet ordlængder og søgekoder, fjernet dubletter og udvidet med særskilt kildebelagte ordpar. Flerordsnavne og forkortelser er i udvidelsen normaliseret til krydsordsfelter uden mellemrum, bindestreger, apostroffer og punktummer; originalformer fremgår af kildedokumentationen. Accenter og danske bogstaver bevares. Se den oprindelige metodebeskrivelse i dokumentationsarkivet. Maskinel kontrol og kildeangivelse er ikke det samme som individuel redaktionel godkendelse af betydningsrelationer eller stavemåder i deres krydsordskontekst.

## Kildedokumentation

`krydsordbog_kildedokumentation_133833.zip` indeholder:

- `kandidatbank.csv`: 130.070 oprindelige ordpar med kildetyper og DanNet-/COR-identifikatorer.
- `nye_ordpar_kilder.csv`: 3.763 tilføjede ordpar med kildehenvisninger, originalformer og metode.
- `README_kandidatbank.txt`: oprindelig metodebeskrivelse og begrænsninger.
- `README_DanNet.txt`: DanNets originale kreditering.
- `LICENSE_DanNet.txt`: original, fuld licenstekst.
- `KILDER_OG_LICENS.md`: denne oversigt.

Kontrol af dækning: Ledetråd/løsningsord-parrene i de to kildetabeller er sammenholdt med den samlede CSV `krydsordbog_133833_Google_Sheets.csv` (beregnet til omdøbning til `krydsordbog.csv`). Alle 133.833 forskellige par er dækket; der er ingen overlappende par mellem de to kildetabeller. Kontrollen er en afstemning af ordpar, ikke en ny kontrol af alle eksterne kilders rigtighed eller licensvilkår.
