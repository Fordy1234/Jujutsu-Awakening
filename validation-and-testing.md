# Validation and Testing

## V10.13.27 static validation

The supplied V10.13.27 validation report records these checks as passing:

- outer MCAddon ZIP CRC integrity;
- Behavior Pack and Resource Pack MCPack ZIP CRC integrity;
- BP/RP manifest version synchronization;
- BP resource-pack dependency UUID/version synchronization;
- stationary locks covering Palm Violation, Limitless Barrage, 0.2-second Unlimited Void, and active Hollow Purple 200%;
- verification of the three Sukuna variants in the targeted family;
- unchanged Resource Pack assets;
- only four approved MCFunctions and two manifests changed.

## What static validation does not establish

The report explicitly states that no in-game runtime test was performed. ZIP integrity, manifest checks, and source-level checks do not prove that every mechanic behaves correctly in a live Minecraft Bedrock session. The repository therefore distinguishes static validation from gameplay testing.

## Reporting future tests

When adding future test results, record:

- exact build/version tested;
- Minecraft Bedrock version and relevant platform, if known;
- test scenario and expected behavior;
- observed behavior;
- whether the result was repeated;
- known limitations or regressions.

Do not label a build as in-game tested unless an actual runtime test was performed and confirmed.
