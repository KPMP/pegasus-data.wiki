# Endpoints
## genes(symbol: String): [MyGeneInfoHit]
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

**Are we actually using this? When I search in pegasus-web, I am not seeing this used. How is it different than autocomplete?**

## autocomplete(searchTerm: String): [AutoCompleteResult]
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

## cellTypeHierarchy: CellTypeHierarchy
**INPUT**

**OUTPUT**

**DESCRIPTION**

## geneExpressionSummary(dataType: String, geneSymbol: String, cellType: String, tissueType: String) : [GeneExpressionSummary]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getClusterHieararchies(cellType: String!): [ClusterHierarchy]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getUmapPlotData(dataType: String!, geneSymbol: String!, tissueType: String): PlotData
**INPUT**

**OUTPUT**

**DESCRIPTION**

## dataTypesForConcept(geneSymbol: String, clusterName: String): [String]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getGeneDatasetInformation(geneSymbol: String): [GeneDatasetInformation]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getRTGeneExpressionByTissue(comparisonType: String, geneSymbol: String): RTGeneExpressionByTissue
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getRTGeneExpressionByStructure(structure: String): [RTGeneExpression]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getSummaryData: [GeneDatasetInformation]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getDataTypeInformationByParticipant(redcapId: String!): ParticipantDataTypeSummary
**INPUT**

**OUTPUT**

**DESCRIPTION**

## participantSummaryDataset(redcapId: String): ParticipantSummaryDataset 
**INPUT**

**OUTPUT**

**DESCRIPTION**

## participantClinicalDataset(redcapId: String): ParticipantSummaryDataset
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getTissueTypeSummaryData: [ParticipantTissueTypeSummary]
**INPUT**

**OUTPUT**

**DESCRIPTION**

## getAtlasSummaryRows: AtlasRepoSummaryResult
**INPUT**

**OUTPUT**

**DESCRIPTION**
