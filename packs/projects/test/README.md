# Launcher archive, synchronization, and upload tests

These three packs run the harmless `base` launcher on one Windows machine, archive pre-staged test data through the `archives-complete` TCP checkpoint, and invoke the automatic uploader from the behavior master.

The checked-in configuration uses the clearly synthetic subject `999999` and
fixed session name `999999_2099-01-01_00-00-00`, TCP port `50091`,
behavior-master host `10.128.53.175`, and paths below
`\\allen\aind\scratch\OpenScope\Slap2\test_scratch`.

## Safety

The synchronized behavior pack has `test_upload: true` and `dry_run: false`.
It submits a real job to the development transfer service using
`carter.peene@alleninstitute.org`; it never targets production. The launcher
test is successful when the development service accepts the request. The
downstream transfer is expected to fail when the metadata service cannot
resolve synthetic subject `999999`.

`behavior/dev_transfer_dispatch.json` is the explicit live-dispatch exception.
It runs only the uploader against the consolidated test archive and submits a
real job to the development transfer service using
`carter.peene@alleninstitute.org`. Every execution creates another development
job; do not use it for production data.

## Pre-staged inputs

Each launcher archives its existing session directory:

- `staged_behavior\999999_2099-01-01_00-00-00`
- `staged_slap2\999999_2099-01-01_00-00-00`
- `staged_behavior_videos\999999_2099-01-01_00-00-00`

The corresponding output is consolidated under `999999_2099-01-01_00-00-00`.
The source data is copied from test-only sessions under
`Slap2\Data\test_subject`; those originals must never be modified.

The staged copies represent local launcher output before post-acquisition processing:

- Behavior contains HARP, stimulus, notes, and project files at the session root.
- SLAP2 contains `dynamic_data`, `instrument.json`, `slap2_machine.json`, and notes at the session root.
- Camera folders begin under `behavior-videos`. The video pack runs `behavior_videos_flatten` before archival, moving them to the modality root and creating a fresh routing manifest.
- Copied `launcher_metadata` was removed. Each test launcher creates fresh provenance for this run.
- `acquisition.json` is intentionally absent so the automatic uploader generates it.

## Running

Start all three packs close together. The behavior pack is the startup/checkpoint master; imaging and behavior-videos are slaves. All three run a brief built-in base-launcher process before synchronized archival. The behavior uploader runs only after all archive copies report success.

To test development dispatch independently, run
`behavior/dev_transfer_dispatch.json` after the consolidated archive exists.
Success requires `launcher_metadata/upload.log` under the archive root to
contain `Transfer-service dispatch accepted` and a development job identifier.

## Archive interruption and repair

Use `behavior/archive_resilience.json` by itself. It archives the pre-staged
behavior session to an isolated destination with SHA-256 verification and a
separate backup copy. It does not synchronize or upload.

To test interrupted-run recovery:

1. Remove the `archive_resilience_*` destination and backup directories before
	the first run. Add a large disposable file to the staged copy if more time
	is needed to interrupt the transfer.
2. Start the pack and terminate the launcher while files are being copied.
3. Start the same pack again and approve reuse of the identified destination.
4. Confirm the existing run ID resumes, verified files are skipped, remaining
	files complete, and the timestamped destination manifest finishes with
	`network_complete`.

To test destination repair after a completed run, delete one archived file and
modify another, then run the same pack again. Approve destination reuse and
confirm both files are restored from the staged source while unchanged files
are checksum-verified without being recopied. The original timestamped run
manifest must remain alongside the new completed run manifest.

## Checkpoint override and resynchronization

Use the three `checkpoint_resilience.json` packs together. They perform dry-run
archives at `override-checkpoint-a`, then run a harmless example module at
`resynchronize-checkpoint-b`. Port `50092` is reserved for this scenario. No
files are archived and no upload is attempted.

1. Start the imaging/SLAP2 slave, then start the behavior master and the
	behavior-videos slave so all three complete required startup plan validation.
2. When post-acquisition begins, leave behavior and behavior-videos waiting at
	their first archiver confirmation prompts. Accept the SLAP2 archiver defaults
	so only SLAP2 reaches checkpoint A.
3. At checkpoint A, press `C` on SLAP2 and confirm that this launcher should
	proceed independently. Leave it retrying at checkpoint B.
4. Accept the behavior and behavior-videos archiver defaults. After
	behavior-videos reports at checkpoint A, press `C` on the behavior master and
	confirm abandonment of the missing SLAP2 participant.
5. Confirm behavior and behavior-videos proceed to checkpoint B, where all
	three launchers synchronize normally without another override.

The SLAP2 and behavior override audit files must identify checkpoint A and
`override_scope: "current_checkpoint"`. All three checkpoint-B outcomes must
include all participants, report success, and have no pending participants or
unacknowledged releases. This scenario exercises an unreachable master, both
slave and master overrides, a later-checkpoint report retrying against an
earlier checkpoint, and restoration of normal synchronization at the next
checkpoint.

## Soma annotation

Use `imaging/soma_annotation.json` on the SLAP2 machine. This standalone pack
does not synchronize, archive, or upload.

1. Start a short SLAP2 acquisition with valid ROI and metadata files.
2. Press **End SLAP2 acquisition**.
3. Confirm that GIAnT opens the post-acquisition annotation windows.
4. Annotate somata and press **Done** in every ROI window.
5. Confirm that `postacq_annotations.h5` is created in the session folder and
	the launcher exits normally.

Cancelling or failing annotation is intentionally non-fatal and is recorded in
the launcher log. On a machine without SLAP2 and GIAnT, schema validation and
MATLAB argument forwarding can be checked, but the interactive annotation UI
cannot be exercised.
