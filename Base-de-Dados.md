# Base de grafos:

Será uitlizado new4j para criação da base de grafos, a ideia para a estrutura da base é:

<br>


<div align="center">

![graph_structure](https://github.com/user-attachments/assets/b1d732a3-1bfd-4ec1-891f-075f768ca5d7)

</div>

<br>

# Base vetorial (Weaviate)

Será utilizada para armazenar os dados dos exames, facilitando recuperação dos dados e uso dos mesmo por meio da IA.

<br>


<div align="center">

![weaviate_structure](https://github.com/user-attachments/assets/3dbabe18-db1a-43ea-b1be-9acdba73ec02)

</div>


<br>


# Base de Dados genéticos (p/ treinamento do modelo):

| Coluna    | Origem no VCF            | O que representa                                                                                                                                                                                                                                              | Exemplo interpretado                                              |
|-----------|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **CHROM** | Campo fixo (1ᵃ coluna)   | Cromossomo em que a variante está, na referência **GRCh38** (o VCF da ClinVar publica duas versões, 37 e 38; você baixou a de 38).                                                                                                                           | `13` ⇒ cromossomo 13                                              |
| **POS**   | Campo fixo (2ᵃ coluna)   | Coordenada **1-based**, posição inicial do alelo de referência (REF).                                                                                                                                                                                        | `32 314 943` ⇒ a base “A” no cromossomo 13, posição 32.314.943     |
| **REF**   | Campo fixo (4ᵃ coluna)   | Alelo **de referência** no genoma GRCh38.                                                                                                                                                                                                                    | `A` ⇒ a base naquele local no genoma de referência                |
| **ALT**   | Campo fixo (5ᵃ coluna)   | Alelo(s) **alternativo(s)** observados. Se houver mais de um, ficam separados por vírgulas.                                                                                                                                                                   | `G` ⇒ nucleotídeo trocado de A → G (substituição simples)         |
| **CLNSIG**| Tag `CLNSIG` no bloco INFO| Classificação clínica atribuída pela ClinVar. Valores comuns: `Pathogenic`, `Likely_pathogenic`, `Benign`, `Likely_benign`, `Uncertain_significance`, etc.                                                                                                   | `Benign` ⇒ consenso de que **não** está associado à doença        |
| **GENEINFO** | Tag `GENEINFO` no bloco INFO | Lista de pares `símbolo de gene:GeneID` que se sobrepõem à variante. Quando a posição cai em região compartilhada/sobreposta, aparecem vários genes separados por `\|`.                                                                                     | `BRCA2:675\|ZAR1L:646799\|LOC106721785:106721785`                 |



