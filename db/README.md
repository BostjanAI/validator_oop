# db/ — MES/MySQL integracija

Opcijski, izključno bralni dostop do receptur v MES MySQL. Poročila ostanejo lokalno. Excel/CLI/GUI/web upload tok deluje
brez tega sloja nespremenjeno (MySQL driver je lazy import).


## Hitri začetek

```bash
pip install -r requirements-db.txt      # mysql-connector-python
copy .env.example .env                  # vpiši poverilnice (NIKOLI v git)
python -m validator_oop --list-recipes
python -m validator_oop --db-source --recipe-id 123 --format text -o porocilo.json
```

## Struktura

| Datoteka | Vloga |
|---|---|
| `config.py` | `DBConfig` – povezava iz env / `.env` (`MES_DB_*`) |
| `connection.py` | `ConnectionFactory` – lazy import driverja, retry, context managerji |
| `mapping.py` | `ColumnMapping` – MES stolpci → validator glave (JSON override) |
| `sql_loader.py` | `MySQLLoader.load_recipe()` → `LoadedWorkbook` (isti format kot Excel) |
| `errors.py` | `DBConnectionError`, `RecipeNotFoundError`, `MappingError`, … |

## Mapping profil

Privzeti profil pričakuje tabelo `recipe_steps` s stolpci `recipe_id`,
`step_number`, `instruction`, `data_type`, `check_key`, `value`, `label`,
`object_type`, `control1`, `control1_par1`, … `control4_par2` ter meta tabelo
`recipes` (`id`, `name`, `version`, `created_at`).

**TODO(shema):** privzeti profil je vzorčen — realna imena tabel/stolpcev je
treba potrditi z MES adminom (phpMyAdmin / `DESCRIBE tabela;`) in razlike
zapisati v JSON mapping datoteko (env `MES_DB_MAPPING_FILE` ali CLI
`--db-mapping`), primer:

```json
{
    "columns": {
        "št. Koraka": "zap_st",
        "Navodilo": "opis"
    },
    "transforms": {
        "null_default": "",
        "trim": true,
        "casts": {"št. Koraka": "str"}
    },
    "source": {
        "steps_table": "ipo_koraki",
        "recipe_id_column": "receptura_id",
        "order_by_column": "zap_st",
        "sheet_column": null,
        "default_sheet_name": "Receptura",
        "recipes_table": "recepture",
        "recipes_id_column": "id",
        "recipes_name_column": "naziv",
        "recipes_version_column": "verzija",
        "recipes_date_column": "datum"
    }
}
```

Karkoli v JSON-u izpustiš, ostane na privzeti vrednosti. Če za katero od
`REQUIRED_COLUMNS` ni preslikave, dobiš jasno napako `MappingError` s
seznamom manjkajočih.

## Varnost

- Uporabi račun z dovoljenjem SELECT samo na potrebnih tabelah. Vsaka aplikacijska poizvedba teče v bralni transakciji.

- Vse poizvedbe so parametrizirane; `recipe_id` se validira kot integer.
- Imena tabel/stolpcev iz mapping datoteke se preverijo (samo varni identifikatorji).
- Poverilnice samo v env / `.env` (v `.gitignore`); gesla se ne logirajo.
- Opcijski TLS prek `MES_DB_SSL_CA`.

## Testi

```bash
pytest tests/test_db_integration.py tests/test_web_db.py   # brez žive baze (mocki)
```
