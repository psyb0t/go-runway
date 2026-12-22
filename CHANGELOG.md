# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.16.0, 2026-12-22

- Changed `JSON200` and `GetJSON200` on `GetV1OrganizationWebappAuditLogsResponse` and `GetV1OrganizationWebappAuditLogsEventIdResponse`. The metadata structs gained the optional field `PreviousContractEnd`. Code that names the old anonymous struct type must change.
- Added the `PreviousContractEnd` field (`json:"Previous contract end"`) to the task response bodies in `client.gen.go`.
- Added the request body variants `PostV1ImageToMeshJSONBody4` and `PostV1TextToMeshJSONBody2`, with `As`, `From` and `Merge` union methods such as `AsPostV1ImageToMeshJSONBody4` and `FromPostV1TextToMeshJSONBody2`. They add the enum types `...GeometryQuality`, `...Model`, `...TextureQuality`, and for image to mesh also `...Orientation`, `...TextureAlignment` and `...ReferenceImagesType`, each with a `Valid` method. The reference image `Uri` is the union `PostV1ImageToMeshJSONBody_4_ReferenceImages_Uri`.
- Added the model constants `PostV1ImageToMeshJSONBody4ModelTripo3dH35`, `PostV1TextToMeshJSONBody2ModelTripo3dH35`, `PostV1OrganizationUsage200JSONResponseBodyModelsTripo3dH35` and `PostV1OrganizationUsage200JSONResponseBodyResultsUsedCreditsModelTripo3dH35`.
- Added the constants `PostV1GenerateMeshJSONBodyInput0TextureQualityExtreme` and `PostV1GenerateMeshJSONBodyInput1TextureQualityExtreme`.
- Added the optional fields `ReferenceAudio` and `ReferenceVideos` to `PostV1TextToVideoJSONBody33`, with the types `PostV1TextToVideoJSONBody33ReferenceAudioType` and `PostV1TextToVideoJSONBody33ReferenceVideosType` (constants `...TypeAudio` and `...TypeVideo`, each with `Valid`) and the `Uri` unions `PostV1TextToVideoJSONBody_33_ReferenceAudio_Uri` and `PostV1TextToVideoJSONBody_33_ReferenceVideos_Uri`.
- Updated the `FaceLimit` doc comments on the mesh request bodies and the `PromptText` doc comments on `PostV1TextToVideoJSONBody33` and the text to speech body: they now describe reference videos and audio, and bracketed delivery cues.

## v0.15.0, 2026-12-19

- Changed `JSON200` and `GetJSON200` on `GetV1OrganizationWebappAuditLogsResponse` and `GetV1OrganizationWebappAuditLogsEventIdResponse`. The metadata structs gained the optional fields `ApprovalsWithdrawn`, `ApprovedAdRevisionID`, `Integration`, `PreviouslySelfApprovalAllowed` and `PreviouslyWhoCouldApprove`. Code that names the old anonymous struct type must change.
- Added the audit log action constants `AdApprovalRuleUpdated`, `AdCreativeApprovedRevisionSuperseded`, `IntegrationLinkConnected` and `IntegrationLinkRemoved` to the `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataAction` and `GetV1OrganizationWebappAuditLogsEventId200JSONResponseBodyAction` enums.
- Added new request body variants with `From` and `Merge` union methods: `PostV1ImageToMeshJSONBody3`, `PostV1ImageToVideoJSONBody34`, `PostV1TextToImageJSONBody31` and `PostV1TextToImageJSONBody32`, `PostV1TextToMusicJSONBody1`, `PostV1TextToSpeechJSONBody8` and `PostV1TextToSpeechJSONBody9`, `PostV1TextToVideoJSONBody33` and `PostV1TextToVideoJSONBody34`, `PostV1VideoToVideoJSONBody20`. Each has its own enum types with `Valid` methods.
- Added the models `seed3d_3_0`, `seedance2_6`, `krea_image_3`, `muse_image_2`, `ace_music_v1`, `fish_drama_3`, `fish_s2_1_pro` and `muse_video_2` as constants on the new request body model enums and on `PostV1OrganizationUsage200JSONResponseBodyResultsUsedCreditsModel`.
- Added the constants `PostV1GenerateMeshJSONBodyInput1ReferenceImagesTypeTop` and `PostV1GenerateMeshJSONBodyInput1ReferenceImagesTypeBottom`.
- Added the price unit constants `GetV1ModelCatalog200JSONResponseBodyModelsEntriesPriceUnitCreditsPerGeneration` and `GetV1ModelCatalog200JSONResponseBodyUngroupedEntriesPriceUnitCreditsPerGeneration`.
- Updated the `DefaultCredits` doc comment in the model catalog price structs: it is the total charge with all pricing options at their defaults.

