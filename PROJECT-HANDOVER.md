# Nova Tag — Project Handover

**Repository:** https://github.com/cudesabre/nova-tag

> **Important:** This public repository currently contains only its initial README and this handover document. The application source has NOT yet been transferred. The private development repository remains the source of truth until a complete privacy/content audit is finished and a sanitized source snapshot is ready. Do not copy the private repository wholesale or import its Git history.

## 1. Project purpose

Nova Tag is a music-library tagging and album-finalization application built on the Apit codebase. It aims to provide a dependable alternative to manual MusicBrainz Picard workflows, combining Apple Music edition data, structured artist-credit information, and existing file metadata.

The intended application has two entry points sharing one processing engine and one persistent approval/completion store:

- Standalone desktop use: launch the GUI, choose an album folder, inspect the edition match, and process the album.
- Lidarr custom-script use: Lidarr invokes the same engine after an album import.

Windows 11 is the primary current validation platform. Linux and Docker are future goals, not currently validated deliverables.

## 2. Public repository and privacy status

- The public repository is separate from the existing private development repository.
- The first source audit pass identified a real local staging path in the private README. It will be replaced with a generic example in the public snapshot; the private README will not be modified for this transfer.
- The known run report `NovaTagger-after-latest-run.txt` contains private music-library diagnostics and is explicitly excluded.
- The upstream `wschott/apit` repository currently has no LICENSE/COPYING/NOTICE file and GitHub reports no declared repository licence. The private project metadata also declares no licence. Because this project contains code derived from Apit, this is a publication gate: do not redistribute upstream-derived source publicly until the rights to do so are clarified (for example, written permission from the upstream copyright holder or other appropriate legal clearance).
- No application source, diagnostic reports, audio, artwork cache, runtime state, local configuration, or private Git history has been copied here.
- The source transfer is deliberately held until a thorough privacy audit is complete.
- The private repository must remain private and unchanged by the public transfer.

Never publish:
- User-specific Windows paths, usernames, machine names, music-library folder names, or other local environment details.
- Audio, artwork, logs, diagnostic exports, or reports containing real library data.
- Runtime databases, caches, downloaded dependencies, virtual environments, generated files, or local application data.
- Environment files, API keys, access tokens, credentials, private URLs, or secrets.
- Personal email addresses or other personal data in Git author metadata or documentation.
- Private commit history, branches, pull requests, or private-only artifacts.

Review filenames AND file contents: source, tests, fixtures, comments, docs, config, dependency files, lockfiles, scripts, and Git metadata. Use generic paths and synthetic examples in public documentation. Publish only a reviewed source snapshot with fresh Git history. Do not mirror the private repository's history.

## 3. Critical blocker: metadata output remains incorrect

**Status: BLOCKING — previous repair work has not resolved the real-file failures.**

A recent real Windows run against a 12-track Apple Music album reported that metadata was verified and finalization completed. A separate ExifTool inspection contradicted that success message. The application must not report success until independent inspection proves that the saved files are correct.

The latest inspection report showed:
- Featured track titles were missing the featured-artist suffix in the standard TITLE tag.
- Standard ARTIST contained only the lead act, while guest names appeared in a custom ARTISTS field rather than the expected standard ARTIST multi-value representation.
- GENRE appeared as a semicolon-joined value rather than reliably stored as individual values.
- The main YEAR tag was missing.
- Duplicate OriginalDate/ORIGINALDATE fields remained.
- Embedded unsynchronized lyrics remained on some tracks despite the cleanup requirement.
- Embedded artwork existed, but its correctness against the selected Apple Music artwork still needs explicit verification.

The log's success message is therefore not trustworthy evidence. Reproduce the discrepancies on controlled files and trace each value through source selection, the domain model, action planning, serialization, and final on-disk bytes.

### Independent verification approach

Integrate ExifTool as an independent post-write verifier. Invoke it as a separate process after the audio file is closed. Prefer structured JSON output, including duplicate instances and all values, and compare it with the expected metadata plan.

ExifTool should not be assumed to prove every MP4 atom-layout requirement. Retain or improve direct MP4 atom inspection for atom counts, multi-value data entries, binary payloads, and other low-level requirements. Use independent checks where appropriate:
1. ExifTool for independently reported values and duplicate fields.
2. Raw MP4 atom inspection for exact atom structure and serialized values.
3. FFprobe or equivalent for media/container properties.
4. Full reopen/decode checks for artwork and other binary media.

