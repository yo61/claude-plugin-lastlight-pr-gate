# Changelog

## [1.0.1](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v1.0.0...v1.0.1) (2026-12-20)


### Bug Fixes

* stop syncing pr-review.yaml, gone since 0.50 ([#71](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/71)) ([caa551f](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/caa551ff9ef7a5818f0178a73294b4a0b83183cc))

## [1.0.0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.5.0...v1.0.0) (2026-12-08)


### ⚠ BREAKING CHANGES

* dismissed.json is read from the store, not from .lastlight/pr-review/ in the repository. An existing .lastlight/ directory in a clone is no longer used and can be deleted.

### Features

* keep review artefacts outside the working tree ([#60](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/60)) ([bcf0945](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/bcf0945256ea4011761897ad78c371860fb15764))


### Bug Fixes

* refuse a work session the review store by name ([#64](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/64)) ([54e53b7](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/54e53b76930e82b8b8b433260526cd08991d4bce))

## [0.5.0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.4.1...v0.5.0) (2026-11-06)


### Features

* **dependency-review:** trust a complete release list over a version gap ([#49](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/49)) ([6f7468c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/6f7468cad777f92eba26c8dceb5f618cfcf5cc3d))

## [0.4.1](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.4.0...v0.4.1) (2026-11-03)


### Bug Fixes

* set shell options before dependency-review-run.sh sources its library ([#45](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/45)) ([dea839a](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/dea839a55836e1aa197463f83edc438150aa41ad))

## [0.4.0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.3.0...v0.4.0) (2026-10-28)


### Features

* let dependency reviews read evidence and name post-merge checks ([#41](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/41)) ([02c14ea](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/02c14ea8aac1dde9daa333ae8b568cbf371a3e24))

## [0.3.0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.2.2...v0.3.0) (2026-10-25)


### Features

* add dependency-review-run.sh for dependency-update PRs ([4e0ff8d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4e0ff8d4e89717b9c41b2a32871f96d396bf0c6f))


### Bug Fixes

* **tests:** clear git's repository env vars the suites must not inherit ([4e0ff8d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4e0ff8d4e89717b9c41b2a32871f96d396bf0c6f))
* **tests:** make readme-counts police every suite, not only lastlight-* ([4e0ff8d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4e0ff8d4e89717b9c41b2a32871f96d396bf0c6f))

## [0.2.2](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.2.1...v0.2.2) (2026-10-02)


### Bug Fixes

* grant both spellings of the findings path ([6be8213](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/6be8213a73591e75ec1801910d4b11f07973db8f))
* grant both spellings of the findings path ([dcc89e8](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/dcc89e8963bb0653ca9e3b19dcbc29697f6e6c95))
* **review:** kill the session even when ps cannot list it ([0591518](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/059151899eed70817e189650780860739b6c3527)), closes [#23](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/23)
* **review:** show what a timed-out reviewer was still running ([466d5be](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/466d5be287b98864752e31d1825736a50aae9371)), closes [#23](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/23)
* **review:** tell the reviewer what it cannot reach, and diagnose timeouts ([fdad0ba](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/fdad0babdeb4ea9b4a69aa5213d1afae6ee43373))
* **review:** tell the reviewer what its environment cannot reach ([253d556](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/253d5563931491e553389cd83864c9ab8be01d10)), closes [#23](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/23)
* track the units+sites prompts, drop the removed adjudicator ([09f3722](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/09f3722aecd53198b266f5482ca6582fedcb8cd9))
* track the units+sites prompts, drop the removed adjudicator ([b19b719](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b19b719ba8fd346c8020b601df54c230d59865fa))

## [0.2.1](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.2.0...v0.2.1) (2026-09-16)


### Bug Fixes

* clean up a workspace nobody else is going to ([70238ae](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/70238ae5073f3bbddb6b2ba7f92f2c28646896ba))
* clean up a workspace nobody else is going to ([60cac49](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/60cac49ce8da216b0d738f9ac71beb11b3246d2e))

## [0.2.0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.1.1...v0.2.0) (2026-09-16)


### Features

* gate PR creation, not every write to a pull request ([56c7bb1](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/56c7bb1d8285ff3fd3f825cd4a1abb9e5bc99730))
* review uncommitted work with --working-tree ([3de9a4c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/3de9a4c9a2c834d74de64547715fd3a7f30b8c70))
* run the review in an independent session, and require it ([45eae6d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/45eae6d5686b5afe8fb56adae90aabc46e380f09))
* run the review in an isolated sandbox, and re-enable probes ([785cd88](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/785cd88ca3ef27db067acceea0d93ea10e994d58))
* run the review itself, sandboxed, and sandbox the work too ([8f46698](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/8f4669874627b8193ee001b2298e06a85427ac1b))
* sandbox the work, not only the review ([e4ed06f](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e4ed06f20da2f8378e294d304de54c54c9d0858a))


### Bug Fixes

* a heredoc body is data, and the remote is not a ref ([52ca6e7](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/52ca6e72254c6d00e1d0637b959a546d2c9d7c66))
* a PR-open must not answer for a push, and a backtick is not part of a word ([e4506f8](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e4506f8e316a01ccdeefe5e4370f30d4b22a928c))
* a push must name its refs, its subcommand, and its own directory ([0b1d5b8](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/0b1d5b89c51ab230f146763768cf27a5748525c9))
* a query string on the pulls collection is still the pulls collection ([e532a91](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e532a91f973c5891afa3334fb8e27a9b7cc07642))
* a severed segment is not a push with no refs, and every open is judged ([44c7576](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/44c7576ebb45517eba7aac457ca6fb18dec7f3d0))
* an & in a redirection is not a command separator ([a85ba55](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/a85ba556775abf38479e73ffbced3a5c77435965))
* arithmetic is not a heredoc, and a tag by bare name lands nothing ([f6b0cfa](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f6b0cfa0ffb30577bb124a302722ee7f5f8ca331))
* ask the reviewer for the path its write rule actually allows ([1abdec4](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/1abdec4876040efa71269a8a76debb758275a684))
* close four gaps the review found in the work sandbox and the gate ([3441415](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/34414158b26cd2f6520c407cb1c0c6c2a7f3fe6a))
* copy untracked files without depending on rsync ([a3f65d0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/a3f65d016d918a8201071603a37103efccbe946f))
* default the suites to this repo, not to the installed copy ([e28240a](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e28240a454838c86d97ba43c3b93e45d85baf751))
* deny credential READS by rule, not only by OS sandbox ([4531009](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4531009078daca23250beb26505c4345e9d0ce24))
* deny host reads in the unsandboxed fallback ([e1070e8](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e1070e8daecf6ebd924a716dbd9d95aefb78798d))
* deny reads of git's own HTTPS credential store ([ab7d4e5](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/ab7d4e5b41d02aba0dc781e11b92c705905d8994))
* deny the sandboxed reviewer Bash reads of $HOME, not just credentials ([b6f9a0d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b6f9a0ddf3f849cd94a0435f8bcdc60421f49e00))
* deny the work session $HOME's other trees, one entry at a time ([11558ae](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/11558ae3d6ed33df11833e0a2767d78fd89e60c4))
* **deps:** make [#11](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/11) mergeable ([c1bda18](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/c1bda1826bb70afacf3d9c7d9c1ac898c9ca7967))
* derive the edit-deny list rather than maintaining a second one ([78331a0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/78331a098001d66883feebd63df1f6c8592829cf))
* double quotes do not hide a command from the shell, or from this gate ([6def750](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/6def7506b5b5aa0cd0c8fd1ebb736887003c1770))
* enumerate $HOME entries whose names begin with two dots ([cc42a50](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/cc42a504aeeffc3cb507482df795ea468919f532))
* follow the cd chain, and check a branch name before it becomes a path ([4e84cd5](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4e84cd5ad60b6b0f59a75cd6f4c0681c36f89c1f))
* force refspecs and push options are ordinary, not unresolvable refs ([f4d243c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f4d243cb77486e285ff94c7a68f0bf85e0fb7fcd))
* gate a gh api call only when it writes ([bcd92a5](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/bcd92a55d8ef66387bcdfc91cf8a4194dce870f6))
* gate a gh api call unless it is provably a read ([67a5144](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/67a5144f1085d0fd5a841cefdcd505e186ecaca6))
* give the review sandbox a scratch directory ([f853fff](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f853fffd7f5a21a3f23a5d5b72abab0c8c0a9d19))
* give the work probe a Read test, and both probes a testable tool list ([5470663](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/5470663d8f2960cb69d8b07c679295beb58b2296))
* grant the findings file with Edit, and reach the guard that says so ([e357ea2](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e357ea2cc1a601e5efc8bdd89bc9081660d934d7))
* hash the diff the way the recorder does, and carry binary changes ([7abfe77](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/7abfe776830aedc017034b16d90a073eb7bb3a15))
* join backslash-newline continuations before anything scans the command ([a2983ed](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/a2983edf09d8f6582d5c6f2c245043c3ac0bb916))
* judge a gh call by the words gh gets, and hand the reviewer an environment ([81e9c08](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/81e9c08f112bb979d5d78ed69e80596e6a48921b))
* judge a PR-open where it runs, and read the endpoint gh would read ([f8e327c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f8e327c257f5ab3105865b4f3d93a22a97ae765c))
* judge a push whose ref comes from a quoted substitution ([81dd4df](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/81dd4dfb2736d525e64b099078d73ea8efbf14d7))
* judge a work workspace by its tree, not by its root alone ([5d272e6](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/5d272e6394335aafefb12dad425fe9003df11c80))
* judge an unterminated quote only once it is a gh pulls call ([40269f2](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/40269f29f3d70aaa929fe3a5763f52a6007df58e))
* judge each gh invocation on its own, not the whole command line ([5c8b78d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/5c8b78d2c2f13dfa0bffcf3d8ee215801002fb98))
* judge each git push on its own, and say what the work sandbox does not confine ([1b03e05](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/1b03e052f5321d942d3cfecd1e5b0aec576598de))
* keep a subshell's cd inside it, and stop `skip` clearing the bar ([6e9bd32](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/6e9bd320310e553d79658d04d24d344ca1150a2e))
* keep the last review's artefacts out of the next review's workspace ([600173f](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/600173f7d8c15580081447a3cfd5e40f56cdc083))
* keep the real repository readable, and stop testing this machine ([94a13b4](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/94a13b490dfbdc176be6ce02a5f4e6ee8427e809))
* keep the review's egress override out of the work sandbox ([aed48f0](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/aed48f0def49e63ffdfd48e286da1588f7db1312))
* keep the reviewed branch out of the paths the runner writes ([0644499](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/0644499c6750132afb369fe6ae0be097ed1db106))
* keep the workspace out of its own deny list, and prove it is editable ([f9b5a99](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f9b5a99f1a3bc43209a96b6a13d9fdb025172892))
* key a workspace by the repository, not by its basename ([c9c9198](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/c9c919814b3b4778e3a3c51e38e35acee05478d9))
* land onto the branch the repository is already sitting on ([57133ab](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/57133ab57ae8885f859d5943ca6eb80b92351db7))
* let -h reach the --help handler ([53ce977](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/53ce977a90d95bcf46d55b9e0e1d84cb6d5b6cc8))
* let the reviewer create its own findings file ([8774e87](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/8774e872c8aede54b4c75758cf52479a5df67f47))
* lint with one pinned shellcheck, locally and in CI ([189e913](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/189e91373bb68617382e78bbda78094c6cc69ce3))
* make the containment probe test the Read tool, not only Bash ([fb141b4](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/fb141b4a78a51208f0520b674a01d7b6147415a6))
* match both spellings of gh's write flags ([f90dad6](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/f90dad67a8065c1b36fc4c6044ce6cd761f7da0c))
* move the workspace signal out of the writable clone ([b009774](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b009774970ff2a34b2aedb464853800ce951c539)), closes [#7](https://github.com/yo61/claude-plugin-lastlight-pr-gate/issues/7)
* name the shellcheck config instead of letting it search for one ([e0123eb](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e0123ebb9a70341a9a7e7828ce81408dd84f9250))
* parens separate commands, so (gh api ...) is a gh api call ([1693690](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/1693690173361350cf8875ca1e84336060d26039))
* parse options in a loop so their order does not matter ([2698152](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/269815212c82cb34e8468163e27e68179fb3188d))
* parse the cd fallback, and allocate registry names atomically ([be1203b](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/be1203b1af33a24119d28ef5f87d05c4f96e85bd))
* parse the command once, as the shell would, and decide only from words ([5ba54bd](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/5ba54bd83827ed13161e46ddcea4396c149155a6))
* point the escape canary somewhere the write could actually succeed ([0555612](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/0555612ca77549e80cc6fb46e3feec5577b2b644))
* prove the sandbox engaged instead of inferring it from silence ([b5ddfaa](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b5ddfaaf0a4ee4b2d51c8e3a856d8e048f27b5a3))
* prove the sandbox engaged, and cover the isolation policy with tests ([b7abab5](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b7abab52c2509f1dc9495868c5ff12d788910f72))
* put the lint settings in the repository, not in a personal home directory ([c90a67a](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/c90a67a2a5783fa5d84e89f58c96cce2b07ccb75))
* read a push from the words, and let a backtick separate ([4dddbed](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4dddbed481c04999de7da4190e81edfe23c85a57))
* read option values as values, and stop reads leaving through findings.json ([3c6dc26](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/3c6dc265662346c86b21af90adc51cd6810ad97c))
* read the method gh would actually send, not any it mentions ([a9c47b2](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/a9c47b2edd61c4ce487bf96a5a81e56380c7530c))
* refuse a committed symlink at the runner's own output paths ([88ddb5c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/88ddb5cb52b2879a0c1584560dcad167951b8882))
* refuse a dirty tree before spending a review ([b6974d3](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b6974d3f170b72b838f66c46a2208f920f5bd884))
* refuse a push for the ref it cannot read, not for a dollar anywhere ([252b51e](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/252b51e1c46ab20f974b51da612a4b8204861f79))
* refuse pushes and PR-opens from a work workspace ([75e768d](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/75e768da1eb80361efadf5bc8da0079968bc55c3))
* report a failing suite instead of dying blank ([b2128c7](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/b2128c736683cedd9c412e45b84a5417ba109ac7))
* resolve the source directive against the script, not the caller's cwd ([00097e7](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/00097e7b94a7982e19899162ff4fa8b0f2033c72))
* run the timeout the machine has, not the one the check asked about ([74f7d60](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/74f7d601fb48241d0866b2f197291cdbf5dc9627))
* say which failure ended the review, not "see the log" ([c82fa55](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/c82fa55a53d2c89b5414c57c34a84f6369f38a97))
* scan the output directory instead of listing the names written today ([c367756](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/c367756199af29fd2b5ae78dbbf5a997a391d8b7))
* scope the reviewer's reads instead of listing what to protect ([e3a29cb](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/e3a29cbc20f51871a188ee40f9160179a99a46aa))
* scope the reviewer's temp grant to the review, not the shared root ([39fa6db](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/39fa6db53d2a443981003fa64ef5b405eea6dee0))
* scope the reviewer's writes, and repair the recovery path ([9600d05](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/9600d05e0bd8cae7fe132717f1a73acac1adbada))
* stop --working-tree requiring a remote it never uses ([8eb3511](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/8eb3511be4afc693dae289e20b7b146158a16a20))
* stop a safety check depending on a tool the runner does not require ([d07c565](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/d07c565026d6be4be8912393a800f38c090fad06))
* stop discarding an explicit tool override when sandboxed ([5ff2ea4](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/5ff2ea424effabb1ad92a60d33912b0ebe1ef0d8))
* stop the gate refusing what the contract says it does not gate ([7e0b93a](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/7e0b93ad03b42f40d9b37cc6b0f19b841254812f))
* stop the inconclusive-probe message asserting a cause it cannot know ([073c52c](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/073c52c39cf911db3556034889b0f643bf05e2b3))
* stop the reviewer's artefact being a path out of the sandbox ([97c3813](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/97c381369527d33577a516b4fdc9f3c5edb7edfc))
* stop the working-tree diff from swallowing its own output ([248cb89](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/248cb89de53eb96b2de71109fa8e16eb424ef44d))
* strip redirections off the endpoint, and stop the suites inheriting git config ([7e67d2b](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/7e67d2b8795eed90385f98bfcb6b89f414833445))
* take the push arguments from the same words that found the push ([bb8e269](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/bb8e26948cc89ff600b2932441f966b1984b80c2))
* tell an inconclusive probe apart from an escaped canary ([23e31e3](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/23e31e3bff780e34bcda30f92ba99d42e02ae6f2))

## [0.1.1](https://github.com/yo61/claude-plugin-lastlight-pr-gate/compare/v0.1.0...v0.1.1) (2026-09-04)


### Bug Fixes

* **tests:** pin the fixture repo to `main` instead of inheriting ([8bcfeb3](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/8bcfeb35e3e4ea373aa1c1e38624c86079e96bc7))
* **tests:** pin the fixture repo to main instead of inheriting ([4d14321](https://github.com/yo61/claude-plugin-lastlight-pr-gate/commit/4d143217915fbf1a0e0bd7d01487e78eb7d18c6c))