## v0.14.1, 2026-12-18

- Added the optional field `DynamicRange` to `PostV1ImageToVideoJSONBody31`, `PostV1TextToVideoJSONBody30` and `PostV1VideoToVideoJSONBody18`, with the enum types `PostV1ImageToVideoJSONBody31DynamicRange`, `PostV1TextToVideoJSONBody30DynamicRange` and `PostV1VideoToVideoJSONBody18DynamicRange`. Each has the constants `Hdr` and `Sdr` and a `Valid` method. Only 4K output supports `hdr`.
- Added the ratio constants `Auto4k`, `N21603840`, `N25023336`, `N28802880`, `N33362502`, `N38402160`, `N40962160` and `N44101890` to the `PostV1ImageToVideoJSONBody31Ratio`, `PostV1TextToVideoJSONBody30Ratio` and `PostV1VideoToVideoJSONBody18Ratio` enums. `Valid` accepts them.
- Updated the `Ratio` doc comments on those three request bodies: `auto_1080p` is the default, and keyframes cannot use `3840:2160` or `4096:2160`.

## v0.14.0, 2026-12-16

- Removed the constants `PostV1SoundEffectJSONBody1FormatFlac` and `PostV1VideoToAudioJSONBody0FormatFlac`. The flac output format is gone from those endpoints.
- Changed `PostV1TextToImageJSONBody29.Ratio` from `PostV1TextToImageJSONBody29Ratio` to `*PostV1TextToImageJSONBody29Ratio`. Callers must take its address and check for nil.
- Changed `JSON200` and `GetJSON200` on `GetV1ModelCatalogResponse`: price structs gained `DurationBasis` and `CreditsByAspectRatio` fields. Code that names the old anonymous struct type must change. Added the enum types `GetV1ModelCatalog200JSONResponseBodyModelsEntriesPriceDurationBasis` and the `UngroupedEntries` equivalent.
- Changed `JSON200` and `GetJSON200` on `GetV1OrganizationWebappAuditLogsResponse` and `GetV1OrganizationWebappAuditLogsEventIdResponse`. Added action constants for agent action approved and rejected, and for workflow deleted, published, shared, shared publicly, unshared and unshared publicly.
- Added new request body variants with `As`, `From` and `Merge` union methods: `PostV1ImageToVideoJSONBody32` and `PostV1ImageToVideoJSONBody33`, `PostV1TextToVideoJSONBody31` and `PostV1TextToVideoJSONBody32`, `PostV1VideoToVideoJSONBody19`, `PostV1VideoToAudioJSONBody2`, `PostV1SoundEffectJSONBody3`, `PostV1ImageUpscaleJSONBody1` and `PostV1TextToImageJSONBody30`.
- Added the usage model constants `Kling45`, `MireloSfx21`, `NanoBanana3Layers`, `NanoBanana3Upscale` and `PixverseV7` to `PostV1OrganizationUsage200JSONResponseBodyModels` and the matching `UsedCreditsModel` types.

## v0.13.0, 2026-12-11

