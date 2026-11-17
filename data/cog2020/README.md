# COG-2020, the subset this deposit reads

Galperin MY, Wolf YI, Makarova KS, Vera Alvarez R, Landsman D, Koonin EV. 2021. COG database
update: focus on microbial evolution and ageing. *Nucleic Acids Research* 49(D1):D274-D281.
doi:10.1093/nar/gkaa1018

Source directory: `https://ftp.ncbi.nlm.nih.gov/pub/COG/COG2020/data/`

*Vibrio parahaemolyticus* RIMD 2210633, assembly `GCF_000196095.1`, is one of the COG-2020
reference genomes. Its entry in the release's own `cog-20.org.csv` reads
`GCF_000196095.1,Vibrio_parahaemolyticus_RIMD_2210633,223926,GAMMAPROTEOBACTERIA`, so the
assignments below are per-protein calls on this strain's own proteome and were not transferred
from a relative.

| file | what it holds |
|---|---|
| `cog-20.cog.GCF_000196095.1.csv` | 3,843 COG assignments for this assembly, in the release's own column order and with no header row. The notebook uses field 1, the old locus tag, field 3, the RefSeq protein accession, and field 7, the COG identifier. |
| `cog-20.def.GCF_000196095.1.tab` | one row for each of the 2,095 COGs this assembly carries: identifier, functional-category letters, COG name, gene symbol, pathway, PubMed identifiers, PDB entry. |
| `fun-20.tab` | the 26 functional-category letters, a display colour and the category name. |

The three files were cut from the release with

    curl -s https://ftp.ncbi.nlm.nih.gov/pub/COG/COG2020/data/cog-20.cog.csv \
      | grep GCF_000196095 > cog-20.cog.GCF_000196095.1.csv
    curl -sO https://ftp.ncbi.nlm.nih.gov/pub/COG/COG2020/data/cog-20.def.tab
    curl -sO https://ftp.ncbi.nlm.nih.gov/pub/COG/COG2020/data/fun-20.tab

and `cog-20.def.tab` was then restricted to the COG identifiers that appear in the membership
file above. The membership file and `fun-20.tab` are byte-for-byte copies of the release files.
The definition rows were re-encoded from the release's Windows-1252 to UTF-8, which changes three
of the 2,095 rows, all of them typographic quotation marks inside a COG name.

Field 1 of the membership file is the locus tag the deposited `gene_info.csv` is indexed on, so
nothing here is joined through an accession.
