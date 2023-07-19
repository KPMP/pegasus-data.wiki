# Endpoints

* [genes](#genes)
* [autocomplete](#autocomplete)
* [cellTypeHierarchy](#celltypehierarchy)
* [geneExpressionSummary](#geneexpressionsummary)
* [getClusterHieararchies](#getclusterhieararchies)
* [getUmapPlotData](#getumapplotdata)
* [dataTypesForConcept](#datatypesforconcept)
* [getGeneDatasetInformation](#getgenedatasetinformation)
* [getRTGeneExpressionByTissue](#getrtgeneexpressionbytissue)
* [getRTGeneExpressionByStructure](#getrtgeneexpressionbystructure)
* [getSummaryData](#getsummarydata)
* [getDataTypeInformationByParticipant](#getdatatypeinformationbyparticipant)
* [participantSummaryDataset](#participantsummarydataset)
* [participantClinicalDataset](#participantclinicaldataset)
* [getTissueTypeSummaryData](#gettissuetypesummarydata)
* [getAtlasSummaryRows](#getatlassummaryrows)

***

## genes
**ENDPOINT DEFINITION:**
genes(symbol: String): [MyGeneInfoHit]

**INPUT:** 
Takes in a string that is a full or partial gene symbol

**OUTPUT:**
`type MyGeneInfoHit {
  id: ID
  symbol: String
  name: String
  entrezgene: String
  alias: [String]
}`

**DESCRIPTION**
Queries MyGene.info for the string provided to look for gene symbols or gene aliases that contain the provided string. Returns 10 results.

**NOTES**

**THIS IS UNUSED...WE HAVE A TICKET TO REMOVE**

## autocomplete
**ENDPOINT DEFINITION:**
autocomplete(searchTerm: String): [AutoCompleteResult]

**INPUT**

Takes in a string that is a full or partial gene symbol

**OUTPUT**

0 or more
`type AutoCompleteResult {
  value: String
  name: String
  type: String
  id: ID
  aliases: [String]
}`

**DESCRIPTION**

Queries the following:
* MyGene.info for the string provided to look for gene symbols or gene aliases that contain the provided string. 
* Cell types in the knowledge environment containing the provided string
* Cell type synonyms containing the provided string
* Cell type structure regions containing the provided string
* Cell type structure subregions containing the provided string

Converts the results into a common class so the front-end can interpret the results from either gene or cell type.

**Method in Query.java**

`public List<AutocompleteResult> autocomplete(String searchTerm) throws IOException, Exception `

## cellTypeHierarchy
**ENDPOINT DEFINITION:**
cellTypeHierarchy: CellTypeHierarchy

**INPUT**

-None-

**OUTPUT**

Returns 1:

> `type CellTypeHierarchy {
>   cellTypeRegions: [CellTypeStructureRegion]
> }

> type CellTypeStructureRegion {
>   cellTypeSubregions: [CellTypeStructureSubregion]
>   regionName: String
> }

> type CellTypeStructureSubregion {
>   cellTypes: [CellType]
>   subregionName: String
> }

> type CellType {
> 	cellType: String
> }`

Example:
> `{
>     cellTypeRegions: [
>       regionName: "Glomerulus / Renal Corpuscle",
>       cellTypeSubregions: [
>         subregionName: "Glomerular Parietal Epithelium",
>         cellTypes: [
>           cellType: "Parietal Epithelial Cell"
>         ], 
>       ],
>     ]
> }`

**DESCRIPTION**

This queries the Knowledge Environment to determine the overall structure of cell types within the Kidney. It is currently used on the Explorer home page on the tissue structure diagram at the bottom of the page.

**Method in Query.java**

`public CellTypeHierarchy getCellTypeHierarchy() throws IOException`

## geneExpressionSummary
**ENDPOINT DEFINITION:**
geneExpressionSummary(dataType: String, geneSymbol: String, cellType: String, tissueType: String) : [GeneExpressionSummary]

**INPUT**

This endpoint is overloaded, and thus all of these values are optional. See description to explain what is returned based on what is provided.

dataType: OPTIONAL (ex: single-cell, single-nuc, etc)
geneSymbol :OPTIONAL
cellType : OPTIONAL
tissueType: OPTIONAL (ex: ckd, aki, etc)

**OUTPUT**

Returns 0 or more:

`type GeneExpressionSummary {
    id: ID
    tissueType: String
    gene: String
    pVal: Float
    pValAdj: Float
    foldChange: Float
    pct1: Float
    pct2: Float
    avgExp: Float
    cluster: String
    clusterName: String
    dataType: String
    cellCount: Int
}`

**DESCRIPTION**

When the user provides a gene symbol, data type and tissue type it returns the gene expression information for that gene, tissue type, data type provided. This is currently used on the Explorer visualization page to populate the table for single-cell and single-nuc data. 

If data type is not provided, we get the results for BOTH single-cell and single-nuc data. **NOTE** I do not know where this call is used.

When the user provides a cell type, data type and tissue type it returns a list of responses for each gene for the given cell type, tissue type and data type. This is currently used on the Explorer differential expression page that you can see when selecting a cell type.

**Method in Query.java**

`public List<? extends GeneExpressionSummary> geneExpressionSummary(String dataType, String geneSymbol,
			String cellType, String tissueType) throws IOException`

## getClusterHieararchies
**ENDPOINT DEFINITION:**
getClusterHieararchies(cellType: String!): [ClusterHierarchy]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getUmapPlotData
**ENDPOINT DEFINITION:**
getUmapPlotData(dataType: String!, geneSymbol: String!, tissueType: String): PlotData

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## dataTypesForConcept
**ENDPOINT DEFINITION:**
dataTypesForConcept(geneSymbol: String, clusterName: String): [String]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getGeneDatasetInformation
**ENDPOINT DEFINITION:**
getGeneDatasetInformation(geneSymbol: String): [GeneDatasetInformation]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getRTGeneExpressionByTissue
**ENDPOINT DEFINITION:**
getRTGeneExpressionByTissue(comparisonType: String, geneSymbol: String): RTGeneExpressionByTissue

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getRTGeneExpressionByStructure
**ENDPOINT DEFINITION:**
getRTGeneExpressionByStructure(structure: String): [RTGeneExpression]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getSummaryData
**ENDPOINT DEFINITION:**
getSummaryData: [GeneDatasetInformation]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getDataTypeInformationByParticipant
**ENDPOINT DEFINITION:**
getDataTypeInformationByParticipant(redcapId: String!): ParticipantDataTypeSummary

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## participantSummaryDataset
**ENDPOINT DEFINITION:**
participantSummaryDataset(redcapId: String): ParticipantSummaryDataset 

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## participantClinicalDataset
**ENDPOINT DEFINITION:**
participantClinicalDataset(redcapId: String): ParticipantSummaryDataset

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getTissueTypeSummaryData
**ENDPOINT DEFINITION:**
getTissueTypeSummaryData: [ParticipantTissueTypeSummary]

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

## getAtlasSummaryRows
**ENDPOINT DEFINITION:**
getAtlasSummaryRows: AtlasRepoSummaryResult

**INPUT**

**OUTPUT**

**DESCRIPTION**

**Method in Query.java**