An in-memory writer state, same-library read-back, or success log alone is not sufficient.

## 4. Required metadata policy

These are project requirements.

### Titles and artist credits
- Preserve the full intended track title, including featured-artist text where appropriate.
- ARTIST represents the intended combined display credit using the correct ordered multi-value representation.
- ARTISTS contains individual track-artist identities.
- ALBUMARTIST represents the combined album-artist display credit.
- ALBUMARTISTS contains individual album-artist identities only.
- Use structured artist identities/credits when available. Never infer separate artists by splitting punctuation.
- Chase & Status is one artist identity. Do not split on ampersands, commas, slashes, or text such as feat.
- Producer/composer credits must not be silently mixed into ARTISTS.

### Genres and dates
- Store each genre as its own individual value, not one semicolon-separated combined value.
- Populate YEAR with the four-digit original release year when known.
- Preserve ORIGINALDATE and ORIGINALYEAR.
- Prefer original release date/year over the selected Apple Music edition date. Use the selected edition date only as a fallback when original-release information is absent.
- Normalize managed fields so duplicate/case-variant freeform tags do not accumulate.

### Other metadata and lyrics
- Preserve and verify explicitness/advisory metadata.
- Remove embedded unsynchronized lyrics by default.
- Preserve synchronized lyrics and external .lrc sidecars.
- Do not add placeholder lyric text to instrumental tracks.
- Verify embedded artwork against the selected artwork source when artwork is part of the operation.

## 5. Milestones and acceptance criteria

Milestones are ordered by dependency and risk. Estimates are rough engineering effort, not calendar deadlines. Re-estimate after inspecting the current source and reproducing failures. Completion requires evidence, not merely a code merge or passing unit tests.

### Milestone 1 — Privacy audit and clean public source transfer
**Status: NOT STARTED; blocks public source import. Estimate: 3–6 hours.**

- Review the complete source tree and every candidate file for personal information, secrets, local paths, private diagnostic data, and generated/runtime artifacts.
- Resolve the upstream Apit licensing/redistribution question before publishing any upstream-derived source.
- Review text, fixtures, comments, documentation, configuration, dependency files, and relevant Git metadata.
- Exclude private run reports and all user-specific media/library data.
- Create a sanitized source snapshot and publish it with fresh Git history.
- Keep the private repository unchanged and private.
- Search the resulting public tree again for sensitive strings.

**Acceptance:** Only reviewed project source and sanitized project documentation are public; no private history or personal diagnostic material is present; and redistribution rights for upstream-derived code have been clarified before source publication.

### Milestone 2 — Reproduce and trace metadata serialization failures
**Status: CRITICAL / BLOCKING. Estimate: 4–8 hours.**

- Create controlled fixtures reproducing missing featured-title text, incorrect ARTIST serialization, joined genres, missing YEAR, duplicate original-date fields, and surviving unsynchronized lyrics.
- Trace each value from source metadata through the domain model, action plan, writer, and final on-disk bytes.
- Determine whether each failure originates in selection, transformation, serialization, tag mapping, verification, or operation ordering.
- Compare Mutagen behavior, ExifTool interpretation, and raw MP4 atom layout.
- Avoid speculative broad rewrites before the failure path is established.

**Acceptance:** Every observed failure has a demonstrated root cause and a regression test that fails on the broken behavior.

### Milestone 3 — Independent verifier and honest result reporting
**Status: REQUIRED / NOT YET VALIDATED. Estimate: 4–7 hours.**

- Add ExifTool discovery/configuration and safe subprocess invocation.
- Parse structured output robustly, including multiple values and duplicate tags.
- Compare actual saved values with the expected metadata plan.
- Combine ExifTool checks with raw MP4 atom inspection and media/artwork validation where required.
- Run verification after writers close files and flush changes.
- Any mismatch must stop finalization before renaming and before marking the album complete.
- Report exact field failures; never print overall success when a required field is wrong.

**Acceptance:** Deliberately corrupted or incomplete output is detected and causes a clear failure. Correct output passes independent verification.

### Milestone 4 — Repair metadata selection and serialization
**Status: BLOCKED BY MILESTONES 2–3. Estimate: 4–10 hours.**

