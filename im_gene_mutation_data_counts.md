# Table: `im_gene_mutation_data_counts`

This table contains counts of mutation-related data records for each gene across tissue types and mutation data categories.

| Column Name   | Data Type        | Description                                                                 |
|---------------|------------------|-----------------------------------------------------------------------------|
| `data_type`   | varchar(50)      | Type of mutation-related data (e.g. `damaging`, `non_damaging`, `any_mutation`). |
| `gene_id`     | integer          | Identifier for the gene. Usually maps to `im_omics_genes.id`.              |
| `tissue`      | varchar(100)     | Tissue type where the mutation count was observed.                         |
| `data_count`  | integer          | Number of entries or occurrences of the specified data type for this gene-tissue combination. |

---

## Notes

- This table helps summarize mutation frequency statistics for genes across tissues.
- Can be used to filter or prioritize gene-tissue pairs based on mutation burden.
- The combination of `data_type`, `gene_id`, and `tissue` is unique per row.