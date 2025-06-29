# Table: `im_sprime_s_prime_with_mutations`

This table links S-prime scoring results to damaging mutation data for each cell line, supporting analyses of how genetic mutations may influence drug response or sensitivity.

| Column Name      | Data Type         | Description                                                                 |
|------------------|------------------|-----------------------------------------------------------------------------|
| `s_prime_id`     | integer          | Identifier linking to an S-prime result. May reference a record in an S-prime scoring table. |
| `cell_line`      | varchar(255)     | The name or identifier of the cancer cell line.                            |
| `tissue`         | varchar(255)     | Tissue of origin for the given cell line.                                  |
| `gene_id`        | integer          | Identifier for the gene. Typically maps to `im_omics_genes.id`.            |
| `mutation_value` | integer          | Value indicating whether the gene in the cell line contains a damaging mutation. Likely binary (0 = no mutation, 1 = mutation). |

---

## Notes

- This table enables the integration of S-prime scores with somatic mutation profiles.
- Useful for downstream analyses in precision oncology and computational biology pipelines.
- Mutation data may have been sourced from `OmicsSomaticMutationsMatrixDamaging.csv`.
- Often joined with gene metadata (`im_omics_genes`) and S-prime scoring tables (`im_sprime_solved_s_prime`) for analysis.