- Added `PostV1TextToImageJSONBody29`, a new `PostV1TextToImage` request body variant with `Model`, `OutputCount`, `PromptText`, `Ratio`, `ReferenceImages` and `ThinkingLevel` fields. It comes with the enum types `PostV1TextToImageJSONBody29Model`, `PostV1TextToImageJSONBody29Ratio` and `PostV1TextToImageJSONBody29ThinkingLevel`, and the union methods `FromPostV1TextToImageJSONBody29` and `MergePostV1TextToImageJSONBody29`.
- Changed `JSON200` and `GetJSON200` on `GetV1ModelCatalogResponse`: price structs and their `Rates` entries gained a `Charges` slice with a `Unit` field, for additive charges such as per reference input. Code that names the old anonymous struct type must change.
- Added the enum types `GetV1ModelCatalog200JSONResponseBodyModelsEntriesPriceChargesUnit`, `...PriceRatesChargesUnit` and their `UngroupedEntries` equivalents, each with a `Valid` method.
- Added the `SAFETY.OUTPUT.KNOWN_CHARACTER` reason as `...400JSONResponseBodyReason33` enum types, with `As`, `From` and `Merge` methods on the `_Reason` union, for 400 responses of the audio, image, video, voice, recipe, text to speech, text to music and text to mesh endpoints, for example `PostV1AudioToAudio400JSONResponseBodyReason33`.
- Updated the `Rates` doc comment on the model catalog price: it now mentions audio and quality.
- Raised the minimum Go version to 1.26.12 in `go.mod` and the dev image, to pick up fixes for three `net/http` vulnerabilities reported by govulncheck (GO-2026-7052, GO-2026-7051, GO-2026-7049).

## v0.12.0, 2026-12-10

- Added `CompositionPlan` to `PostV1TextToMusicJSONBody0`, with the `PostV1TextToMusicJSONBody0CompositionPlanChunksContextAdherence` enum (`Low`, `Medium`, `High` constants and a `Valid` method).
- Changed `PostV1TextToMusicJSONBody0.PromptText` from `string` to `*string`, so callers must take its address and check for nil. The text to music doc comments now mention the structured composition plan.
- Changed `JSON200` and `GetJSON200` on `GetV1ModelCatalogResponse`: price structs gained a `Rates` slice with `Audio`, `Credits` and `Resolution` fields, for models whose price depends on output attributes.
- Added audit log action constants `AgentArtifactCommentUpdated`, `AppStudioAppPinned` and `AppStudioAppUnpinned` for `GetV1OrganizationWebappAuditLogs` and `GetV1OrganizationWebappAuditLogsEventId` response bodies.

## v0.11.0, 2026-12-08

- Changed the avatar voice preset: the `PresetId` string type and its named constants (`...Voice0PresetIdAdam`, `...Voice0PresetIdZach` and the rest) are removed from the `Voice0` types of `GetV1Avatars200JSONResponseBodyData0`, `Data1` and `Data2`, `GetV1AvatarsId200JSONResponseBody0` to `Body2`, `PatchV1AvatarsId200JSONResponseBody0` to `Body2` and `PostV1Avatars200JSONResponseBody0` to `Body2`. `PresetId` is now a union over `json.RawMessage`, with new `PresetId0` enum types and constants such as `GetV1Avatars200JSONResponseBodyData0Voice0PresetId0Adam`.
- Changed `GetV1Avatars200JSONResponseBodyData0Voice0` and its `Data1`, `Data2`, `GetV1AvatarsId` variants: they hold a union now, so they are no longer comparable with `==`.
- Changed `PostV1ImageToVideoJSONBody30PromptImage1` and `PostV1ImageToVideoJSONBody31PromptImage1` from `[]interface{}` to a slice of typed structs with a `Position` enum (`first`, `last`) and `Valid` methods. This changes `FromPostV1ImageToVideoJSONBody30PromptImage1`, `MergePostV1ImageToVideoJSONBody30PromptImage1` and the `31` equivalents.
- Added an `AdSyncBatchID` field (`json:"Ad sync batch ID"`) to the task response bodies in `client.gen.go`.
- Changed the `PromptText` doc comment: it now describes only the tracks to extract for stem separation.

## v0.10.0, 2026-12-07

