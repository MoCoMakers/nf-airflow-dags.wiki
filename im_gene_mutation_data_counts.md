# Table: `im_gene_mutation_data_counts`

This table contains aggregated mutation-related data counts for each gene across tissue types, categorized by the source of the data.

| Column Name   | Data Type        | Description                                                                 |
|---------------|------------------|-----------------------------------------------------------------------------|
| `data_type`   | varchar(50)      | Source/type of mutation data. Values are determined by source table:       |
|               |                  | • `SPRIME_MUTATION` – Data derived from `im_sprime_s_prime_with_mutations` |
|               |                  | • `SPRIME_POOL` – Data derived from `fnl_sprime_pooled_delta_sprime`       |
| `gene_id`     | integer          | Identifier for the gene. Maps to `im_omics_genes.id`.              |
| `tissue`      | varchar(100)     | Tissue type where the data count was collected.                            |
| `data_count`  | integer          | Number of occurrences for the gene-tissue pair based on the data source.   |

---

## Notes

- The `data_type` field helps distinguish between data sourced from mutation-level analysis (`SPRIME_MUTATION`) and pooled summary statistics (`SPRIME_POOL`).
- This table enables efficient querying of mutation or scoring density across tissues and genes.
- The combination of `data_type`, `gene_id`, and `tissue` is enforced as unique.