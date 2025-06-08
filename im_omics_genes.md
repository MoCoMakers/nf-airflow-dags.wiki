# 📊 Table: `im_omics_genes`

This table stores reference gene information used across various omics datasets.

| Column Name | Data Type          | Description                                           |
|-------------|--------------------|-------------------------------------------------------|
| `id`        | `integer`          | **Primary key.** A unique identifier for each gene. Auto-incremented. |
| `name`      | `varchar(100)`     | The official name or symbol of the gene.              |

---

### Notes

- This table serves as a gene reference list that can be joined with other tables that have a gene_id column.
- The `id` column is used as a foreign key in related tables to maintain consistency and integrity across datasets.