- Added audio to audio: `PostV1AudioToAudio` and `PostV1AudioToAudioWithBody` on `ClientInterface`, with matching `PostV1AudioToAudioWithResponse` and `PostV1AudioToAudioWithBodyWithResponse` on `ClientWithResponsesInterface`. Request builders are `NewPostV1AudioToAudioRequest` and `NewPostV1AudioToAudioRequestWithBody`, and the response parser is `ParsePostV1AudioToAudioResponse`.
- Added interface methods mean any custom implementation of `ClientInterface` or `ClientWithResponsesInterface` must add them.
- Changed `GetV1ModelCatalog`, `GetV1ModelCatalogWithResponse` and `NewGetV1ModelCatalogRequest`: they now take a `*GetV1ModelCatalogParams` argument. Pass `nil` for the old behavior. The new struct has `IncludeSchema`, `IncludePrice` and `Endpoint` query fields.
- Changed `JSON200` and `GetJSON200` on `GetV1ModelCatalogResponse`: catalog entries gained price fields with unit and quantity rounding enums, for example `GetV1ModelCatalog200JSONResponseBodyModelsEntriesPriceUnit`.
- Removed the `Ads` field from `GetV1TasksId200JSONResponseBody5`, along with `GetV1TasksId200JSONResponseBody5AdsMediaType` and its `Image` and `Video` constants.
- Added the `AppStudioConnectorRunOpened` audit log action to `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataAction` and `GetV1OrganizationWebappAuditLogsEventId200JSONResponseBodyAction`, which changes `JSON200` and `GetJSON200` on both audit log responses.
- Added `Reason32` variants with `From` and `Merge` methods to the `Reason` union on the `JSON400` bodies of the generation endpoints, for example `PostV1TextToImage400JSONResponseBody_Reason`.
- Added `FromPostV1TextToVideoJSONBody29`, `FromPostV1TextToVideoJSONBody30`, `FromPostV1ImageToVideoJSONBody30`, `FromPostV1ImageToVideoJSONBody31`, `FromPostV1VideoToVideoJSONBody17`, `FromPostV1VideoToVideoJSONBody18`, `FromPostV1TextToSpeechJSONBody7` and `FromPostV1VideoToAudioJSONBody1`, plus the matching `Merge` methods, for new request body variants.

## v0.9.0, 2026-12-03

- Added mesh generation: `PostV1GenerateMesh`, `PostV1ImageToMesh` and `PostV1TextToMesh` on `ClientInterface`, each with a `WithBody` variant and a matching `WithResponse` method on `ClientWithResponsesInterface`. Request builders are `NewPostV1GenerateMeshRequest`, `NewPostV1ImageToMeshRequest` and `NewPostV1TextToMeshRequest`.
- Added `GetV1ModelCatalog` and `GetV1ModelCatalogWithResponse` for `GET /v1/model_catalog`, plus `NewGetV1ModelCatalogRequest`.
- Added interface methods mean any custom implementation of `ClientInterface` or `ClientWithResponsesInterface` must add them.
- Removed `PostV1OrganizationUsage200JSONResponseBodyModelsElevenScribeV2` and `PostV1OrganizationUsage200JSONResponseBodyResultsUsedCreditsModelElevenScribeV2`.
- Changed the `JSON200` field and `GetJSON200` method on `GetV1OrganizationWebappAuditLogsResponse` and `GetV1OrganizationWebappAuditLogsEventIdResponse`: the audit log `Metadata` struct has new fields, for example `AdRevisionID`, `ContractStart` and `ContractEnd`.
- Changed `JSON400` and `GetJSON400` on the responses for `PostV1CharacterPerformance`, `PostV1ImageToVector`, `PostV1ImageToVideo`, `PostV1ImageUpscale`, `PostV1SoundEffect` and the `PostV1Recipes*` endpoints. The `Reason` union gained `Reason30` and `Reason31` variants with `From` and `Merge` methods.
- Changed the `Input` field on `PostV1GenerateVideoJSONBody` and `PostV1GenerateVideoJSONRequestBody`.

## v0.8.0, 2026-11-23

- Open-ended JSON values in generated types are now `json.RawMessage` instead of `interface{}`. Callers decode the raw bytes themselves.
- Changed `Issues` on `PostV1GenerateAudio400JSONResponseBody1`, `PostV1GenerateImage400JSONResponseBody1` and `PostV1GenerateVideo400JSONResponseBody1` from `*[]map[string]interface{}` to `*[]map[string]json.RawMessage`.
- Changed `AdditionalProperties` on each `Post*400JSONResponseBody_Issues_Item` type, for example `PostV1ImageToVideo400JSONResponseBody_Issues_Item`, to `map[string]json.RawMessage`.
- Changed `Get` and `Set` on those issue item types: `Get` now returns `json.RawMessage` and `Set` takes a `json.RawMessage` value.
- Changed `Transcript` tool call `Arguments` and the `GetV1AvatarConversationsId200JSONResponseBody0TranscriptToolResultsResult0` type (and the `Body1` and `Body2` variants) to `map[string]json.RawMessage`.
- `scripts/fix-spec.sh` now maps empty `additionalProperties` schemas to `json.RawMessage` to clear 23 semgrep findings. The wire format is unchanged.

