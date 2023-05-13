## Base Packages

### `PEcAn.remote`

| Function Name | Status of Unit Testing |
|---|---|
| `check_model_run()` | |
| `qsub_run_finished()` | |
| `fqdn()` | |
| `is.localhost()` | |
| `kill.tunnel()` | |
| `open_tunnel()` | |
| `qsub_get_jobid()` | |
| `rabbitmq_parse_uri()` | |
| `rabbitmq_send_message()` | |
| `rabbitmq_create_queue()` | |
| `rabbitmq_post_message()` | |
| `rabbitmq_get_message()` | |
| `remote.copy.from()` | |
| `remote.copy.to()` | |
| `remote.execute.cmd()` | |
| `remote.execute.R()` | |
| `setup_modellauncher()` | |
| `start_qsub()` | |
| `start_rabbitmq()` | |
| `start_serial()` | |
| `start.model.runs()` | |
| `runModule.start.model.runs()` | |

### `PEcAn.settings`

| Function Name | Status of Unit Testing |
|---|---|
| `addSecrets()` | |
| `check.inputs()` | |
| `check.database()` | |
| `check.bety.version()` | |
| `check.settings()` | |
| `check.run.settings()` | |
| `check.model.settings()` | |
| `check.workflow.settings()` | |
| `check.database.settings()` | |
| `check.ensemble.settings()` | |
| `clean.settings()` | |
| `createSitegroupMultiSettings()` | |
| `createMultiSiteSettings()` | |
| `getRunSettings()` | |
| `setOutDir()` | |
| `setDates()` | |
| `fix.deprecated.settings()` | |
| `get_args()` | |
| `listToXml.default()` | |
| `loadPath.sitePFT()` | |
| `MultiSettings()` | |
| `papply()` | |
| `site.pft.linkage()` | |
| `prepare.settings()` | |
| `read.settings()` | |
| `strip_comments()` | |
| `SafeList()` | |
| `Settings()` | |
| `site.pft.link.settings()` | |
| `update.settings()` | |
| `write.settings()` | |

### `PEcAn.utils`

| Function Name | Status of Unit Testing |
|---|---|
| `()` | |

### `PEcAn.DB`

| Function Name | Status of Unit Testing |
|---|---|
| `assign.treatments()` | |
| `check.lists()` | |
| `clone_pft()` | |
| `convert_input()` | |
| `.get.file.deletion.commands()` | |
| `append.covariate()` | |
| `query.covariates()` | |
| `arrhenius.scaling.traits()` | |
| `filter_sunleaf_traits()` | |
| `db_merge_into()` | |
| `dbfile.input.insert()` | |
| `dbfile.input.check()` | |
| `dbfile.posterior.insert()` | |
| `dbfile.posterior.check()` | |
| `dbfile.insert()` | |
| `dbfile.check()` | |
| `dbfile.file()` | |
| `dbfile.id()` | |
| `dbfile.move()` | |
| `derive.trait()` | |
| `derive.traits()` | |
| `fetch.stats2se()` | |
| `get_postgres_envvars()` | |
| `get.trait.data.pft()` | |
| `get.trait.data()` | |
| `input.name.check()` | |
| `insert_table()` | |
| `match_dbcols()` | |
| `match_colnames()` | |
| `insert.format.vars()` | |
| `met_inputs()` | |
| `pft.add.spp()` | |
| `query_pfts()` | |
| `query.data()` | |
| `betyConnect()` | |
| `fancy_scientific()` | |
| `dplyr.count()` | |
| `ncdays2date()` | |
| `dbHostInfo()` | |
| `workflows()` | |
| `workflow()` | |
| `runs()` | |
| `get_workflow_ids()` | |
| `get_users()` | |
| `get_run_ids()` | |
| `get_var_names()` | |
| `var_names_all()` | |
| `load_data_single_run()` | |
| `query.file.path()` | |
| `query.format.vars()` | |
| `bety2pecan()` | |
| `query.pft_species()` | |
| `query.pft_cultivars()` | |
| `query.priors()` | |
| `query_priors()` | |
| `query.site()` | |
| `query.trait.data()` | |
| `query.traits()` | |
| `query.yields()` | |
| `search_references()` | |
| `search_reference_single()` | |
| `stamp_started()` | |
| `stamp_finished()` | |
| `symmetric_setdiff()` | |
| `take.samples()` | |
| `try2sqlite()` | |
| `db.query()` | |
| `db.open()` | |
| `db.close()` | |
| `db.print.connections()` | |
| `db.exists()` | |
| `db.showQueries()` | |
| `db.getShowQueries()` | |
| `get.id()` | | 
| `default_hostname()` | |

### `PEcAn.logger`

| Function Name | Status of Unit Testing |
|---|---|
| `logger.debug()` | |
| `logger.info()` | |
| `logger.warn()` | |
| `logger.error()` | |
| `logger.severe()` | |
| `logger.message()` | |
| `logger.setLevel()` | |
| `logger.getLevelNumber()` | |
| `logger.getLevel()` | |
| `logger.setUseConsole()` | |
| `logger.setOutputFile()` | |
|`logger.setQuitOnSevere()`| |
|`logger.setWidth()`| |
|`print2string()`| |
|`severeifnot()`| |
|`errorifnot()`| |
|`warnifnot()`| |
|`infoifnot()`| |
|`debugifnot()`| |
|`check_conditions()`| |
|`is_definitely_true()`| |

### `PEcAn.visualization`

| Function Name | Status of Unit Testing |
|---|---|
| `add_icon()` | |
| `ciEnvelope()` | |
| `map.output()` | |
| `data.fetch()` | |
| `plot_netcdf()` | |
| `dhist()` | |
| `iqr()` | |
| `plot_data()` | |
| `theme_border()` | |
| `vwReg()` | |

### `PEcAn.qaqc`

| Function Name | Status of Unit Testing |
|---|---|
| `cull_database_entries()` | |
| `find_formats_without_inputs()` | |
| `find_inputs_without_formats()` | |
| `get_table_column_names()` | |
| `new.taylor()` | |
| `write_out_table()` | |


