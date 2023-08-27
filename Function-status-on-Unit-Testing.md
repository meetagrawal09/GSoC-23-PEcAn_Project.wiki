## Base Packages
   
  **Pull Requests**

  | Title | Link | Status |
  |---|---|---|
  | Improving test coverage for `PEcAn.logger` package | [#3171](https://github.com/PecanProject/pecan/pull/3171) | Merged |
  | Improving test coverage for `PEcAn.settings` package | [#3175](https://github.com/PecanProject/pecan/pull/3175) | Merged |
  | Improving test coverage for `PEcAn.DB` package | [#3180](https://github.com/PecanProject/pecan/pull/3180) | Merged |
  | Improving test coverage for `PEcAn.utils` package | [#3188](https://github.com/PecanProject/pecan/pull/3188) | Merged |
  | Improving test coverage for `PEcAn.remote` package | [#3190](https://github.com/PecanProject/pecan/pull/3190) | Merged |
  | Improving test coverage for `PEcAn.qaqc` package | [#3191](https://github.com/PecanProject/pecan/pull/3191) | Merged |
  | Improving test coverage for `PEcAn.visualization` package | [#3192](https://github.com/PecanProject/pecan/pull/3192) | Merged |
  
  **Legend** 

  | Emoji/Icon | Definition |
  |---|---|
  | ☑️ | Test Existed before GSoC |
  | ✅ | Test added during GSoC |
  | ⛔ | Test not required |
  | ⭕ | Skipped since no call instance of the function |
  | 💻 | Function to be tested using Integration Test |

  **Test Coverage**

  | Package Name | Total Functions | Test Coverage before GSoC | Test Coverage after GSoC |
  |---|---|---|---|
  | `PEcAn.remote` | 23 | 35% | 91% |
  | `PEcAn.settings` | 31 | 26% | 100% |
  | `PEcAn.utils` | 72 | 24% | 85% |
  | `PEcAn.DB` | 76 | 18% | 75% |
  | `PEcAn.logger` | 21 | 33% | 100% |
  | `PEcAn.visualization` | 10 | 0% | 100% |
  | `PEcAn.qaqc` | 6 | 17% | 100% |
 
  * Formula Used 
  
      ```
      Test Coverage = total functions having unit tests associated with them / total number of functions in the package 
      ```


### `PEcAn.remote`

| Function Name | Status of Unit Testing |
|---|---|
| `check_model_run()` | ✅ |
| `qsub_run_finished()` | ☑️ |
| `fqdn()` | ☑️ |
| `is.localhost()` | ☑️ |
| `kill.tunnel()` | ✅ |
| `open_tunnel()` | |
| `qsub_get_jobid()` | ☑️ |
| `rabbitmq_parse_uri()` | ✅ |
| `rabbitmq_send_message()` | ✅ |
| `rabbitmq_create_queue()` | ✅ |
| `rabbitmq_post_message()` | ✅ |
| `rabbitmq_get_message()` | ✅ |
| `remote.copy.from()` | ✅ |
| `remote.copy.to()` | ☑️ |
| `remote.execute.cmd()` | ☑️ |
| `remote.execute.R()` | ☑️ |
| `setup_modellauncher()` | |
| `start_qsub()` | ✅ |
| `start_rabbitmq()` | ✅ |
| `start_serial()` | ✅ |
| `start.model.runs()` | ⛔ |
| `runModule.start.model.runs()` | ⛔ |
| `test_remote()` | ☑️ |

### `PEcAn.settings`

| Function Name | Status of Unit Testing |
|---|---|
| `addSecrets()` | ✅ |
| `check.inputs()` | ✅ |
| `check.database()` | ✅ |
| `check.bety.version()` | ✅ |
| `check.settings()` | ☑️ |
| `check.run.settings()` | ✅ |
| `check.model.settings()` | ✅ |
| `check.workflow.settings()` | ✅ |
| `check.database.settings()` | ✅ |
| `check.ensemble.settings()` | ✅ |
| `clean.settings()` | ✅ |
| `createSitegroupMultiSettings()` | ✅ |
| `createMultiSiteSettings()` | ✅ |
| `getRunSettings()` | ✅ |
| `setOutDir()` | ✅ |
| `setDates()` | ✅ |
| `fix.deprecated.settings()` | ☑️ |
| `get_args()` | ✅ |
| `listToXml.default()` | ✅ |
| `loadPath.sitePFT()` | ✅ |
| `MultiSettings()` | ☑️ |
| `papply()` | ☑️ |
| `site.pft.linkage()` | ✅ |
| `prepare.settings()` | ⛔ |
| `read.settings()` | ☑️ |
| `strip_comments()` | ✅ |
| `SafeList()` | ☑️ |
| `Settings()` | ☑️ |
| `site.pft.link.settings()` | ✅ |
| `update.settings()` | ☑️ |
| `write.settings()` | ✅ |

### `PEcAn.utils`

| Function Name | Status of Unit Testing |
|---|---|
| `cf2datetime()` | ✅ |
| `datetime2cf()` | ✅ |
| `datetime2doy()` | ✅ |
| `cf2doy()` | ✅ |
| `clear.scratch()` | ✅ |
| `days_in_year()` | ✅ |
| `distn.stats()` | ☑️ |
| `distn.table.stats()` | ☑️ |
| `download.url()` | ✅ |
| `url_found()` | ⛔ |
| `full.path()` | ⛔ |
| `get.ensemble.inputs()` | ✅ |
| `listToArgString()` | ✅ |
| `.parseArg()` | ✅ |
| `load_local()` | ✅ |
| `sendmail()` | ✅ |
| `match_file()` | |
| `mcmc.list2init()` | |
| `n_leap_day()` | ✅ |
| `need_packages()` | ✅ |
| `r2bugs.distributions()` | ✅ |
| `bugs2r.distributions()` | ✅ |
| `bugs.rdist()` | |
| `read_web_config()` | ☑️ |
| `read.output()` | ☑️ |
| `remove.config()` | |
| `seconds_in_year()` | ✅ |
| `status.start()` | ☑️ |
| `status.end()` | ☑️ |
| `status.skip()` | ☑️ |
| `status.check()` | ☑️ |
| `get_status_path()` | ✅ |
| `timezone_hour()` | ✅ |
| `to_ncdim()` | |
| `to_ncvar()` | |
| `transformstats()` | ☑️ |
| `ud_convert()` | ☑️ |
| `unit_is_parseable()` | ☑️ |
| `units_are_equivalent()` | ✅ |
| `mstmipvar()` | ☑️ |
| `left.pad.zeros()` | ✅ |
| `zero.truncate()` | ✅ |
| `rsync()` | ✅ |
| `ssh()` | ✅ |
| `vecpaste()` | ☑️ |
| `get.run.id()` | ☑️ |
| `zero.bounded.density()` | ✅ |
| `summarize.result()` | ☑️ |
| `get.stats.mcmc()` | |
| `paste.stats()` | ✅ |
| `get.parameter.stat()` | |
| `pdf.stats()` | ✅ |
| `trait.lookup()` | ⛔ |
| `tabnum()` | ✅ |
| `arrhenius.scaling()` | ☑️ |
| `capitalize()` | ✅ |
| `newxtable()` | ✅ |
| `bibtexify()` | ✅ |
| `as.sequence()` | ☑️ |
| `temp.settings()` | ✅ |
| `tryl()` | ✅ |
| `load.modelpkg()` | |
| `misc.convert()` | ✅ |
| `misc.are.convertible()` | ✅ |
| `convert.expr()` | ✅ |
| `download_file()` | ✅ |
| `retry.func()` | ✅ |
| `robustly()` | ⛔ |
| `get.quantiles()` | |
| `get.sa.sample.list()` | |
| `get.sa.samples()` | ✅ |
| `met2model.exists()` | ✅ |

### `PEcAn.DB`

| Function Name | Status of Unit Testing |
|---|---|
| `assign.treatments()` | ✅ |
| `drop.columns()` | ✅ |
| `check.lists()` | ✅ |
| `clone_pft()` | |
| `convert_input()` | ✅ |
| `.get.file.deletion.commands()` | ✅ |
| `append.covariate()` | ✅ |
| `query.covariates()` | ☑️ |
| `arrhenius.scaling.traits()` | ☑️ |
| `filter_sunleaf_traits()` | ✅ |
| `db_merge_into()` | ☑️ |
| `dbfile.input.insert()` | ✅ |
| `dbfile.input.check()` | ✅ |
| `dbfile.posterior.insert()` | ✅ |
| `dbfile.posterior.check()` | ✅ |
| `dbfile.insert()` | ✅ |
| `dbfile.check()` | ✅ |
| `dbfile.file()` | ✅ |
| `dbfile.id()` | ✅ |
| `dbfile.move()` | |
| `derive.trait()` | ☑️ |
| `derive.traits()` | |
| `fetch.stats2se()` | ⛔ |
| `get_postgres_envvars()` | |
| `get.trait.data.pft()` | ☑️ |
| `get.trait.data()` | |
| `input.name.check()` | 💻 |
| `insert_table()` | ☑️ |
| `match_dbcols()` | |
| `match_colnames()` | ✅ |
| `insert.format.vars()` | |
| `met_inputs()` | ✅ |
| `pft.add.spp()` | |
| `query_pfts()` | ☑️ |
| `query.data()` | ✅ |
| `betyConnect()` | |
| `fancy_scientific()` | ✅ |
| `dplyr.count()` | ✅ |
| `ncdays2date()` | |
| `dbHostInfo()` | ✅ |
| `workflows()` | ✅ |
| `workflow()` | ✅ |
| `runs()` | ✅ |
| `get_workflow_ids()` | ✅ |
| `get_users()` | ✅ |
| `get_run_ids()` | ✅ |
| `get_var_names()` | |
| `var_names_all()` | ✅ |
| `load_data_single_run()` | |
| `query.file.path()` | ✅ |
| `query.format.vars()` | |
| `bety2pecan()` | |
| `query.pft_species()` | ☑️ |
| `query.pft_cultivars()` | ☑️ |
| `query.priors()` | ✅ |
| `query_priors()` | |
| `query.site()` | ✅ |
| `query.trait.data()` | |
| `query.traits()` | ☑️ |
| `query.yields()` | ✅ |
| `search_references()` | |
| `search_reference_single()` | |
| `stamp_started()` | ✅ |
| `stamp_finished()` | ✅ |
| `symmetric_setdiff()` | ☑️ |
| `take.samples()` | ✅ |
| `try2sqlite()` | |
| `db.query()` | ☑️ |
| `db.open()` | 💻 |
| `db.close()` | ☑️ |
| `db.print.connections()` | ✅ |
| `db.exists()` | 💻 |
| `db.showQueries()` | ✅ |
| `db.getShowQueries()` | ✅ |
| `get.id()` | ☑️ |
| `default_hostname()` | ✅ |

### `PEcAn.logger`

| Function Name | Status of Unit Testing |
|---|---|
| `logger.debug()` | ☑️ |
| `logger.info()` | ☑️ |
| `logger.warn()` | ☑️ |
| `logger.error()` | ☑️ |
| `logger.severe()` | ✅ |
| `logger.message()` | ✅ |
| `logger.setLevel()` | ☑️ |
| `logger.getLevelNumber()` | ✅ |
| `logger.getLevel()` | ☑️ |
| `logger.setUseConsole()` | ☑️ |
| `logger.setOutputFile()` | ✅ |
|`logger.setQuitOnSevere()`| ✅ |
|`logger.setWidth()`| ✅ |
|`print2string()`| ✅ |
|`severeifnot()`| ✅ |
|`errorifnot()`| ✅ |
|`warnifnot()`| ✅ |
|`infoifnot()`| ✅ |
|`debugifnot()`| ✅ |
|`check_conditions()`| ✅ |
|`is_definitely_true()`| ✅ |

### `PEcAn.visualization`

| Function Name | Status of Unit Testing |
|---|---|
| `add_icon()` | ✅ |
| `ciEnvelope()` | ⭕ |
| `map.output()` | ⭕ |
| `data.fetch()` | ✅ |
| `plot_netcdf()` | ✅ |
| `dhist()` | ⭕ |
| `iqr()` | ⭕ |
| `plot_data()` | ✅ |
| `theme_border()` | ⭕ |
| `vwReg()` | ⭕ |

### `PEcAn.qaqc`

| Function Name | Status of Unit Testing |
|---|---|
| `cull_database_entries()` | ✅ |
| `find_formats_without_inputs()` | ✅ |
| `find_inputs_without_formats()` | ✅ |
| `get_table_column_names()` | ✅ |
| `new.taylor()` | ☑️ |
| `write_out_table()` | ✅ |