## v0.7.0, 2026-11-21

- Breaking: about 25 request methods on `Client` and `ClientWithResponses` now take a `*PostV1...Params` argument after the context, for the new optional `X-Runway-Tags` header. Examples: `PostV1TextToImage`, `PostV1TextToImageWithBody`, `PostV1TextToImageWithResponse`, `PostV1TextToImageWithBodyWithResponse`, `PostV1GenerateVideo`, `PostV1VoiceDubbing`. Pass `nil` to keep the old behavior.
- The same signature change applies to the matching `ClientInterface` methods, so custom implementations must be updated.
- Added `GetV1OrganizationWebappMembers` on `ClientInterface`, `Client`, and `ClientWithResponses` (`GetV1OrganizationWebappMembersWithResponse`).
- Several 400 response `Reason` union types changed: the `...Reason23` helper methods, for example `FromPostV1ImageToVideo400JSONResponseBodyReason23`, changed their parameter types, and new `...Reason29` variants were added. `PostV1ImageToVideoJSONBody` gained `FromPostV1ImageToVideoJSONBody29` and `MergePostV1ImageToVideoJSONBody29`.
- Many generated request and response types in `types.gen.go` changed to follow the updated Runway spec.
- Updated `client_test.go` and the example in `.agents/skills/go-runway/SKILL.md` to pass the new `nil` params argument.

## v0.6.0, 2026-11-20

- Added Gemini 3.8 text-to-speech variants: `PostV1TextToSpeechJSONBody2` with `PostV1TextToSpeechJSONBody2ModelGemini38FlashTts` and `PostV1TextToSpeechJSONBody3` with `PostV1TextToSpeechJSONBody3ModelGemini38FlashLiteTts`. Both take `Turns` and `VoiceIds`, and `PostV1TextToSpeechJSONBody2` also takes `LanguageCode`.
- Changed `PostV1TextToSpeechJSONBody2` and `PostV1TextToSpeechJSONBody3`: they now describe the Gemini variants, so `PromptText`, `Voice` and the ElevenLabs fields (`ApplyTextNormalization`, `Seed`, `SimilarityBoost`, `Speed`, `Stability`, `Style`, `UseSpeakerBoost`) are removed from them, along with the `Voice0`, `Voice1`, preset and normalization types and constants under those names.
- The ElevenLabs variants moved to `PostV1TextToSpeechJSONBody4` (`ModelElevenMultilingualV2`) and `PostV1TextToSpeechJSONBody5` (`ModelElevenV3`), with the same voice, preset and normalization types renamed to match. `PostV1TextToSpeechJSONBody` gains `AsPostV1TextToSpeechJSONBody4`, `AsPostV1TextToSpeechJSONBody5` and the matching `From` and `Merge` methods. `PostV1TextToSpeechJSONBody_2_Voice` and `_3_Voice` become `_4_Voice` and `_5_Voice`.
- Added `PostV1VideoToVideoJSONBody11.Duration`, `PromptImage` and `ReferenceVideos`, new ratio constants such as `PostV1VideoToVideoJSONBody11RatioN19201080`, and the `PostV1VideoToVideoJSONBody11PromptImage0` type.
- Added `GetV1OrganizationWebappUsage200JSONResponseBodyDataOutputType` and `GetV1OrganizationWebappUsage200JSONResponseBodyDataStatus` enum types with constants. The `JSON200` field and `GetJSON200` method of `GetV1OrganizationWebappUsageResponse` change type to use them.
- Changed the `JSON200` field and `GetJSON200` method of `GetV1OrganizationWebappAuditLogsResponse` and `GetV1OrganizationWebappAuditLogsEventIdResponse`: the metadata struct has new fields, so the anonymous struct type differs.
- Added usage model constants `PostV1OrganizationUsage200JSONResponseBodyModelsGemini38FlashTts` and `...Gemini38FlashLiteTts`, with matching used-credits model constants.

## v0.5.0, 2026-11-12