- Correct full featured-title selection and preservation.
- Correct ARTIST and ARTISTS multi-value mapping for MP4 and MP3.
- Correct ALBUMARTIST and ALBUMARTISTS mapping.
- Store individual genre values using the required container-specific representation.
- Populate YEAR correctly and preserve original date/year fields without duplicates.
- Verify explicitness/advisory, track/disc numbers, copyright, MusicBrainz IDs, and other managed fields.
- Confirm FLAC-to-ALAC conversion preserves required source metadata before source files are deleted.

**Acceptance:** Independent inspection of real saved files shows every required field and value exactly as expected across supported formats.

### Milestone 5 — Unsynchronized lyrics cleanup
**Status: PREVIOUS IMPLEMENTATION FAILED REAL-FILE VALIDATION. Estimate: 2–4 hours.**

- Trace every MP4 and MP3 representation of embedded unsynchronized lyrics, including standard and freeform/custom fields.
- Remove unsynchronized lyrics by default.
- Preserve synchronized MP3 lyrics and external .lrc files.
- Independently inspect files after writing.

**Acceptance:** Fixtures containing lyrics in each supported representation are cleaned correctly while synchronized lyrics and sidecars remain intact.

### Milestone 6 — Animated Apple Music artwork
**Status: FAILING REAL WINDOWS VALIDATION. Estimate: 4–8 hours.**

- Preserve the original Apple motion-video stream untouched as a cached master.
- Navidrome cannot use that Apple MP4 motion-video master directly as animated cover art; the intended album-sidecar output is animated WebP.
- The current run reports: "The generated cover did not validate as an animated image."
- Diagnose the actual WebP validation failure; do not assume the previous timeout explanation is still the cause.
- Fully decode the generated WebP and verify animation, frame count, dimensions, duration, frame timing, and source correspondence.
- Do not impose arbitrary duration, resolution, frame-rate, or frame-count caps without explicit product approval.
- Never overwrite an existing user artwork file.
- If WebP generation fails, retain the cached original master and static artwork fallback; do not claim animated artwork was created.

**Acceptance:** A real Apple motion-artwork sample produces a valid animated WebP sidecar that fully decodes and displays correctly in Navidrome. Failure must be clearly reported and must not falsely mark animation as successful.

### Milestone 7 — Regression and end-to-end testing
**Status: INCOMPLETE FOR OBSERVED REAL-WORLD FAILURES. Estimate: 4–8 hours.**

- Add realistic integration tests using actual media containers, not only mocked in-memory tag objects.
- Cover multi-value MP4 atoms, duplicate atoms, freeform tags, binary tags, artwork, lyrics, and original-date preservation.
- Test MP3 and MP4 separately; do not claim identical verification strength where implementation differs.
- Test conversion/failure ordering, including ensuring source files are not deleted before conversion output has been validated.
- Ensure failed metadata verification prevents rename and completion-state updates.
- Keep lint, formatting, type checks, and test quality standards enabled. Do not weaken or disable checks to obtain a green build.

**Acceptance:** Automated checks pass, and regression tests demonstrate detection of the failures already observed on real files.

### Milestone 8 — Windows application and Lidarr validation
**Status: PARTIALLY IMPLEMENTED; real validation pending. Estimate: 3–6 hours.**

- Validate standalone launcher and GUI on Windows.
- Validate edition auto-selection and manual selection only when the match is ambiguous.
- Validate shared approval/completion state between standalone and Lidarr entry points.
- Validate Lidarr Test and AlbumDownload events under the actual service account and permissions.
- Validate multi-disc album handling and imported-track folder assumptions.
- Confirm Lidarr's library/database view remains consistent after metadata edits and renames.
- Confirm the application never reports completion after a required verification failure.

**Acceptance:** A controlled album passes from inspection through finalization in both entry points, with independently verified on-disk output and correct application state.

### Milestone 9 — Documentation, release readiness, and portability
**Status: PARTIAL / NOT RELEASE-READY. Estimate: 4–8 hours.**

- Update user documentation and troubleshooting material to match verified behavior only.
- Document limitations, dependency setup, standalone use, Lidarr configuration, and failure recovery.
- Keep examples generic and privacy-safe.
- Review licensing and attribution for dependencies and external implementation references.
- Plan Linux and Docker support after Windows behavior is stable; test platform-specific paths, process handling, permissions, and media dependencies.
- Prepare release notes and a reproducible installation path.

**Acceptance:** Documentation matches the tested release, installation is reproducible, and platform support claims are backed by tests.

## 6. Architecture context

The existing private source has included these components (names and implementation may change after the audited source transfer):

