**Goal**: Connect to Panorama to get all *Replicate Annotations*<br/><br/>1. To get a JSON we use Panorama's API with following endpoints:

<sub>
https://panoramaweb.org/labkey/query/LINCS/P100/selectRows.api?schemaName=targetedms&query.queryName=replicateannotation
</sub>

<sub>
https://panoramaweb.org/labkey/query/LINCS/GCP/selectRows.api?schemaName=targetedms&query.queryName=replicateannotation
</sub>

The URL template of the endpoint is set in config file as *panorama.replicateAnnotationsUrl* <br/><br/>2. Parse JSON to get one 3-tuple with (ReplicateId, Name, Value) for each ReplicateId. For example only one tuple is created from two JavaScript objects below:

<pre>
rows: [
{
ReplicateId: 52512,
Value: "PM7-46D43-001A01",
Id: 108091,
Name: "id"
},
...
{
ReplicateId: 147575,
Value: "PM7-46D43-001A01",
Id: 252235,
Name: "id"
},
</pre><br/><br/>3. Some annotations are skipped. You can find them in [ReplicateService.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/service/ReplicateService.java#L164): For example:
<pre>
"canonical_smiles"
"cell_reprogrammed"
"det_normalization_group_vector"
"det_filename"
"pert_batch_internal_compound_enumerator"
"pert_batch_internal_replicate"
"provenance_code"
"pert_desc"
</pre><br/><br/>4. Unexpected situations are written to logs. For example:<br/><br/>5. Replicates/Samples are grouped by ReplicateId and save to a DB table *replicate_annotation*. The fields of the table are defined in [ReplicateAnnotation.java](https://github.com/uc-bd2k/Pilincs/blob/master/src/main/java/edu/uc/eh/domain/ReplicateAnnotation.java).

A preview of the table:
![](https://github.com/uc-bd2k/Pilincs/blob/master/docs/replicate_annotation.png)