- Added request union variants with `As`, `From` and `Merge` methods: `PostV1TextToImageJSONBody24`, `PostV1TextToVideoJSONBody26` and `27`, `PostV1ImageToVideoJSONBody27` and `28`, and `PostV1VideoToVideoJSONBody14` and `15`. New models include `PostV1TextToImageJSONBody23ModelSeedream5ProLayers`, `PostV1TextToImageJSONBody24ModelGemini25Flash`, `PostV1ImageToVideoJSONBody27ModelHailuo3Highspeed` and `PostV1ImageToVideoJSONBody28ModelHailuo3Lite`.
- Added a custom voice variant for text-to-speech: `PostV1TextToSpeechJSONBody1Voice1`, `PostV1TextToSpeechJSONBody2Voice1` and `PostV1TextToSpeechJSONBody3Voice1`, each with `PostV1TextToSpeechJSONBody1Voice1TypeCustom` style constants and `From` and `Merge` methods on the voice types.
- Added `GetV1TasksId200JSONResponseBody5.Layers`, new ratio constants such as `PostV1ImageToVideoJSONBody22RatioN38403840`, and Hailuo 3 and Seedream layers usage model constants under `PostV1OrganizationUsage200JSONResponseBodyModels`.
- Changed `PostV1TextToImageJSONBody23`: `PromptText` is now `*string` instead of `string`, `ReferenceImages` is now a slice instead of a pointer to a slice and its items lose `Tag`, and `Ratio`, its `PostV1TextToImageJSONBody23Ratio` type and `PostV1TextToImageJSONBody23ModelGemini25Flash` are removed. The struct is no longer comparable. The Gemini model moves to `PostV1TextToImageJSONBody24`.
- Error reason enums were renumbered in the 400 response bodies of endpoints such as `PostV1ImageToVideo`, `PostV1ImageUpscale` and `PostV1CharacterPerformance`. `...Reason26INTERNAL` and `...Reason27UNKNOWN` are removed. The values are now `...Reason26INTERNALRESOURCES`, `...Reason27INTERNAL` and a new `...Reason28UNKNOWN`.
- The text-to-speech endpoint docs now say ElevenLabs models accept preset or custom voices and Seed Audio accepts a reference audio clip.
- Raised the minimum Go version to 1.26.11 in `go.mod`, which fixes GO-2026-6859, a `net/http` crash in the 1.26.10 standard library. The development image uses the same toolchain.

## v0.4.0, 2026-11-07

- Added the image-to-vector endpoint: `Client.PostV1ImageToVector`, `Client.PostV1ImageToVectorWithBody`, `ClientWithResponses.PostV1ImageToVectorWithResponse`, `ClientWithResponses.PostV1ImageToVectorWithBodyWithResponse`, `NewPostV1ImageToVectorRequest`, `NewPostV1ImageToVectorRequestWithBody` and `ParsePostV1ImageToVectorResponse`. The request body is `PostV1ImageToVectorJSONBody0` with model `PostV1ImageToVectorJSONBody0ModelIdeogramVector`.
- Added the text-to-music endpoint: `Client.PostV1TextToMusic`, `Client.PostV1TextToMusicWithBody`, `ClientWithResponses.PostV1TextToMusicWithResponse`, `ClientWithResponses.PostV1TextToMusicWithBodyWithResponse`, `NewPostV1TextToMusicRequest`, `NewPostV1TextToMusicRequestWithBody` and `ParsePostV1TextToMusicResponse`. It uses model `PostV1TextToMusicJSONBody0ModelElevenMusicV25`, and `PostV1GenerateAudioJSONBodyInputTypeMusic` is added.
- The four new client methods for each endpoint are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added request union variants with `As`, `From` and `Merge` methods: `PostV1TextToImageJSONBody21`, `22` and `23`, `PostV1TextToVideoJSONBody24` and `25`, `PostV1ImageToVideoJSONBody25` and `26`, and `PostV1VideoToVideoJSONBody12` and `13`. New model constants include `PostV1TextToImageJSONBody21ModelGptImage26Sunburst`, `PostV1TextToImageJSONBody22ModelGptImage26Flare`, `PostV1TextToImageJSONBody23ModelGemini25Flash`, `PostV1ImageToVideoJSONBody25ModelGeminiOmniFlash12` and `PostV1TextToVideoJSONBody25ModelKling4Flash`.
- Removed `PostV1TextToImageJSONBody20ModelGemini25Flash` and the `PostV1TextToImageJSONBody20RatioN...` constants. `PostV1TextToImageJSONBody20.Ratio` is now `*PostV1TextToImageJSONBody20Ratio` instead of `PostV1TextToImageJSONBody20Ratio`, and the `Tag` field is removed from the `PostV1TextToImageJSONBody20.ReferenceImages` items. Model `Gemini25Flash` moves to `PostV1TextToImageJSONBody23`.
- Added audit log action constants such as `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataActionAppStudioAppCreated` and `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataActionAdStatusChanged`, with matching constants for the single-event endpoint. Audit log metadata now has new fields such as `AdLevel` and `PlatformObjectID`.
- Changed the `JSON200` and `GetJSON200` result structs of `GetV1OrganizationWebappAuditLogsResponse`, `GetV1OrganizationWebappAuditLogsEventIdResponse` and `GetV1OrganizationWebappUsageResponse`, so code that names their fields or types must be checked. The usage response adds `GetV1OrganizationWebappUsage200JSONResponseBodyDataUnit`.

