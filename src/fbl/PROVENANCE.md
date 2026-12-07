# Where the files under src/fbl/ come from

They are the FBL library of the Visual Studio Code host, copied unchanged, byte for byte, from `src/core/fbl/` of [etalii-adp/etalii.adp.ide.vscode](https://github.com/etalii-adp/etalii.adp.ide.vscode), which is licensed under the Apache License 2.0, as this repository is. Do not edit a file here: a correction goes to that repository and arrives with a newer copy.

- Refresh them with `node scripts/sync-fbl.mjs [etalii.adp.ide.vscode=<git ref>]`.
- `node scripts/sync-fbl.mjs --check` compares every file with the SHA-256 below.

| File | Repository | Path | Commit | SHA-256 |
| --- | --- | --- | --- | --- |
| `documents/documentLoader.ts` | etalii.adp.ide.vscode | `src/core/fbl/documents/documentLoader.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `2adb705ed11d071a6e21d2092d00de09aa3aa81681ee3c063478197f93b9e943` |
| `documents/jsonReader.ts` | etalii.adp.ide.vscode | `src/core/fbl/documents/jsonReader.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `57da3ef1072b689695724b5f86598629f5743af441f1c9062493ff28e632727a` |
| `documents/types.ts` | etalii.adp.ide.vscode | `src/core/fbl/documents/types.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `6dfa904c1775bd87df45635028b9d0e33061b19958b5a81ba58ccc2f2aefd284` |
| `expressions/cel.ts` | etalii.adp.ide.vscode | `src/core/fbl/expressions/cel.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `d9cd42cf816daa748c38a949161a08e83bc5d7639ed48d2275ae34b6d839da93` |
| `expressions/regexMatcher.ts` | etalii.adp.ide.vscode | `src/core/fbl/expressions/regexMatcher.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `18e3a6d1bd39257d1955d7404303631c1d6fdf22f21e2863d7d89800f669daf8` |
| `expressions/regexSubset.ts` | etalii.adp.ide.vscode | `src/core/fbl/expressions/regexSubset.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `8cb00c6dcc0b0de0d29642b4bac5895e1be4f83e95629bd87ee4b033105d200f` |
| `families/bullets/bulletsFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/bullets/bulletsFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `34c222a9335d5f1266131076d41ec73ebc8549a981ca307b69a6f030a9275a32` |
| `families/bullets/bulletsParser.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/bullets/bulletsParser.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `0c88f9478415b72de729288232e101299e138549a2e14581e39509ba673e61f9` |
| `families/bullets/columns.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/bullets/columns.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `c4a19eafe6815d76ba8639c7cbef0589b4bd09a1392b7c766d338dcc5d19325e` |
| `families/json/jsonFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/json/jsonFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `51bc91091764d1bbd6440c8dad999dbadad16b9d2f2e2da8dee09e77a59be33a` |
| `families/lines/linesFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/lines/linesFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `35b9bc76b96adcc8062b347dd680ff2b2b989a089638c398b5a7a8ed31dd26a6` |
| `families/xml/xmlFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/xml/xmlFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `e8268793de0c08e524c715ccde76fcf0b8b531fca4de008ac1ef9c4a7abc42a2` |
| `families/yaml/flowReader.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/yaml/flowReader.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `f5e74039493990ce0821b59be7b9612527b9e54dd9725c242e59ba885f443f58` |
| `families/yaml/yamlFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/yaml/yamlFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `c9e3bc56cca311298fdec120b35337573e71bed8cb03897ad6b17ce38fc21586` |
| `families/yaml/yamlParser.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/yaml/yamlParser.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `5829c10e5c5e002110c34d15f47e9eccbaad9f84fc857c5a5aafe2289c17c26f` |
| `families/yaml/yamlScalars.ts` | etalii.adp.ide.vscode | `src/core/fbl/families/yaml/yamlScalars.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `7871ecfe0c291709f3d934a154fe7ea3ddab3683094e77c78594bb1a31493ffe` |
| `files/fblFiles.ts` | etalii.adp.ide.vscode | `src/core/fbl/files/fblFiles.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `daa67355a3404e07b4837c275f538e3ad19456f467824e891565405232fa8921` |
| `files/memoryFiles.ts` | etalii.adp.ide.vscode | `src/core/fbl/files/memoryFiles.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `a8ce42278af4ff88a84f7246362c9e6d6d8a101aeff93350754d4c9693b1a0a7` |
| `files/nodeFiles.ts` | etalii.adp.ide.vscode | `src/core/fbl/files/nodeFiles.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `a8c06c9b2f4c0ff87975db831bcbd8482cd4e8d60907594a45a804b1c7032c27` |
| `files/paths.ts` | etalii.adp.ide.vscode | `src/core/fbl/files/paths.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `7c1c1f12bd298b5eb90317155010c7bb03a4323e519937911c99da40b39bc33e` |
| `finding.ts` | etalii.adp.ide.vscode | `src/core/fbl/finding.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `0e07e047cb92854ecb62d30d5501a6d6356b1ca1023cce804e1456c4485fc2fe` |
| `history/digest.ts` | etalii.adp.ide.vscode | `src/core/fbl/history/digest.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `72faa9e2b4bca4b5142337990cfa3a921e157da6da4445813b1fae9d304d65d7` |
| `history/editHistory.ts` | etalii.adp.ide.vscode | `src/core/fbl/history/editHistory.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `3ec7fa3db2e96fc7395b57154fb496866c162ebc8cec6053326562271efb26cd` |
| `history/openBody.ts` | etalii.adp.ide.vscode | `src/core/fbl/history/openBody.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `f9fdb41aa306d58fada0bd4e2f8f490c958ddf106a55351bb2d00222740d19d9` |
| `history/splicedFile.ts` | etalii.adp.ide.vscode | `src/core/fbl/history/splicedFile.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `62b3cd980936303f25e8c05bb675f98a10320946141a8ffcf8c96833da43c7c0` |
| `index.ts` | etalii.adp.ide.vscode | `src/core/fbl/index.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `30c462e33c09e4c4c3a28316591b9545e24becb7642a5117aa08677c36ecc60e` |
| `links/ids.ts` | etalii.adp.ide.vscode | `src/core/fbl/links/ids.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `30a532581e2d4f3d8284cc12571e33f27e91a8cbf27a1b7d8b88307b682ceb88` |
| `links/link.ts` | etalii.adp.ide.vscode | `src/core/fbl/links/link.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `5b90533ea9a385039fac9e5b0c2b2f76c2c870487147a6ffc28a714895de02f3` |
| `links/workspace.ts` | etalii.adp.ide.vscode | `src/core/fbl/links/workspace.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `927e5ca3aed93e8b023b846201145e3dee8c6a2327468fad1d36b6238afd2a43` |
| `messages.ts` | etalii.adp.ide.vscode | `src/core/fbl/messages.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `b5dee9467787da0765200303ea2216a06fe239cb692a02b68b44f2faaff093a3` |
| `model.ts` | etalii.adp.ide.vscode | `src/core/fbl/model.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `904acc421054b79ad6d9ad6fa27425723bdf064f518b14120818b3fc0b047015` |
| `planning/editPlanner.ts` | etalii.adp.ide.vscode | `src/core/fbl/planning/editPlanner.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `d1dcdef70dbfdba0f151bddb4999220f5cf469841bdcf71500f95f90ce188e31` |
| `planning/modelChange.ts` | etalii.adp.ide.vscode | `src/core/fbl/planning/modelChange.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `c4db91b5a67481b331122a6d056566415cde149b65d44e62d1ef6d9d1657fcbc` |
| `planning/newText.ts` | etalii.adp.ide.vscode | `src/core/fbl/planning/newText.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `5df6b218c66868fe6fead8dd76a49b1dbab65d575b06a057aecfc3509651e389` |
| `planning/plan.ts` | etalii.adp.ide.vscode | `src/core/fbl/planning/plan.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `19edb88dd28103bbe38dbc98f881d4f42893d073f4b5d29720442c1c2386a076` |
| `plugins/persistencePlugin.ts` | etalii.adp.ide.vscode | `src/core/fbl/plugins/persistencePlugin.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `f53e97fbd9efc7d46909c709df8421d815e341df1a0e313e172ea9c674f51019` |
| `plugins/pluginBody.ts` | etalii.adp.ide.vscode | `src/core/fbl/plugins/pluginBody.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `038f5520b9c72e5e8ba369a0810cb0caf75fbc54273a6c1ac897dfa84617685e` |
| `registration/bodyLocator.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/bodyLocator.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `b3642924957719e8e31d25179d9626fb2bb5194d08dba33050735cfe19629828` |
| `registration/declaredBlockWriter.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/declaredBlockWriter.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `032ed9840816e12c987e49fe729ee51b0725dccda3e43a7550527dc4f4962b6d` |
| `registration/legacySidecar.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/legacySidecar.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `73ef36b08ebbf1262e31f15edfc83e19b22ece8754a980e9815dcbd185a05090` |
| `registration/openRegistration.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/openRegistration.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `7e272c75a72d3faa804d9ed301c31ba53baae7cd9ef243836be0bb61774b0a58` |
| `registration/registrationCreation.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/registrationCreation.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `364eb17f06fbe78f2a8ad6bc9de59501883afb8688a1cce5984130f319b3f6f0` |
| `registration/registrationDocument.ts` | etalii.adp.ide.vscode | `src/core/fbl/registration/registrationDocument.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `804e2b41e2417fde2860fb7b0ffa76924ee7e126e857eab28489609c4ccb432e` |
| `routing/folderReading.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/folderReading.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `6b2f6d47ecba2b5d971789b2d47ac7dac09bceef9f4d5a0b1b3ceffddc8ca876` |
| `routing/folderSubject.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/folderSubject.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `fbc09898e78a6169f6eb8b479db748ebc76b0688388651e343136debe8175465` |
| `routing/glob.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/glob.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `5a66a41f4a4caaa40f711d5a42ab30fa4f3aeec59da01e691f249c37fd9d7c74` |
| `routing/markerEvaluator.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/markerEvaluator.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `167189cd980ed905f4cb74e5c7d9606c76deab2146da0660b3ef04576e913fce` |
| `routing/router.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/router.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `32f849480557a3783e1a1780f4848b9e3c14312279714bc6f1737e4b9a2419d5` |
| `routing/templateWriter.ts` | etalii.adp.ide.vscode | `src/core/fbl/routing/templateWriter.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `4d31b30c9bf82bdf97097b2653bc46c285c7338d4c3914972016a8a0970c1f61` |
| `rules/bodyReading.ts` | etalii.adp.ide.vscode | `src/core/fbl/rules/bodyReading.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `2ea94c015bffa417394f75185b70416091a349ce9bdd57268dac23c6bb69e08b` |
| `rules/familyReader.ts` | etalii.adp.ide.vscode | `src/core/fbl/rules/familyReader.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `19878f8a91811e23c7c40613b6b54aed0142355bd74dd9f081436e37e8115eb8` |
| `rules/selector.ts` | etalii.adp.ide.vscode | `src/core/fbl/rules/selector.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `6564fa2215e9526948d06d287414d4d06f331a4ec7b0d07fa7054c8e29dd5dbc` |
| `rules/treeFamily.ts` | etalii.adp.ide.vscode | `src/core/fbl/rules/treeFamily.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `c4566d7502c2f500dc463a432e16f1e7fe3a59a9bf94db22053828321f29ca02` |
| `rules/typedValue.ts` | etalii.adp.ide.vscode | `src/core/fbl/rules/typedValue.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `d1ac957f162ce640f62a2506088de81432a2b67eead24f23a35ffb3aae3603fc` |
| `span.ts` | etalii.adp.ide.vscode | `src/core/fbl/span.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `c4e5b06841d21d4663034d952b536b5a5d4bf695ae3324ce0c9d52f096eb050d` |
| `splice.ts` | etalii.adp.ide.vscode | `src/core/fbl/splice.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `b4116e6f39aec5a06f2538df1eca40dc76e170b0c14160f243c1fafc053a80b6` |
| `text/bodyText.ts` | etalii.adp.ide.vscode | `src/core/fbl/text/bodyText.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `81f7286f27f48f5e68b2c5edc20ee53a3815df05796da80ff79ae0e41031f117` |
| `text/utf8.ts` | etalii.adp.ide.vscode | `src/core/fbl/text/utf8.ts` | `68a0b9f41ae324b0decf7c632e3e7a5c47cb5ef8` | `2e9079389623f259c9011f9e669e9923ea43217fc4015aff466a8f2ad8db95a4` |
