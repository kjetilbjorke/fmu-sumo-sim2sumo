# Changelog

## [0.15.0](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/compare/v0.14.0...v0.15.0) (2026-12-08)


### Features

* Add "grid" datatype, format cpgrid_property names and add time metadata for dynamic grid properties ([#153](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/153)) ([ef3f43c](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/ef3f43c74f4705ccc4aa1e412a6340088d655184))
* add dynamic grid property configuration ([#164](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/164)) ([f37940e](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/f37940eb5abe9552fe62d16064f08ae95782a160))
* Add notify on Slack step to github workflow ([#139](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/139)) ([124c439](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/124c439ae9863ba97f3cc31cae36c6448b641b94))
* add self as tracklog source ([e0d4293](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/e0d4293c60337f153ffbce89d6e004bc58d90c6f))
* add sim2sumo version to _sumo ([#220](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/220)) ([90b245a](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/90b245a27f414c2ede2be885258cfedf3e4b422b))
* Add unit metadata to grid properties ([#163](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/163)) ([8e58752](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/8e5875230795d4c6c0bc9faf176d5295a6550a39))
* default unit to metric ([#188](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/188)) ([ef85719](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/ef8571952f75414b7135e69c3ce2134dcbc78721))
* delegate global config loading to fmu-dataio ([#214](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/214)) ([6b8e297](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/6b8e297a70e7190ad91611184e936fe7c422cda3))
* Explicit set classification level for standard results ([#254](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/254)) ([613f957](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/613f957000be9ef550d711a76ce117287a1ae642))
* get "name" metadata using regex ([#168](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/168)) ([3974179](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/3974179a9609bc83b2f830d4e8b1d7cbf82b5b2a))
* get sumo env from environment variable ([#175](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/175)) ([d3031ec](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/d3031ec9d0ba01b849fe2274bc09a1589d10954b))
* Link grid properties to a geometry ([#127](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/127)) ([20f5345](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/20f5345ece22a455547f453fc13ccebc88e002b0))
* mark tables as standard results ([#194](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/194)) ([ce9f1ab](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/ce9f1abc769add65601751c8de6cf12298bbbb92))
* remove options from config ([#134](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/134)) ([3f792d0](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/3f792d0ea8b98f01373f5cab16427d57510c2d3c))
* simulator in-place volumes ([#247](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/247)) ([ac56980](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/ac569804e8550339976a8ffcc8856a5a12f980ae))
* Split summary tables before upload ([#129](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/129)) ([04c1730](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/04c1730d2370cc2dc774a8cf50ef9df509bddfbd))
* upload all vfp tables in one table with human-readable headers ([#219](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/219)) ([b5c496d](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/b5c496d84ce4b931171b5190ed54a9ba997ead4e))
* Use content=simulationtimeseries for summary files ([#128](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/128)) ([39d6d90](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/39d6d90eb9b75ee45022cea3e4c2bb936eee9bda))
* use Erts newer plugin system ([#157](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/157)) ([60252ed](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/60252ed7a230836007fa348a1289598f920e01be))


### Bug Fixes

* assert sumo_env is valid in forward model ([#177](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/177)) ([a62bfaa](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/a62bfaafacfb4e5dc5d0221162e46dcca1fe2c20))
* check grid datatype specified ([#158](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/158)) ([69e2af6](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/69e2af6d3c4074c4abcff9e5b3178499d42c21de))
* correct dependency on pyarrow ([#145](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/145)) ([f690197](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/f690197aebcc3cc3a2feb889cf015281b89a0e68))
* correct red2df module name for transmissibility data upload ([#196](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/196)) ([be3b4f8](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/be3b4f8533701c63802e18f997892778444eeb91))
* Default arrow conversion to string type ([#122](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/122)) ([54004b1](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/54004b1d44e95980667d06e53beb98a35bd50f50))
* delete objects separately after test ([#173](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/173)) ([a5e22cf](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/a5e22cf4fe51afe420ff25025e5266178e230a19))
* don't upload empty tables ([#207](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/207)) ([66f4c5c](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/66f4c5ccf3aeb46e694f446ffbbfcdd382a0e817))
* error handling if no files ([#178](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/178)) ([d99e1be](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/d99e1be50b28a77b123a1049cc60137ae31f7360))
* fail tests if failing to clean up after check ([#236](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/236)) ([3b01092](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/3b01092e9ef0da0d03d73e0eed37e2d2e65f8a8f))
* Fresh connection per upload batch ([#229](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/229)) ([1b60a5f](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/1b60a5fd5aa9217099290b5892a9c344ce7100ab))
* Get grid 'name' metadata from simulation data file name ([#159](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/159)) ([0c83d5f](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/0c83d5fd7590970bcb1d4da7e57eafb5e8f16ae2))
* get httpx response status_code correctly ([#237](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/237)) ([e1d361e](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/e1d361eedb8bbdf52486d1996cb7e5fd05a76baa))
* get missing time metadata for grid properties ([#151](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/151)) ([6b49f2b](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/6b49f2b5ff46cd3cd012b656a4231ff4eab995b8))
* ignore ensemble file when checking number of uploaded files ([#147](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/147)) ([81608ec](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/81608ecb3269a2ab5d27d0c61215011c59373261))
* install required dependency on test runner and use dev_schema ([#137](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/137)) ([0bd5f8c](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/0bd5f8c4187701949a5cf85aecb53f3c2f93a53e))
* leave fmu.sumo as a namespace package ([#239](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/239)) ([2c01c2a](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/2c01c2a64152887715ad8951b79bd92f16cd4f90))
* make datatypes=all return list of submodules (as intended) ([#143](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/143)) ([7dd5a14](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/7dd5a1449e865d28d8c1683f7d535abbb5b4ffcd))
* more user-friendly error message when access token is missing ([#190](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/190)) ([8238d70](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/8238d70468f2794801a635e0b5ffef2df644f102))
* relative_path is overwritten ([#131](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/131)) ([c6b94a1](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/c6b94a12e6c33a8a012bda30d5d2dd7e331e08fb))
* rem parent object dependency ([#228](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/228)) ([28f6d65](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/28f6d651784486c75639a0487ee0e3967097e38f))
* remove global config in calls to sump uploader ([#244](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/244)) ([80a150c](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/80a150c5037c62a320c1e74d6258862f554cecc3))
* remove sumo_login check at startup ([#223](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/223)) ([d8bd027](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/d8bd027ec87ed88d117c892f1b778e6e60161284))
* set correct column names in split table metatadata ([#132](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/132)) ([e875bbf](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/e875bbf49db156ecd556ef346c7167e696d6f734))
* simplify docs ([#197](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/197)) ([3898ce2](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/3898ce2eea2a0e3f81672366870dd649fb8a03a5))
* source_package documentation for Sim2Sumo ([#191](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/191)) ([248fcd8](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/248fcd8a351ea54dad02cde560f6a94f1ab863e9))
* split table chunk columns metadata ([#133](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/133)) ([191c081](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/191c081bc1e7dadc96f216443365fe45769eff2f))
* tests include timezone in timestamps ([#148](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/148)) ([442c057](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/442c057be92a4833ed6cb97e0b480b1315803a1a))
* tests using removed verbosity parameter ([#246](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/246)) ([460d96f](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/460d96fe66f5e340f3289462175f3aa914a0f4cd))
* typo in docs ([#204](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/204)) ([f1c7e71](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/f1c7e716491dd1b01cd85a0e57c1a8b5ea19db86))
* update forward model description ([54efa0a](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/54efa0acb96fc49a03fe22b1371e6e36ff7be52a))
* use a single config file ([#181](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/181)) ([88613f6](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/88613f68f7d8c028f5c58aad3e965430a7a66696))
* use fmu-sumo-uploader client id when initializing SumoClient. ([#227](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/227)) ([9bd5994](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/9bd5994536e66a109ff3b1d14918ce5dbaad05e2))
* use shared key token for authorization towards Sumo ([#142](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/issues/142)) ([e1ace79](https://github.com/kjetilbjorke/fmu-sumo-sim2sumo/commit/e1ace79e2a7a0056c7b76df9e9e28a22373a55a4))

## [0.14.0](https://github.com/equinor/fmu-sumo-sim2sumo/compare/v0.13.1...v0.14.0) (2026-12-01)


### Features

* Explicit set classification level for standard results ([#254](https://github.com/equinor/fmu-sumo-sim2sumo/issues/254)) ([613f957](https://github.com/equinor/fmu-sumo-sim2sumo/commit/613f957000be9ef550d711a76ce117287a1ae642))

## [0.13.1](https://github.com/equinor/fmu-sumo-sim2sumo/compare/0.13.0...v0.13.1) (2026-11-25)


### Bug Fixes

* update forward model description ([54efa0a](https://github.com/equinor/fmu-sumo-sim2sumo/commit/54efa0acb96fc49a03fe22b1371e6e36ff7be52a))