## v0.3.2, 2026-10-28

- Added an optional `Bitrate` field, a pointer to a new string enum type, to the video request bodies. It takes `high` or `standard`, with `Valid` methods on each enum type.
- Image-to-video: `PostV1ImageToVideoJSONBody13.Bitrate`, `PostV1ImageToVideoJSONBody14.Bitrate` and `PostV1ImageToVideoJSONBody15.Bitrate`, with types `PostV1ImageToVideoJSONBody13Bitrate`, `...14Bitrate` and `...15Bitrate` and constants such as `PostV1ImageToVideoJSONBody13BitrateHigh` and `PostV1ImageToVideoJSONBody13BitrateStandard`.
- Text-to-video: `PostV1TextToVideoJSONBody12.Bitrate`, `PostV1TextToVideoJSONBody13.Bitrate` and `PostV1TextToVideoJSONBody14.Bitrate`, with matching `...Bitrate` types and `...BitrateHigh` and `...BitrateStandard` constants.
- Video-to-video: `PostV1VideoToVideoJSONBody5.Bitrate`, `PostV1VideoToVideoJSONBody6.Bitrate` and `PostV1VideoToVideoJSONBody7.Bitrate`, with matching `...Bitrate` types and `...BitrateHigh` and `...BitrateStandard` constants.

## v0.3.1, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.0, 2026-10-27

- Added the video-to-audio endpoint: `Client.PostV1VideoToAudio`, `Client.PostV1VideoToAudioWithBody`, `ClientWithResponses.PostV1VideoToAudioWithResponse`, `ClientWithResponses.PostV1VideoToAudioWithBodyWithResponse`, `NewPostV1VideoToAudioRequest`, `NewPostV1VideoToAudioRequestWithBody` and `ParsePostV1VideoToAudioResponse`. The four client methods are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added request union variants with `As`, `From` and `Merge` methods: `PostV1TextToImageJSONBody19`, `PostV1TextToImageJSONBody20`, `PostV1TextToVideoJSONBody23`, `PostV1VideoToVideoJSONBody11`, `PostV1ImageToVideoJSONBody24` (with `PostV1ImageToVideoJSONBody24ModelKling4`) and `PostV1SoundEffectJSONBody2`.
- Added `PostV1SoundEffectJSONBody1.Format`. `PostV1SoundEffectJSONBody1.Duration` is now `float64` instead of `*float64`, and `PostV1SoundEffectJSONBody1.Loop` and `PostV1SoundEffectJSONBody1ModelElevenTextToSoundV2` are removed.
- Removed `PostV1TextToImageJSONBody18.ReferenceImages`, `PostV1TextToImageJSONBody18ModelGemini25Flash`, the `PostV1TextToImageJSONBody18RatioN...` constants and the `ReferenceImages` URI types.
- `PostV1ImageToVideoJSONBody5PromptImage1`, `PostV1ImageToVideoJSONBody18PromptImage1` and `PostV1ImageToVideoJSONBody20PromptImage1` are now `[]interface{}`. The `Position` and `Uri` types and constants for these bodies are removed.
- The `Routing.ResolvedInput` fields `AspectRatio` and `Resolution` in the `PostV1GenerateImage200JSONResponseBody` types changed from `*string` to `string` in some variants.
- Added audit log action constants such as `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataActionAdPublishBatchQueued` and usage model constants such as `PostV1OrganizationUsage200JSONResponseBodyModelsKling4`.
- Changed the `GetJSON200` result struct of `GetV1OrganizationWebappAuditLogsEventIdResponse`, so code that names its fields or type must be checked.