- src/apit/commands/review.py — album inspection/finalization orchestration.
- src/apit/file_types/mp4/ — MP4 tag serialization and raw atom inspection.
- src/apit/file_types/mp3/ — MP3 tag serialization.
- src/apit/store/data_parser.py — Apple Music response parsing.
- src/apit/store/album_search.py — album/edition discovery and matching.
- src/apit/store/musicbrainz.py — structured artist credits and MusicBrainz enrichment/cache.
- src/apit/store/audio_conversion.py — FLAC-to-ALAC conversion and validation.
- src/apit/store/motion_artwork.py — Apple motion artwork retrieval, caching, and WebP sidecar generation.
- src/apit/store/processing_state.py — persistent approvals/completion state.
- src/apit/gui.py — standalone desktop interface.
- src/apit/lidarr_integration.py — Lidarr custom-script adapter.
- tests/ — unit and integration tests.

Inspect the actual source after transfer. Do not assume this file list or behavior remains exact if the source changes.

## 7. Previously implemented work — not proof of correctness

The private development history includes work on:
- Apple Music edition matching using album/artist, track count, positions, titles, and durations.
- Manual Apple Music URL fallback when catalogue search cannot distinguish editions.
- Structured MusicBrainz artist-credit lookup and cached credits.
- MP4 raw atom inspection and multi-value serialization checks.
- Original release date/year preservation across FLAC-to-ALAC conversion.
- Unsynchronized lyrics cleanup.
- MP3 and MP4 metadata writers/verifiers.
- FLAC-to-ALAC conversion with artwork preservation and source deletion only after conversion output validation.
- Standalone Tkinter GUI and Lidarr custom-script entry point.
- Shared SQLite approval/completion state.
- Apple motion artwork retrieval, cached MP4 master, and animated WebP sidecar generation.
- Troubleshooting documentation and CI quality checks.

Some implementations have failed the latest real-file validation. Treat them as attempts to investigate, not completed features. Verify behavior against the audited source and actual output before marking it complete.

## 8. Development and testing rules

- Prevention is preferred over reactive repair: inspect data flow, serialization boundaries, failure ordering, and external-tool assumptions before changing code.
- Prefer small, traceable changes with a test demonstrating the original failure.
- Tests must inspect actual files written to disk, not only mocked objects or in-memory dictionaries.
- Independent verification must not merely repeat the writer's own interpretation.
- Preserve user data. Never delete or overwrite source files/artwork unless the operation has been validated and the deletion rule is explicit.
- A failed required verification must stop finalization. Do not rename files or mark an album complete after a verification failure.
- Keep quality checks enabled. Do not add broad suppressions or lower standards merely to make CI pass.
- Report separately what was coded, what automated tests passed, what was installed, and what was validated on a real Windows/Navidrome setup.
- Do not describe a milestone as complete without meeting its acceptance criteria.

## 9. Current evidence and limitations

- A real 12-track album run reported successful metadata application, but a separate ExifTool report showed missing/incorrect standard tags and remaining embedded lyrics. This is the primary unresolved blocker.
- The same run failed to create a validated animated WebP sidecar. The cached source motion-video master remained available.
- MusicBrainz temporarily returned HTTP 503 during the observed run; previously cached structured credits were used. Network failure must not cause artist-credit data to be guessed or silently replaced with incomplete data.
- Automated CI previously passed on Python 3.12–3.15 for the then-current private source. This does not prove that the real-file bugs are fixed or validate Windows installation/Navidrome display.
- The public repository currently does not contain application source.
- The initial privacy scan found one local staging path in the private README; the public copy must use a generic path. The known real-run diagnostic report is excluded.
- The upstream Apit repository currently has no declared licence or licence file. Public redistribution of derived source must wait for rights clarification.

## 10. Immediate next steps

1. Preserve the private repository as the source of truth; do not push its history here.
2. Complete the privacy audit of every candidate source/documentation/test file.
3. Publish a sanitized source snapshot with fresh Git history only after that audit passes.
4. Reproduce metadata discrepancies with controlled fixtures and independent ExifTool inspection.
5. Trace each incorrect value from source selection to actual on-disk serialization.
6. Implement and test independent verification before trusting any finalization success message.
7. Fix metadata serialization failures and animated artwork validation separately, with explicit acceptance evidence for each.

**No task ownership or division of work is assigned by this document. Project task allocation and collaboration decisions remain with the project owner.**
