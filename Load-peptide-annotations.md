**Goal**: Get from Panorama *Peptide Annotations* and save to DB<br/><br/>1. Assays are specified in [AssayType.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/datatypes/AssayType.java).<br/><br/>2. To get a JSON we use Panorama's API with following endpoints:

<sub>https://panoramaweb.org/labkey/query/LINCS/P100/selectRows.api?schemaName=targetedms&query.queryName=peptideannotation</sub>

<sub>
https://panoramaweb.org/labkey/query/LINCS/GCP/selectRows.api?schemaName=targetedms&query.queryName=peptideannotation</sub>

The URL template of the endpoint is set in config file as *panorama.peptideAnnotationsUrl*.<br/><br/>3. Parse JSON to get one 3-tuple with (PeptideId, Name, Value) for each PeptideId. For example only one tuple is created from two JavaScript objects below:

<pre>
rows: [
{
PeptideId: 561546,
Value: "BI10003",
Id: 438782,
Name: "pr_id"
},
...
{
PeptideId: 562723,
Value: "BI10003",
Id: 448661,
Name: "pr_id"
},
</pre>
<br/><br/>4. Some annotations are skipped. You can find them in [PeptideService.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/service/PeptideService.java#L82): For example:
<pre>
"EntrezGeneId"
"GeneName"
"P100_BasePeptide"
"P100_Cluster"
"P100_GeneClusterCode"
"P100_ModifiedPeptideCode"
"P100_OriginalGeneSiteCode"
"pr_P100_original_gene_site_code"
"P100_OriginalProbeID"
"PhosphoSite"
"UniprotAC"
"pr_probe_normalization_group"
"pr_probe_suitability_manual"
</pre><br/><br/>5. Some annotations are merged. You find them in: [PeptideService.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/service/PeptideService.java#L110). For example:
<pre>
"pr_p100_modified_peptide_code"
"pr_gcp_modified_peptide_code"
</pre><br/><br/>6. Peptide annotations are grouped by PeptideId and save to a DB table *peptide_annotation*, the fields of the table are defined in [PeptideAnnotation.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/domain/PeptideAnnotation.java). 

A preview of the table:
![](https://github.com/uc-bd2k/Pilincs/blob/master/docs/peptide_annotation.png)