## v0.2.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.

## v0.2.0, 2026-10-22

- Regenerated from the current Runway OpenAPI spec. The text-to-image request union gained two variants: `PostV1TextToImageJSONBody17` and `PostV1TextToImageJSONBody18`, with `AsPostV1TextToImageJSONBody17`, `FromPostV1TextToImageJSONBody17`, `MergePostV1TextToImageJSONBody17` and the matching `...18` methods on `PostV1TextToImageJSONBody`.
- The numbered text-to-image body types shifted. Per-model fields and enums moved between `PostV1TextToImageJSONBody9` to `PostV1TextToImageJSONBody16`, so code that names these types or constants must be updated. For example `PostV1TextToImageJSONBody11` lost `OutputFormat` and `Seed` and gained `Background`, `Quality` and `OutputCount`, and `PostV1TextToImageJSONBody15` lost `ThinkingLevel` and gained `MaskUri`, `PreciseEdit` and `Quality`.
- Several text-to-image fields changed type: `PostV1TextToImageJSONBody12.Ratio` is now `PostV1TextToImageJSONBody12Ratio` instead of a pointer, and `PostV1TextToImageJSONBody15.Ratio` is now a pointer.
- Added text-to-image model constants including `PostV1TextToImageJSONBody10ModelGptImage25Flare`, `PostV1TextToImageJSONBody12ModelBriaFibo15`, `PostV1TextToImageJSONBody13ModelBriaFiboEdit15`, `PostV1TextToImageJSONBody14ModelIdeogram40`, `PostV1TextToImageJSONBody15ModelIdeogram45` and `PostV1TextToImageJSONBody16ModelSeedream5Flash`, plus many new aspect ratio constants.
- Image-to-video: `PostV1ImageToVideoJSONBody8.PromptText` is now a required `string` instead of `*string`. `PostV1ImageToVideoJSONBody22` gained `OutputFormat` with `PostV1ImageToVideoJSONBody22OutputFormatMp4` and `PostV1ImageToVideoJSONBody22OutputFormatMov`.
- `GetV1OrganizationWebappAuditLogsEventIdResponse.JSON200` and `GetJSON200` return a changed anonymous struct type, so code that depends on its exact shape must change.
- Added audit log action constants such as `GetV1OrganizationWebappAuditLogs200JSONResponseBodyDataActionAdCreativeArchived`, `...ActionOnboardingBonusGranted` and `...ActionUserGroupVisibilityUpdated`, with matching `GetV1OrganizationWebappAuditLogsEventId200JSONResponseBodyAction...` constants.
- Added organization usage model constants `PostV1OrganizationUsage200JSONResponseBodyModelsGeminiImage31FlashLite` and `PostV1OrganizationUsage200JSONResponseBodyModelsSeedream5Flash`, with matching `ResultsUsedCreditsModel` constants.
- The dev image now uses Go 1.26.10 and `ca-certificates` 20261020-r0, which fixes the `crypto/x509` vulnerability GO-2026-6809 that `make sec` reported.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The skill's frontmatter is valid YAML again; an unquoted colon in the description stopped it from parsing.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `runway`, a REST client generated with oapi-codegen from Runway's OpenAPI document (RunwayML API, spec version 2024-11-06, OpenAPI 3.1.0, from docs.dev.runwayml.com). It covers all 49 paths: image, video and audio generation, upscaling, voices, avatars, realtime sessions, recipes, workflows, routers, documents, uploads, tasks and organization usage.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, drops its unmappable inline discriminators and the per-operation `X-Runway-Version` header parameter, and regenerates the client into `types.gen.go` and `client.gen.go`. The spec is not committed.
- Added the `go-runway` agent skill. Install it with `claude plugin install go-runway@psyb0t` (Claude Code), `codex plugin add go-runway@psyb0t` (Codex) or `openclaw skills install @psyb0t/go-runway` (ClawHub).
