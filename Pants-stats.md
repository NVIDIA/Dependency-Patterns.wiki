```
2025-10-30 10:50:04 Command: pants --stats-format=text --stats-output-file=stats.txt --stats-log --stats-memory-summary run :go
Counters:
  backtrack_attempts: 0
  docker_execution_errors: 0
  docker_execution_requests: 0
  docker_execution_successes: 0
  local_cache_read_errors: 0
  local_cache_requests: 9248
  local_cache_requests_cached: 9244
  local_cache_requests_uncached: 4
  local_cache_total_time_saved_ms: 24705915
  local_cache_write_errors: 0
  local_execution_requests: 4
  local_process_total_time_run_ms: 762
  remote_cache_read_errors: 0
  remote_cache_request_timeouts: 0
  remote_cache_requests: 0
  remote_cache_requests_cached: 0
  remote_cache_requests_uncached: 0
  remote_cache_speculation_local_completed_first: 0
  remote_cache_speculation_remote_completed_first: 0
  remote_cache_total_time_saved_ms: 0
  remote_cache_write_attempts: 0
  remote_cache_write_errors: 0
  remote_cache_write_successes: 0
  remote_execution_errors: 0
  remote_execution_requests: 0
  remote_execution_rpc_errors: 0
  remote_execution_rpc_execute: 0
  remote_execution_rpc_retries: 0
  remote_execution_rpc_wait_execution: 0
  remote_execution_success: 0
  remote_execution_timeouts: 0
  remote_process_total_time_run_ms: 0
  remote_store_exists_attempts: 0
  remote_store_exists_errors: 0
  remote_store_exists_successes: 0
  remote_store_missing_digest: 0
  remote_store_read_attempts: 0
  remote_store_read_cached: 0
  remote_store_read_errors: 0
  remote_store_read_uncached: 0
  remote_store_request_timeouts: 0
  remote_store_write_attempts: 0
  remote_store_write_errors: 0
  remote_store_write_successes: 0
Memory summary (total size in bytes, count, name):
  48            1               pants.engine.internals.graph.SubprojectRoots
  56            1               pants.backend.project_info.filter_targets.FilterSubsystem
  56            1               pants.backend.python.goals.lockfile.PythonSyntheticLockfileTargetsRequest
  56            1               pants.backend.python.subsystems.setup.PythonSetup
  56            1               pants.backend.python.target_types_rules.PythonResolveFieldDefaultFactoryRequest
  56            1               pants.backend.shell.dependency_inference.AllShellTargets
  56            1               pants.backend.shell.dependency_inference.InferShellDependencies
  56            1               pants.backend.shell.dependency_inference.ParsedShellImports
  56            1               pants.backend.shell.dependency_inference.ShellMapping
  56            1               pants.backend.shell.lint.shellcheck.subsystem.Shellcheck
  56            1               pants.backend.shell.subsystems.shell_setup.ShellSetup
  56            1               pants.backend.shell.util_rules.shell_command.RunShellCommand
  56            1               pants.build_graph.build_configuration.BuildConfiguration
  56            1               pants.core.environments.rules.AllEnvironmentTargets
  56            1               pants.core.environments.rules.DockerPlatformFieldDefaultFactoryRequest
  56            1               pants.core.environments.subsystems.EnvironmentsSubsystem
  56            1               pants.core.goals.run.Run
  56            1               pants.core.goals.run.RunSubsystem
  56            1               pants.core.subsystems.debug_adapter.DebugAdapterSubsystem
  56            1               pants.core.util_rules.archive.ExtractedArchive
  56            1               pants.core.util_rules.archive.MaybeExtractArchiveRequest
  56            1               pants.core.util_rules.external_tool.DownloadedExternalTool
  56            1               pants.core.util_rules.system_binaries.BashBinary
  56            1               pants.core.util_rules.system_binaries.BinaryPathRequest
  56            1               pants.core.util_rules.system_binaries.SystemBinariesSubsystem
  56            1               pants.core.util_rules.system_binaries.SystemBinariesSubsystem.EnvironmentAware
  56            1               pants.core.util_rules.system_binaries.TarBinary
  56            1               pants.engine.environment.ChosenLocalEnvironmentName
  56            1               pants.engine.fs.Workspace
  56            1               pants.engine.internals.build_files.BuildFileOptions
  56            1               pants.engine.internals.dep_rules.MaybeBuildFileDependencyRulesImplementation
  56            1               pants.engine.internals.mapper.SpecsFilter
  56            1               pants.engine.internals.options_parsing._Options
  56            1               pants.engine.internals.parser.BuildFilePreludeSymbols
  56            1               pants.engine.internals.parser.Parser
  56            1               pants.engine.internals.session.SessionValues
  56            1               pants.engine.internals.synthetic_targets.AllSyntheticAddressMaps
  56            1               pants.engine.process.InteractiveProcessResult
  56            1               pants.engine.streaming_workunit_handler.WorkunitsCallbackFactories
  56            1               pants.engine.streaming_workunit_handler.WorkunitsCallbackFactory
  56            1               pants.engine.target.FieldDefaults
  56            1               pants.engine.target.InferredDependencies
  56            1               pants.engine.target.RegisteredTargetTypes
  56            1               pants.engine.target.TargetRootsToFieldSets
  56            1               pants.engine.target.TargetRootsToFieldSetsRequest
  56            1               pants.engine.target.TargetTypesToGenerateTargetsRequests
  56            1               pants.engine.unions.UnionMembership
  56            1               pants.goal.stats_aggregator.StatsAggregatorCallbackFactoryRequest
  56            1               pants.goal.stats_aggregator.StatsAggregatorSubsystem
  56            1               pants.init.bootstrap_scheduler.BootstrapStatus
  56            1               pants.option.global_options.GlobalOptions
  56            1               pants.option.global_options.KeepSandboxes
  56            1               pants.option.global_options.UnmatchedBuildFileGlobs
  56            2               pants.engine.env_vars.CompleteEnvironmentVars
  56            3               pants.engine.process.Process
  56            6               pants.base.specs.Specs
  56            349031          pants.engine.environment.EnvironmentName
  64            1               pants.engine.internals.synthetic_targets.SyntheticTargetsSpecPaths
  72            1               pants.engine.fs.DigestEntries
  88            1               builtins.ProcessExecutionEnvironment
  104           2               pants.engine.target.FilteredTargets
  112           2               pants.core.environments.target_types.EnvironmentTarget
  112           2               pants.core.util_rules.adhoc_process_support.ExtraSandboxContents
  112           2               pants.engine.env_vars.EnvironmentVars
  112           2               pants.engine.env_vars.EnvironmentVarsRequest
  112           2               pants.engine.target.FieldDefaultFactoryResult
  112           4               pants.base.specs.RawSpecsWithOnlyFileOwners
  112           4               pants.engine.internals.graph.Owners
  125           1               pants.engine.platform.Platform
  208           1               (native) session_values
  224           4               pants.core.goals.run.RunInSandboxRequest
  224           8               pants.backend.adhoc.run_system_binary.SystemBinaryFieldSet
  256           1               (native) read_link
  280           5               pants.core.goals.run.RunRequest
  280           10              pants.base.specs.RawSpecsWithoutFileOwners
  288           1               (native) downloaded_file
  336           6               pants.core.util_rules.system_binaries.BinaryPaths
  369           1               (native) construct_scope_
  369           1               (native) construct_scope_debug_adapter
  369           1               (native) construct_scope_environments_preview
  369           1               (native) construct_scope_filter
  369           1               (native) construct_scope_python
  369           1               (native) construct_scope_run
  369           1               (native) construct_scope_shell_setup
  369           1               (native) construct_scope_shellcheck
  369           1               (native) construct_scope_stats
  369           1               (native) construct_scope_system_binaries
  369           1               (native) pants.backend.shell.dependency_inference.find_all_shell_targets
  369           1               (native) pants.backend.shell.dependency_inference.map_shell_files
  369           1               (native) pants.core.environments.rules.determine_all_environments
  369           1               (native) pants.core.environments.rules.determine_local_environment
  369           1               (native) pants.engine.internals.build_files.evaluate_preludes
  369           1               (native) pants.engine.internals.build_files.extract_build_file_options
  369           1               (native) pants.engine.internals.dep_rules.get_build_file_dependency_rules_implementation
  369           1               (native) pants.engine.internals.graph.extract_subproject_roots
  369           1               (native) pants.engine.internals.graph.extract_unmatched_build_file_globs
  369           1               (native) pants.engine.internals.graph.field_defaults
  369           1               (native) pants.engine.internals.graph.find_all_targets
  369           1               (native) pants.engine.internals.graph.target_types_to_generate_targets_requests
  369           1               (native) pants.engine.internals.options_parsing.extract_keep_sandboxes
  369           1               (native) pants.engine.internals.options_parsing.parse_options
  369           1               (native) pants.engine.internals.specs_rules.setup_specs_filter
  369           1               (native) pants.engine.internals.synthetic_targets.all_synthetic_targets
  369           1               (native) pants.engine.intrinsics.session_values
  369           1               (native) pants.init.engine_initializer.EngineInitializer.setup_graph_extended.bootstrap_status
  369           1               (native) pants.init.engine_initializer.EngineInitializer.setup_graph_extended.build_configuration_singleton
  369           1               (native) pants.init.engine_initializer.EngineInitializer.setup_graph_extended.parser_singleton
  369           1               (native) pants.init.engine_initializer.EngineInitializer.setup_graph_extended.registered_target_types_singleton
  369           1               (native) pants.init.engine_initializer.EngineInitializer.setup_graph_extended.union_membership_singleton
  385           1               (native) construct_env_aware_scope_system_binaries
  385           1               (native) pants.backend.python.goals.lockfile.python_lockfile_synthetic_targets
  385           1               (native) pants.backend.python.target_types_rules.python_resolve_field_default_factory
  385           1               (native) pants.core.environments.rules.docker_platform_field_default_factory
  385           1               (native) pants.core.environments.rules.extract_process_config_from_environment
  385           1               (native) pants.core.environments.rules.resolve_environment_name
  385           1               (native) pants.core.util_rules.archive.convert_digest_to_MaybeExtractArchiveRequest
  385           1               (native) pants.core.util_rules.system_binaries.get_bash
  385           1               (native) pants.engine.download_file.download_file
  385           1               (native) pants.engine.internals.platform_rules.complete_environment_vars
  385           1               (native) pants.engine.internals.platform_rules.current_platform
  385           1               (native) pants.engine.internals.specs_rules.resolve_addresses_from_specs
  385           1               (native) pants.engine.internals.synthetic_targets.get_synthetic_targets_spec_paths
  385           1               (native) pants.engine.intrinsics.download_file
  385           1               (native) pants.engine.intrinsics.get_digest_entries
  385           1               (native) pants.engine.process.get_multi_platform_request_description
  385           1               (native) pants.engine.streaming_workunit_handler.construct_workunits_callback_factories
  385           1               (native) pants.goal.stats_aggregator.construct_callback
  401           1               (native) pants.backend.shell.dependency_inference.infer_shell_dependencies
  401           1               (native) pants.backend.shell.dependency_inference.parse_shell_imports
  401           1               (native) pants.backend.shell.util_rules.shell_command.run_shell_command_request
  401           1               (native) pants.core.util_rules.archive.maybe_extract_archive
  401           1               (native) pants.core.util_rules.external_tool.download_external_tool
  401           1               (native) pants.core.util_rules.system_binaries.find_tar
  401           1               (native) pants.engine.internals.specs_rules.find_valid_field_sets_for_target_roots
  401           1               (native) pants.engine.intrinsics._interactive_process
  417           1               (native) pants.core.goals.run.run
  560           10              pants.option.scope.Scope
  560           10              pants.option.scope.ScopedOptions
  770           2               (native) pants.core.environments.rules.get_target_for_environment_name
  770           2               (native) pants.core.util_rules.adhoc_process_support.merge_extra_sandbox_contents
  770           2               (native) pants.engine.internals.graph.filter_targets
  770           2               (native) pants.engine.internals.graph.find_owners
  770           2               (native) pants.engine.internals.specs_rules.addresses_from_owners
  770           2               (native) pants.engine.internals.specs_rules.addresses_from_raw_specs_with_only_file_owners
  770           2               (native) pants.engine.internals.specs_rules.resolve_addresses_from_raw_specs
  770           2               (native) pants.engine.intrinsics.create_digest
  802           2               (native) pants.engine.internals.platform_rules.environment_vars_subset
  1064          19              pants.engine.fs.PathMetadataResult
  1424          4               (native) root
  1604          4               (native) pants.backend.adhoc.run_system_binary.create_system_binary_run_request
  1604          4               (native) pants.core.goals.run._run_in_sandbox_behavior_rule.run_request_hermetic_SystemBinaryFieldSet
  1925          5               (native) pants.engine.internals.graph.address_families_from_raw_specs_without_file_owners
  1925          5               (native) pants.engine.internals.specs_rules.addresses_from_raw_specs_without_file_owners
  2422          6               (native) pants.core.util_rules.system_binaries.find_binary
  3850          10              (native) pants.engine.internals.options_parsing.scope_options
  4186          19              (native) path_metadata
  7315          19              (native) pants.engine.intrinsics.path_metadata_request
  93624         5               pants.engine.internals.mapper.AddressFamilies
  443328                18472           builtins.MergeDigests
  517104                9234            pants.backend.adhoc.adhoc_tool.GenerateFilesFromAdhocToolRequest
  517104                9234            pants.core.util_rules.adhoc_process_support.AdhocProcessResult
  517104                9234            pants.core.util_rules.adhoc_process_support.FallibleAdhocProcessResult
  517104                9234            pants.core.util_rules.adhoc_process_support.PreparedAdhocProcessRequest
  517104                9234            pants.core.util_rules.adhoc_process_support.ToolRunner
  517104                27702           pants.core.util_rules.adhoc_process_support.AdhocProcessRequest
  517160                9235            pants.engine.process.ProcessResult
  517160                9235            pants.engine.process.ProductDescription
  517216                9236            pants.core.util_rules.source_files.SourceFiles
  517216                9236            pants.engine.internals.graph._DependencyMapping
  517216                9236            pants.engine.target.TransitiveTargets
  517384                9239            pants.core.util_rules.adhoc_process_support.ResolvedExecutionDependencies
  517384                9239            pants.engine.target.FieldSetsPerTarget
  517888                18482           pants.engine.process.FallibleProcessResult
  653632                11672           pants.engine.internals.graph.GenerateFileTargets
  653632                11672           pants.engine.internals.graph.ResolvedTargetGeneratorRequests
  653632                11672           pants.engine.target.GeneratedTargets
  653632                11672           pants.engine.target.SourcesPaths
  653688                11673           pants.engine.internals.mapper.AddressFamily
  1057616               22033           pants.engine.internals.synthetic_targets.SyntheticAddressMaps
  1150960               22033           pants.engine.fs.DigestContents
  1170960               20910           pants.engine.fs.Paths
  1213696               1               pants.engine.target.AllTargets
  1233792               22032           pants.engine.internals.build_files.OptionalAddressFamily
  1233792               22032           pants.engine.internals.synthetic_targets.SyntheticAddressMapsRequest
  1233792               33705           pants.engine.internals.build_files.AddressFamilyDir
  1307432               23347           pants.engine.internals.graph._AdaptorAndType
  1307432               23347           pants.engine.internals.parametrize._TargetParametrizations
  1307432               23347           pants.engine.internals.parametrize._TargetParametrizationsRequest
  1680984               23347           pants.engine.internals.target_adaptor.TargetAdaptor
  3555090               9234            (native) pants.engine.intrinsics.digest_subset_to_digest
  3555475               9235            (native) pants.engine.intrinsics.remove_prefix
  3555860               9236            (native) pants.engine.internals.graph.transitive_dependency_mapping
  3555860               9236            (native) pants.engine.internals.graph.transitive_targets
  3557015               9239            (native) pants.engine.internals.graph.find_valid_field_sets
  3702834               9234            (native) pants.backend.adhoc.adhoc_tool.run_in_sandbox_request
  3702834               9234            (native) pants.core.util_rules.adhoc_process_support.convert_fallible_adhoc_process_result
  3702834               9234            (native) pants.core.util_rules.adhoc_process_support.create_tool_runner
  3702834               9234            (native) pants.core.util_rules.adhoc_process_support.prepare_adhoc_process
  3702834               9234            (native) pants.core.util_rules.adhoc_process_support.run_prepared_adhoc_process
  3703235               9235            (native) pants.engine.process.fallible_to_exec_result_or_raise
  3703636               9236            (native) pants.core.util_rules.source_files.determine_source_files
  3704839               9239            (native) pants.core.util_rules.adhoc_process_support.resolve_execution_environment
  3708448               9248            (native) pants.engine.intrinsics.execute_process
  4493720               11672           (native) pants.engine.internals.graph.resolve_generator_target_requests
  4493720               11672           (native) pants.engine.internals.graph.resolve_source_paths
  4494105               11673           (native) pants.engine.internals.build_files.ensure_address_family
  4680472               11672           (native) pants.engine.internals.graph.generate_file_targets
  6205248               110808          pants.core.target_types.GenerateFileSourceRequest
  6722352               120042          pants.engine.target.GeneratedSources
  7112105               18473           (native) pants.engine.internals.graph.resolve_unparsed_address_inputs
  7112490               18474           (native) pants.engine.intrinsics.merge_digests
  7239568               129278          pants.engine.target.ExplicitlyProvidedDependencies
  7239568               129278          pants.engine.target.ExplicitlyProvidedDependenciesRequest
  7239568               646390          pants.engine.target.DependenciesRequest
  7239624               129279          pants.engine.target.HydratedSources
  8050350               20910           (native) pants.engine.intrinsics.path_globs_to_paths
  8305840               129285          pants.engine.target.Targets
  8473584               293392          pants.engine.fs.PathGlobs
  8482320               22032           (native) pants.engine.internals.build_files.parse_address_family
  8482320               22032           (native) pants.engine.internals.synthetic_targets.get_synthetic_address_maps
  8482705               22033           (native) pants.engine.intrinsics.get_digest_contents
  8988595               23347           (native) pants.engine.internals.build_files.find_target_adaptor
  8988595               23347           (native) pants.engine.internals.graph._determine_target_adaptor_and_type
  9149056               163376          pants.engine.target.WrappedTarget
  9362147               23347           (native) pants.engine.internals.graph.resolve_target_parametrizations
  10330728              138521          pants.engine.target.UnexpandedTargets
  10995952              147767          pants.engine.addresses.Addresses
  11820080              147751          builtins.Snapshot
  12245576              218671          pants.build_graph.address.MaybeAddress
  14321920              179029          builtins.Digest
  20544744              22028           (native) scandir
  31488624              218671          builtins.Address
  36736728              437342          builtins.AddressInput
  37727740              122481          (native) digest_file
  44434008              110808          (native) pants.core.target_types.hydrate_file_source
  45118774              9248            (native) process
  49772030              129278          (native) pants.engine.internals.graph.convert_dependencies_request_to_explicitly_provided_dependencies_request
  49772030              129278          (native) pants.engine.internals.graph.determine_explicitly_provided_dependencies
  49772030              129278          (native) pants.engine.internals.graph.resolve_dependencies
  49774725              129285          (native) pants.engine.internals.graph.resolve_targets
  51840879              129279          (native) pants.engine.internals.graph.hydrate_sources
  53330585              138521          (native) pants.engine.internals.graph.resolve_unexpanded_targets
  54700030              142078          (native) pants.engine.intrinsics.path_globs_to_digest
  56884135              147751          (native) pants.engine.intrinsics.digest_to_snapshot
  62899760              163376          (native) pants.engine.internals.graph.resolve_target
  84188335              218671          (native) pants.engine.internals.build_files.maybe_resolve_address
  84188335              218671          (native) pants.engine.internals.build_files.resolve_address
  112426605             142078          (native) snapshot
Observation histogram summaries:
Summary of `local_process_time_run_ms` observation histogram:
  min: 4
  max: 401
  mean: 190.500
  std dev: 178.704
  total observations: 4
  sum: 762
  p25: 4
  p50: 23
  p75: 334
  p90: 401
  p95: 401
  p99: 401
Summary of `local_cache_time_saved_ms` observation histogram:
  min: 0
  max: 85759
  mean: 2673.003
  std dev: 1684.014
  total observations: 9244
  sum: 24709241
  p25: 1964
  p50: 2431
  p75: 3185
  p90: 3845
  p95: 4687
  p99: 6195
Summary of `local_store_read_blob_time_micros` observation histogram:
  min: 4
  max: 2166783
  mean: 69195.348
  std dev: 137700.937
  total observations: 157439
  sum: 10894046424
  p25: 15
  p50: 18655
  p75: 72255
  p90: 190335
  p95: 322047
  p99: 730623
Summary of `local_store_read_blob_size` observation histogram:
  min: 33
  max: 2406399
  mean: 251.036
  std dev: 6127.898
  total observations: 157439
  sum: 39522877
  p25: 82
  p50: 84
  p75: 101
  p90: 133
  p95: 1297
  p99: 2851
```