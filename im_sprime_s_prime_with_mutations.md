# Table: `im_sprime_s_prime_with_mutations`

This table links S-prime scoring results to damaging mutation data for each cell line, supporting analyses of how genetic mutations may influence drug response or sensitivity.

| Column Name      | Data Type         | Description                                                                 |
|------------------|------------------|-----------------------------------------------------------------------------|
| `s_prime_id`     | integer          | Identifier linking to an S-prime result. References to the id column im_sprime_solved_s_prime table. |
| `cell_line`      | varchar(255)     | ID to identify a cell line composed of the cell line name and the tissue of origin.                            |
| `tissue`         | varchar(255)     | Cancer cell line tissue or origin (disarticulated from secondary_dose_response_curve_parameters)                                  |
| `gene_id`        | integer          | Identifier for the gene. Maps to `im_omics_genes.id`.            |
| `mutation_value` | integer          | Value indicating whether the gene in the cell line contains a damaging mutation. Likely binary (0 = no mutation, 1 = mutation). |

---

## Notes

- Mutation data have been sourced from `OmicsSomaticMutationsMatrixDamaging.csv`.
- Often joined with gene metadata (`im_omics_genes`) and S-prime scoring tables (`im_sprime_solved_s_prime`) for analysis.
