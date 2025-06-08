# `im_dep_raw_secondary_dose_curve` Table

| Column Name           | Data Type        | Nullable | Description          |
|-----------------------|------------------|----------|----------------------|
| `broad_id`            | varchar(255)     | YES      | *ID used to identify drug-batch combinations*  |
| `depmap_id`           | varchar(255)     | YES      | *[Add description]*  |
| `ccle_name`           | varchar(1000)    | YES      | *[Add description]*  |
| `screen_id`           | varchar(50)      | YES      | *[Add description]*  |
| `upper_limit`         | integer          | YES      | *[Add description]*  |
| `lower_limit`         | double precision | YES      | *[Add description]*  |
| `slope`               | double precision | YES      | *[Add description]*  |
| `r2`                  | double precision | YES      | *[Add description]*  |
| `auc`                 | double precision | YES      | *[Add description]*  |
| `ec50`                | double precision | YES      | *[Add description]*  |
| `ic50`                | double precision | YES      | *[Add description]*  |
| `name`                | varchar(255)     | YES      | *[Add description]*  |
| `moa`                 | varchar(1000)    | YES      | *[Add description]*  |
| `target`              | varchar(1000)    | YES      | *[Add description]*  |
| `disease_area`        | varchar(1000)    | YES      | *[Add description]*  |
| `indication`          | varchar(1000)    | YES      | *[Add description]*  |
| `smiles`              | varchar(1500)    | YES      | *[Add description]*  |
| `phase`               | varchar(255)     | YES      | *[Add description]*  |
| `passed_str_profiling`| boolean          | YES      | *[Add description]*  |
| `row_name`            | varchar(255)     | YES      | *[Add description]*  |
