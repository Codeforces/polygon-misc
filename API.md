# Polygon API Documentation

## What's new

- 2026-11-24: `latestPackageWarnings` in [`problem.cautions`](#problemcautions) now also reports statement languages for which neither HTML nor PDF statement was built in the package.
- 2026-11-24: The [Statement](#statement) object returned by [`problem.statements`](#problemstatements) now always includes `tutorial`, an empty string if the statement has no tutorial; `scoring` is still included only if the statement has a scoring section.
- 2026-11-05: `testInputForStatements` and `testOutputForStatements` in [`problem.saveTest`](#problemsavetest) can be marked up with `\multitest` and `\testcase` lines to highlight test cases in the statements, see [Test cases markup](#test-cases-markup).
- 2026-10-26: Added [`problem.invocations`](#probleminvocations) and [`problem.invocation`](#probleminvocation) for reading stored results of invocations of the current working copy, including package verification: verdict, time and memory of each solution on each test.
- 2026-10-26: Added `runTwice` and `interactiveSecondRun` to [`problem.info`](#probleminfo) and [`problem.updateInfo`](#problemupdateinfo); `interactiveSecondRun` is available only for interactive problems.
- 2026-10-25: [`problem.saveSolution`](#problemsavesolution) now keeps the author of an existing solution when editing it, even if `file` is replaced.
- 2026-10-21: The problem pin code is now checked after the signature, rate limit and READ access checks, before the translator and WRITE access checks. A missing or wrong pin of an accessible problem is reported as `Pin is incorrect` with HTTP status 400; requests to an inaccessible problem fail with `problemId: Problem not found` regardless of the pin. Wrong pins are counted in hour-long windows per user and pin code (a contest's pin code is shared by its problems), each starting with the user's first attempt at that pin code after the previous window ended; after 20 missing or wrong pins in a window, the methods of the problems and contest with that pin code fail for this user with `Too many incorrect pin attempts, try again later` regardless of the pin until the window ends. Repeating [`problem.setAccess`](#problemsetaccess) with the already stored state now re-synchronizes repository permissions.
- 2026-10-21: Problem package and `problem.xml` downloads now require READ access and are not available to translators, see [How to download a problem or contest](#how-to-download-a-problem-or-contest).
- 2026-10-21: [`problem.accesses`](#problemaccesses), [`problem.setAccess`](#problemsetaccess), [`problem.note`](#problemnote), [`problem.saveNote`](#problemsavenote), [`problem.issues`](#problemissues), [`problem.packages`](#problempackages) and [`problem.package`](#problempackage) no longer create or unpack the working copy and no longer fail if its files have been lost; `problem.packages` and `problem.package` no longer fail if it has conflicts. [`problem.discardWorkingCopy`](#problemdiscardworkingcopy) deletes the working copy without preparing it. Other problem methods now replace a working copy whose files have been lost, see [Methods for problems](#methods-for-problems).
- 2026-10-16: Added [`problem.deleteSolution`](#problemdeletesolution), [`problem.deleteFile`](#problemdeletefile), [`problem.deleteStatement`](#problemdeletestatement), [`problem.deleteStatementResource`](#problemdeletestatementresource), [`problem.deleteValidatorTest`](#problemdeletevalidatortest) and [`problem.deleteCheckerTest`](#problemdeletecheckertest) for deleting objects that can be uploaded through the API.
- 2026-10-12: Added [`problem.stresses`](#problemstresses), [`problem.saveStress`](#problemsavestress), [`problem.deleteStress`](#problemdeletestress), [`problem.runStresses`](#problemrunstresses), [`problem.cancelStresses`](#problemcancelstresses) and [`problem.addStressCountertest`](#problemaddstresscountertest) for managing, running and inspecting problem stress tests.
- 2026-10-06: Added [`problem.issues`](#problemissues), [`problem.addIssue`](#problemaddissue) and [`problem.updateIssue`](#problemupdateissue) for reading, creating, commenting, closing, reopening, retyping and reassigning problem issues.
- 2026-08-28: [`problem.saveValidatorTest`](#problemsavevalidatortest) and [`problem.saveCheckerTest`](#problemsavecheckertest) now normalize line breaks in passed text parameters to `CRLF` without adding a trailing EOL, treat EOL-equivalent values as duplicates, and clear the previous run result after every successful save.
- 2026-08-24: [`problem.saveStatement`](#problemsavestatement) now rejects a `name` containing a line break (`CR`, `LF`, `U+2028` or `U+2029`) instead of silently storing a multiline problem name.
- 2026-08-17: Added [`problem.materials`](#problemmaterials) and [`problem.setMaterial`](#problemsetmaterial) for viewing and changing publishable problem materials in the current working copy.
- 2026-08-10: Added [`problem.accesses`](#problemaccesses) and [`problem.setAccess`](#problemsetaccess) for viewing and changing direct problem access.
- 2026-07-18: The [Statement](#statement) object returned by [`problem.statements`](#problemstatements) now includes the boolean fields `showInReview` and `showCautionsAndGrammaticalFixes`; [`problem.saveStatement`](#problemsavestatement) accepts them as optional parameters.
- 2026-07-17: Added `skipDuplicatedTestsValidation` to [`problem.info`](#probleminfo) and [`problem.updateInfo`](#problemupdateinfo).
- 2026-06-03: Added [`problem.note`](#problemnote) and [`problem.saveNote`](#problemsavenote). The [Problem](#problem) object now returns `note`.
- 2026-06-01: Added [`problem.deleteTest`](#problemdeletetest) with all-or-nothing pre-checks and structured failure details.
- 2026-05-29: [`problem.checkerTests`](#problemcheckertests) now returns `runVerdict` and `runComment` when checker test run results are available.
- 2026-05-29: [`problem.validatorTests`](#problemvalidatortests) now returns `runVerdict` and `runComment` when validator test run results are available.
- 2026-05-29: Added [`problem.renderStatements`](#problemrenderstatements) to render statement and tutorial HTML/PDF files from the current working copy.
- 2026-05-29: Added [`problem.cautions`](#problemcautions) to return structured problem cautions, package-readiness issues, latest package warnings and cached AI correction tips.
- 2026-05-29: [`problem.updateInfo`](#problemupdateinfo) now validates that `timeLimit` is divisible by 50.
- 2026-05-29: Added documentation for [`problem.clearScript`](#problemclearscript), [`problem.previewTests`](#problempreviewtests), [`problem.enableTreatPointsFromCheckerAsPercent`](#problemenabletreatpointsfromcheckeraspercent) and [`problem.viewStatementResource`](#problemviewstatementresource).

## Contents

- [How to download a problem or contest](#how-to-download-a-problem-or-contest)
- [Introduction](#introduction)
- [Authorization](#authorization)
- [Methods](#methods)
    - [problems.list](#problemslist)
    - [problem.create](#problemcreate)
  - [Methods for problems](#methods-for-problems)
    - [problem.accesses](#problemaccesses)
    - [problem.setAccess](#problemsetaccess)
    - [problem.info](#probleminfo)
    - [problem.updateInfo](#problemupdateinfo)
    - [problem.note](#problemnote)
    - [problem.saveNote](#problemsavenote)
    - [problem.updateWorkingCopy](#problemupdateworkingcopy)
    - [problem.discardWorkingCopy](#problemdiscardworkingcopy)
    - [problem.commitChanges](#problemcommitchanges)
    - [problem.statements](#problemstatements)
    - [problem.renderStatements](#problemrenderstatements)
    - [problem.saveStatement](#problemsavestatement)
    - [problem.deleteStatement](#problemdeletestatement)
    - [problem.statementResources](#problemstatementresources)
    - [problem.viewStatementResource](#problemviewstatementresource)
    - [problem.saveStatementResource](#problemsavestatementresource)
    - [problem.deleteStatementResource](#problemdeletestatementresource)
    - [problem.checker](#problemchecker)
    - [problem.validator](#problemvalidator)
    - [problem.extraValidators](#problemextravalidators)
    - [problem.interactor](#probleminteractor)
    - [problem.validatorTests](#problemvalidatortests)
    - [problem.saveValidatorTest](#problemsavevalidatortest)
    - [problem.deleteValidatorTest](#problemdeletevalidatortest)
    - [problem.checkerTests](#problemcheckertests)
    - [problem.saveCheckerTest](#problemsavecheckertest)
    - [problem.deleteCheckerTest](#problemdeletecheckertest)
    - [problem.files](#problemfiles)
    - [problem.solutions](#problemsolutions)
    - [problem.viewFile](#problemviewfile)
    - [problem.viewSolution](#problemviewsolution)
    - [problem.script](#problemscript)
    - [problem.clearScript](#problemclearscript)
    - [problem.tests](#problemtests)
    - [problem.previewTests](#problempreviewtests)
    - [problem.testInput](#problemtestinput)
    - [problem.testAnswer](#problemtestanswer)
    - [problem.setValidator](#problemsetvalidator)
    - [problem.setChecker](#problemsetchecker)
    - [problem.setInteractor](#problemsetinteractor)
    - [problem.saveFile](#problemsavefile)
    - [problem.deleteFile](#problemdeletefile)
    - [problem.saveSolution](#problemsavesolution)
    - [problem.editSolutionExtraTags](#problemeditsolutionextratags)
    - [problem.deleteSolution](#problemdeletesolution)
    - [problem.saveScript](#problemsavescript)
    - [problem.saveTest](#problemsavetest)
    - [problem.deleteTest](#problemdeletetest)
    - [problem.setTestGroup](#problemsettestgroup)
    - [problem.enableGroups](#problemenablegroups)
    - [problem.enablePoints](#problemenablepoints)
    - [problem.enableTreatPointsFromCheckerAsPercent](#problemenabletreatpointsfromcheckeraspercent)
    - [problem.viewTestGroup](#problemviewtestgroup)
    - [problem.saveTestGroup](#problemsavetestgroup)
    - [problem.viewTags](#problemviewtags)
    - [problem.saveTags](#problemsavetags)
    - [problem.viewGeneralDescription](#problemviewgeneraldescription)
    - [problem.saveGeneralDescription](#problemsavegeneraldescription)
    - [problem.viewGeneralTutorial](#problemviewgeneraltutorial)
    - [problem.saveGeneralTutorial](#problemsavegeneraltutorial)
    - [problem.materials](#problemmaterials)
    - [problem.setMaterial](#problemsetmaterial)
    - [problem.packages](#problempackages)
    - [problem.package](#problempackage)
    - [problem.buildPackage](#problembuildpackage)
    - [problem.invocations](#probleminvocations)
    - [problem.invocation](#probleminvocation)
    - [problem.cautions](#problemcautions)
    - [problem.issues](#problemissues)
    - [problem.addIssue](#problemaddissue)
    - [problem.updateIssue](#problemupdateissue)
    - [problem.stresses](#problemstresses)
    - [problem.saveStress](#problemsavestress)
    - [problem.deleteStress](#problemdeletestress)
    - [problem.runStresses](#problemrunstresses)
    - [problem.cancelStresses](#problemcancelstresses)
    - [problem.addStressCountertest](#problemaddstresscountertest)
  - [Contest methods](#contest-methods)
    - [contest.problems](#contestproblems)
- [Return objects](#return-objects)
    - [Problem](#problem)
    - [ProblemAccess](#problemaccess)
    - [ProblemInfo](#probleminfo-1)
    - [CommitResult](#commitresult)
    - [Statement](#statement)
    - [RenderStatements](#renderstatements)
    - [RenderedStatement](#renderedstatement)
    - [RenderResult](#renderresult)
    - [File](#file)
    - [ResourceAdvancedProperties](#resourceadvancedproperties)
    - [Solution](#solution)
    - [Test](#test)
    - [DeleteTestsResult](#deletetestsresult)
    - [TestDeletionFailure](#testdeletionfailure)
    - [TestPreview](#testpreview)
    - [TestGroup](#testgroup)
    - [Material](#material)
    - [MaterialItem](#materialitem)
    - [MaterialTest](#materialtest)
    - [Package](#package)
    - [Invocation](#invocation)
    - [SolutionTags](#solutiontags)
    - [InvocationRun](#invocationrun)
    - [ValidatorTest](#validatortest)
    - [CheckerTest](#checkertest)
    - [ProblemCautions](#problemcautions-1)
    - [Caution](#caution)
    - [PackageReadinessIssue](#packagereadinessissue)
    - [AiTips](#aitips)
    - [StatementAiTip](#statementaitip)
    - [SourceAiTip](#sourceaitip)
    - [Issue](#issue)
    - [IssueComment](#issuecomment)
    - [Stress](#stress)
    - [StressRun](#stressrun)
    - [StressCountertest](#stresscountertest)
    - [StressSolutionReport](#stresssolutionreport)

# How to download a problem or contest
Use HTTP POST-requests:

- Use problem URL and POST-parameters `<login>`, `<password>` and optionals `<revision>`, `<type>` to download a zip-file with problem package (you can use type=windows or type=linux). If the problem has the pin code, provide an optional POST-parameter `<pin>`. Example:

    wget --post-data=login=vtapochkin&password=???
    https://polygon.codeforces.com/p85dIBF/mmirzayanov/a-plus-b

- Use problem URL + /problem.xml and POST-parameters `<login>`, `<password>` and optional `<revision>` to download a problem descriptor (much more faster, use it to check if new revision has been released). If the problem has the pin code, provide an optional POST-parameter `<pin>`.  Example:

    wget --post-data=login=vtapochkin&password=???
    https://polygon.codeforces.com/p85dIBF/mmirzayanov/a-plus-b/problem.xml

- Use 'c/ContestUID/contest.xml' and POST-parameters `<login>`, `<password>` to download a contest descriptor. If the contest has the pin code, provide an optional POST-parameter `<pin>`.  Example:

    wget --post-data=login=vtapochkin&password=???
    https://polygon.codeforces.com/c/50431a121273b7e31f4200e7/contest.xml

Problem downloads require READ access; the pin code is checked after the access check. Translators can't download the problem package or `problem.xml`.

# Introduction
To access Polygon API you just send a HTTP-request to address `https://polygon.codeforces.com/api/{methodName}` with method-specific parameters.

Most method calls return a JSON-object (if not specified otherwise) with three possible fields: status, comment and result.

- Status is either "OK" or "FAILED".
- If status is "FAILED" then comment contains the reason why the request failed. If status is "OK", then there is no comment.
- If status is "OK" then result contains method-dependent JSON-element which will be described for each method separately. If status is "FAILED", then there is no result unless the method explicitly documents a failure result.

# Authorization
Using Polygon API requires authorization. To authorize, you will need an API key, which can be generated on settings page. Each API key has two parameters: *key* and *secret*. To use the key you must add following parameters to your request.

1. `apiKey` - must be equal to *key*.
2. `time` - current time in UNIX format (e.g., System.currentTimeMillis()/1000). If the difference between server time and time, specified in parameter, will be greater than 5 minutes, request will be denied.
3. `apiSig` - signature to ensure that you know both *key* and *secret*. The first six characters of the *apiSig* parameter can be arbitrary. We recommend to choose them at random for each request. Let's denote them as *rand*. The rest of the parameter is hexadecimal representation of SHA-512 hash-code of the following string: *`<rand>`/`<methodName>`?param1=value1&param2=value2...&paramN=valueN#`<secret>`* where *(param_1, value_1), (param_2, value_2), ..., (param_n, value_n)* are all the request parameters (including *apiKey*, *time*, but excluding *apiSig*) with corresponding values, sorted lexicographically first by *param_i*, then by *value_i*.

# Methods

### problems.list
Returns a list of problems, available to the user, according to search parameters.

#### Parameters:
- `showDeleted` - *bool, optional* - show/hide deleted problems (defaults to *false*)
- `id` - problem id, optional
- `name` - problem name, optional
- `owner` - problem owner login, optional

#### Returns:
A list of [*Problem*](#problem) objects.

### problem.create
Create a new empty problem. Returns a created [Problem](#problem).

#### Parameters:
- `name` - name of problem being created

## Methods for problems
To access problem-specific API methods, add a *problemId* parameter to your request. The user must have access to the problem. Methods require at least READ access unless stated otherwise; `problem.commitChanges`, `problem.saveNote` and `problem.buildPackage` require WRITE access. `problem.accesses` requires effective WRITE or OWNER access, including access received through a user group. `problem.setAccess` requires direct WRITE or OWNER access; group access alone is insufficient. Administrators may use both access-management methods. `problem.addIssue` and `problem.updateIssue` require WRITE or OWNER access or the reviewer role. Translators may use only methods explicitly marked as available to translators. If the problem has the pin code, add the *pin* parameter to your request; it is checked after the signature and READ access checks, and a missing or wrong pin is reported as `Pin is incorrect`. Wrong pins are counted per pin code (a contest's pin code is shared by its problems) in hour-long windows, each starting with your first attempt at that pin code after the previous window ended; after 20 missing or wrong pins in a window, the problem's methods fail with `Too many incorrect pin attempts, try again later`, even with the right pin, until the window ends.

Problem methods work with the calling user's working copy and create it from the latest revision if it does not exist, except `problem.accesses`, `problem.setAccess`, `problem.note`, `problem.saveNote`, `problem.issues`, `problem.packages` and `problem.package`, which do not use it, and `problem.discardWorkingCopy`, which deletes it without preparing it. If the files of the working copy have been lost, the next method that uses it switches to the user's other existing working copy of the problem, if any, or replaces it with a new working copy of the latest revision; uncommitted changes of the lost copy cannot be restored. If several requests for the problem run in parallel at that moment, some of them may fail or their changes may be lost, so check the working copy state before retrying.

The problem-specific methods available to translators are `problem.info`, `problem.statements`, `problem.renderStatements`, `problem.saveStatement`, `problem.deleteStatement`, `problem.statementResources`, `problem.viewStatementResource`, `problem.saveStatementResource`, `problem.deleteStatementResource`, `problem.issues`, `problem.addIssue` and `problem.updateIssue`.

### problem.accesses
Returns the problem's direct access-control entries. Both users and user groups are returned; groups are not expanded into their members. The method does not calculate each user's effective access.

The method requires effective WRITE or OWNER access and is not available to translators. Access received through a user group is sufficient for this read-only method. The access list is stored immediately at problem level and is not part of the working copy.

#### Parameters:
None besides the common `problemId` and optional `pin` parameters.

#### Returns:
A list of [ProblemAccess](#problemaccess) objects sorted by `login` using case-sensitive string ordering.

For sample and example problems, only the owner entry is returned. Automatically created per-user READ entries of sample problems and the anonymous READ entry of example problems are intentionally omitted.

Example response:

```json
{
  "status": "OK",
  "result": [
    {"login": "@editors", "accessType": "WRITE"},
    {"login": "alice", "accessType": "READ"},
    {"login": "owner", "accessType": "OWNER"}
  ]
}
```

### problem.setAccess
Idempotently sets one user's direct access to the problem. Changes take effect immediately: repository permissions and the problem modification time are updated, and `problem.commitChanges` is not required.

The method requires direct WRITE or OWNER access and is not available to translators. Effective WRITE or OWNER access received only through a user group is insufficient. Administrators may use the method.

#### Parameters:
- `login` - *string* - exact login of an existing user. User-group logins beginning with `@` are not supported by this method.
- `accessType` - *READ/WRITE/NONE* - required direct access state. `NONE` removes the user's direct access entry.

#### Behavior:
- `READ` and `WRITE` create a direct entry or change its type. `NONE` removes only the direct entry; access received through a user group remains effective.
- Removing the last effective access of the `codeforces` account is subject to Codeforces protection checks when enabled. If removal is prohibited or the status cannot be verified, the method returns `FAILED` with the reason and retains the direct entry.
- Repeating the already stored direct state is successful and does not rewrite the entry, update the modification time, or send email. It only re-synchronizes repository permissions with the stored access list where the repository allows it, so a retry repairs them after a request that failed with an internal error; beyond a few such repeats a minute per problem it consumes this method's change rate limit, and once that is exhausted too it returns `FAILED` asking to wait instead of skipping the re-synchronization; if the repository itself can't be updated, the failure is only logged and the method still succeeds; the email and the modification time of that request are not repeated, and a caller who lost the required access by that request can't retry it.
- `OWNER` cannot be assigned. A direct owner cannot be downgraded or removed. A real `READ` or `WRITE` change is also rejected while the target user's effective access is OWNER.
- The caller may change or remove their own non-OWNER direct access. Consequently, a successful request can remove the caller's access to the problem.
- On a real `READ`/`WRITE` type change, the existing `receiveEmails` setting is preserved while reviewer, supervisor and translator roles are cleared. These role fields are not exposed by this API.
- Every real change sends one existing Polygon access notification to the target user. At most 60 real changes per minute are allowed for each calling user.
- Access to sample and example problems cannot be changed by this method. The sample restriction is intentionally stricter than the web access-management page.

A successful response has status `OK` and no `result` field:

```json
{"status":"OK"}
```

The method returns HTTP 400 with status `FAILED` for an unknown user, an unsupported user-group login or `accessType`, insufficient direct access, an attempt to change ownership, a sample or example problem, an exceeded change rate limit, an invalid required pin, or an access removal rejected by the Codeforces protection check.

### problem.info
Returns a [ProblemInfo](#probleminfo-1) object.

### problem.updateInfo
Update problem info. All parameters are optional.

#### Parameters:
- `inputFile` - problem's input file, optional; if specified, must be 1..64 characters, valid text and UTF-8
- `outputFile` - problem's output file, optional; if specified, must be 1..64 characters, valid text and UTF-8
- `interactive` - *boolean* - is problem interactive
- `useInteractionLogInExampleTests` - *boolean* - whether to use interaction log in example tests (available only for interactive problems)
- `wellFormed` - *boolean* - is tests well-formed
- `skipDuplicatedTestsValidation` - *boolean* - whether to skip checking that tests are unique
- `runTwice` - *boolean* - whether to run solutions twice on each test: the output of the solution or the interactor is passed to the input of the second run
- `interactiveSecondRun` - *boolean* - whether the second run is interactive too, takes effect only if *runTwice* is enabled (available only for interactive problems)
- `timeLimit` - problem's time limit in milliseconds, from 250 to 15000, must be divisible by 50
- `memoryLimit` - problem's memory limit in MB, from 4 to 1024

If both the effective input and output file names are equal ignoring case, the method returns status "FAILED".

### problem.note
Returns problem note. This note is a problem-level user note and is not related to statement `notes`.

#### Parameters:
None

#### Returns:
A string - the problem note, or an empty string if no note is set.

### problem.saveNote
Saves problem note. This method updates the stored problem note immediately; it does not modify the working copy and does not require `problem.commitChanges`.

#### Parameters:
- `note` - *string* - the problem note to save, up to 50 characters, valid text and UTF-8. Use an empty string to clear the note.

### problem.updateWorkingCopy
Updates working copy.

### problem.discardWorkingCopy
Discards the calling user's working copy of the problem, the one the other methods use: its files and record are deleted without preparing it. Uncommitted changes are lost.

### problem.commitChanges
Commits problem changes. All parameters are optional.

#### Parameters:
- `minorChanges` - *boolean* - if *true,* no email notification will be sent
- `message` - problem's commit message

#### Returns:
A [CommitResult](#commitresult) object. If there are no changes, the top-level status is "OK" and the result contains `committed=false`, `conflictOccurred=false` and `message="No changes"`. If commit fails, the top-level status is "FAILED" and `comment` contains the failure message.

### problem.statements
Returns a map from language to a [Statement](#statement) object for that language.

### problem.renderStatements
Renders statements and tutorials from the current working copy. For each available statement language, the method returns independent HTML and PDF render results. Tutorials are returned only for languages where the current working copy has non-empty tutorial content.

The method requires READ access and is available to translators. If one HTML or PDF render fails or times out, the method still returns status "OK" and puts the error into that particular [RenderResult](#renderresult). Each individual HTML/PDF render is limited to 1 minute.

If the whole request does not finish in 4 minutes, the method returns status "FAILED" with comment "Statement rendering did not finish in 4 minutes. Please repeat the request in 4 minutes."

#### Parameters:
- `includeContent` - boolean, optional - if *true*, successful render results include `contentBase64`; defaults to *false*

#### Returns:
A [RenderStatements](#renderstatements) object.

### problem.saveStatement
Update or create a problem's statement. All parameters except for *lang* are optional.

#### Parameters:
- `lang` (required) - statement's language
- `encoding` - statement's encoding
- `name` - problem's name in statement's language, a single line: a value containing `CR`, `LF`, `U+2028` or `U+2029` is rejected
- `legend` - statement legend/main statement text
- `input` - problem's input format
- `output` - problem's output format
- `scoring` - problem's scoring; passing it, even empty, adds the scoring section to the statement if it has none
- `interaction` - problem's interaction protocol (only for interactive problems)
- `notes` - statement notes
- `tutorial` - problem's tutorial
- `showInReview` - *boolean* - whether to show the statement in the problem review
- `showCautionsAndGrammaticalFixes` - *boolean* - whether to show cautions and grammatical fixes for this statement

### problem.deleteStatement
Delete the problem's statement in the specified language. Statement resources are not deleted. Returns "FAILED" if there is no statement in this language.

This method is available to translators.

#### Parameters:
- `lang` - statement's language, exactly as returned by [problem.statements](#problemstatements)

### problem.statementResources
Returns a list of statement resources for the problem.

#### Parameters:
None

#### Returns:
A list of [*File*](#file) objects.

### problem.viewStatementResource
Returns statement resource file. In case of success, this method does not return JSON, instead it returns the requested file with the corresponding mime-type set.

This method is available to translators.

#### Parameters:
- `name` - statement resource file name

### problem.saveStatementResource
Add or edit statement resource file.

This method is available to translators.

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding files is allowed
- `name` - file name
- `file` - file content

### problem.deleteStatementResource
Delete statement resource file. Returns "FAILED" if there is no such file.

This method is available to translators.

#### Parameters:
- `name` - exact (case-sensitive) file name, as returned by [problem.statementResources](#problemstatementresources)

### problem.checker
Returns the name of the currently set checker.

### problem.validator
Returns the name of the currently set validator.

### problem.extraValidators
Returns an array containing the names of the currently set extra validators.

### problem.interactor
Returns the name of the currently set interactor.

### problem.validatorTests
Returns a list of validator tests for the problem.

#### Parameters:
None

#### Returns:
A list of [*ValidatorTest*](#validatortest) objects.

### problem.saveValidatorTest
Add or edit validator test. Line breaks in passed *testInput* are normalized to `CRLF` without adding a trailing EOL, and EOL-equivalent inputs are equal for duplicate checks. Every successful save clears the previous run result. In case of editing, all parameters except for *testIndex* are optional. In case of adding, all parameters except for *testIndex*, *testInput* and *testVerdict* are optional.

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding validator's test is allowed
- `testVerdict` - VALID/INVALID - validator test verdict
- `testIndex` - index of a validator test
- `testInput` - input of a validator test
- `testGroup` - *optional* - test group (groups should be enabled for the testset)
- `testset` - *optional* - testset name

### problem.deleteValidatorTest
Delete validator test. Indices of other validator tests do not change. Returns "FAILED" if there is no such test.

#### Parameters:
- `testIndex` - index of the validator test

### problem.checkerTests
Returns a list of checker tests for the problem.

#### Parameters:
None

#### Returns:
A list of [*CheckerTest*](#checkertest) objects.

### problem.saveCheckerTest
Adds or edits checker test. Line breaks in passed *testInput*, *testOutput* and *testAnswer* are normalized to `CRLF` without adding a trailing EOL, and EOL-equivalent values are equal for duplicate checks. Every successful save clears the previous run result. In case of editing, all parameters except for *testIndex* are optional. In case of adding, all parameters except for *testIndex*, *testInput*, *testAnswer*, *testOutput* and *testVerdict* are optional.

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding checker test is allowed
- `testVerdict` - OK/WRONG_ANSWER/PRESENTATION_ERROR/CRASHED - checker's test verdict
- `testIndex` - index of a checker test
- `testInput` - input of a checker test
- `testOutput` - output of a checker test
- `testAnswer` - answer of a checker test

### problem.deleteCheckerTest
Delete checker test. Indices of other checker tests do not change. Returns "FAILED" if there is no such test.

#### Parameters:
- `testIndex` - index of the checker test

### problem.files
Returns the list of resource, source and aux files. Method returns a JSON object with three fields: *resourceFiles, sourceFiles* and *auxFiles*, each of them is a list of [*File*](#file) objects.

### problem.solutions
Returns the list of [*Solution*](#solution) objects.

### problem.viewFile
Returns resource, source or aux file. In case of success, this method does not return JSON, instead it returns plain view of the file with the corresponding mime-type set.

#### Parameters:
- `type` - resource/aux/source - requested file's type
- `name` - file name

### problem.viewSolution
Returns solution file. In case of success, this method does not return JSON, instead in returns plain view of the solution file.

#### Parameters:
- `name` - solution's name

### problem.script
Returns script for generating tests. In case of success, this method does not return JSON, instead it returns plain view of the script.

#### Parameters:
- `testset` - testset for which the script is requested

### problem.clearScript
Clears script for generating tests in the specified testset.

#### Parameters:
- `testset` - testset for which the script should be cleared

### problem.tests
Returns tests for the given testset

#### Parameters:
- `testset` - testset for which tests are requested
- `noInputs` - boolean, optional - if *true*, returns tests without input

#### Returns:
A list of [*Test*](#test) objects.

### problem.previewTests
Returns cached or currently available test previews for tests in the specified testset. If a preview is missing or stale, the method may start preview generation and return a [TestPreview](#testpreview) object without `input` and `answer`; repeat the request later to get generated data.

#### Parameters:
- `testset` - testset for which tests should be previewed

#### Returns:
A list of [*TestPreview*](#testpreview) objects.

### problem.testInput
Returns generated test input. In case of success, this method does not return JSON, instead it returns plain view.

#### Parameters:
- `testset` - testset of the test
- `testIndex` - index of the test

### problem.testAnswer
Returns generated test answer. In case of success, this method does not return JSON, instead it returns plain view.

#### Parameters:
- `testset` - testset of the test
- `testIndex` - index of the test

### problem.setValidator
Update validator.

#### Parameters:
- `validator` - name of the validator (one of source files)

### problem.setChecker
Update checker.

#### Parameters:
- `checker` - name of the checker (one of source files)

### problem.setInteractor
Update interactor.

#### Parameters:
- `interactor` - name of the interactor (one of source files)

### problem.saveFile
Add or edit resource, source or aux file. In case of editing, all parameters except for *type* and *name* are optional.

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding files is allowed
- `type` - file type (*resource*/*source* or *aux*)
- `name` - file name
- `file` - file content
- `sourceType` - *optional* - source type (in case of a source file)
In case of type=resource there some possible additional parameters:
- `forTypes` - *optional* - semicolon separated list of applicable file types (see ResourceAdvancedProperties)
- `stages` - *optional* - semicolon separated list of values COMPILE or RUN, meaning the phase when the resource is applicable (currently only *stages=*COMPILE is supported)
- `assets` - *optional* - semicolon separated list of values VALIDATOR, INTERACTOR, CHECKER, SOLUTION, meaning the asset types the resource is applicable (currently only *assets=*SOLUTION is supported)

The parameters *forTypes, stages, assets* can be present only together (it means, all of them are absent or all of them are used at the same time). They can be used only for *type=resource.*

To delete ResourceAdvancedProperties of a resource file pass empty "*forTypes="*.

### problem.deleteFile
Delete resource, source or aux file. Returns "FAILED" if there is no such file. Resource files *olymp.sty*, *problem.tex* and *statements.ftl* can't be deleted. A source file can't be deleted while it is used as a generator in a test script or in a stress.

#### Parameters:
- `type` - file type (*resource*/*source* or *aux*)
- `name` - exact (case-sensitive) file name, as returned by [problem.files](#problemfiles)

### problem.saveSolution
Add or edit solution. In case of editing, all parameters except for *name* are optional, and the solution's author is kept even if *file* is replaced (e.g. pass only *name* and *tag* to change the tag).

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding solutions is allowed
- `name` - solution name
- `file` - solution content
- `sourceType` - *optional* - source type
- `tag` - solution's tag: *MA* (Main), *OK*, *RJ*, *TL*, *TO* (Time Limit or Accepted), *TM* (Time Limit or Memory Limit), *WA*, *PE*, *ML, NR* (Do not run), *RE*.

### problem.editSolutionExtraTags
Add or remove testset or test group extra tag for solution.

#### Parameters:
- `remove` - boolean - if *true* - remove extra tag, if *false* - add extra tag.
- `name` - solution name
- `testset` - *optional* - testset name for which edit extra tag
- `testGroup` - optional - test group name for which edit extra tag
Exactly one from *testset* and *testGroup* should be specified
- `tag` - *optional* - when you add extra tag - solution's extra tag: *OK*, *RJ*, *TL*, *TO* (Time Limit or Accepted), *TM* (Time Limit or Memory Limit), *WA*, *PE*, *ML, NR* (Do not run), *RE*.

### problem.deleteSolution
Delete solution. Returns "FAILED" if there is no such solution. The solution is also removed from stresses; a stress left without solutions is deleted.

#### Parameters:
- `name` - exact (case-sensitive) solution name, as returned by [problem.solutions](#problemsolutions)

### problem.saveScript
Edit script.

#### Parameters:
- `testset` - testset of the script
- `source` - script source

### problem.saveTest
Add or edit test. In case of editing, all parameters except for *testset* and *testIndex* are optional.

#### Parameters:
- `checkExisting` - boolean, optional - if *true*, only adding new test is allowed
- `testset` - testset of the test
- `testIndex` - index of the test
- `testInput` - test input
- `testGroup` - *optional* - test group (groups should be enabled for the testset)
- `testPoints` - *optional* - test points (points should be enabled for the problem); non-negative double value less than 10^9 with at most 2 digits after a decimal point
- `testDescription` - optional - test description
- `testUseInStatements` - bool, optional - whether to use test in statements
- `testInputForStatements` - optional - test input for viewing in the statements; can be [marked up](#test-cases-markup)
- `testOutputForStatements` - optional - test output for viewing in the statements; can be [marked up](#test-cases-markup)
- `testInteractionLogForStatements` - optional - test interaction log for viewing in the statements
- `verifyInputOutputForStatements` - bool, optional - whether to verify input and output for statements

#### Test cases markup:
To highlight test cases in the statements, mark up `testInputForStatements` and/or `testOutputForStatements`: the first line must be exactly `\multitest`, and each test case starts with a line that is exactly `\testcase`. The text before the first `\testcase` (for example, the number of test cases) is a common header and isn't highlighted. On Codeforces, the i-th test case of the input is highlighted together with the i-th test case of the output. Example of input and output:

```
\multitest
2
\testcase
3
1 2 3
\testcase
2
4 5
```

```
\multitest
\testcase
6
\testcase
9
```

Marker lines aren't shown in the statements; [problem.tests](#problemtests) returns the values as they were saved.

If only one of them is marked up, the other one is highlighted only if it isn't set (that is, the actual test input or output is shown) and its automatic markup, which Polygon gets from the validator, has the same number of test cases; otherwise, only the marked up one is highlighted.

The value is rejected if:
- it starts with `\multitest` but has no `\testcase` lines or has an empty test case;
- it has a line that looks like a marker (equals `\multitest` or `\testcase` ignoring case and surrounding whitespace) but isn't exactly `\multitest` on the first line or exactly `\testcase` after it, for example `\TestCase`, `\multitest ` with a trailing space, or `\testcase` without `\multitest`;
- both `testInputForStatements` and `testOutputForStatements` are marked up but have different numbers of test cases; if only one of them is passed, the saved value of the other one is used.

### problem.deleteTest
Delete one or more tests from a testset.

The method first checks all requested tests and then deletes them. It returns "OK" only if every requested test was deleted. If at least one requested test can not be deleted during the pre-check, the method returns "FAILED" with a [DeleteTestsResult](#deletetestsresult) object, comment "Some tests can not be deleted." and does not delete any tests. `DELETE_FAILED` may occur after a successful pre-check during the actual deletion; if it occurs, the method returns comment "Some tests failed during deletion; problem state may be partially modified." and some earlier tests may already have been deleted.

#### Parameters:
- `testset` - testset of the test(s)
- `testIndex` - index of the test; you can specify multiple parameters with the same name *testIndex* to delete many tests from the same testset
- `testIndices` - list of test indices, separated by a comma. It is an alternative for *testIndex*; use only one of these two ways

### problem.setTestGroup
Set test group for one or more tests. It expects that for specified testset test groups are enabled.

#### Parameters:
- `testset` - testset of the test(s)
- `testGroup` - test group name to set
- `testIndex` - index of the test, you can specify multiple parameters with the same name *testIndex* to set test group to many tests of the same testset at the same time.
- `testIndices` - list of test indices, separated by a comma. It's alternative for *testIndex,* you should use only one from these two ways

### problem.enableGroups
Enable or disable test groups for the specified testset.

#### Parameters:
- `testset` - testset to enable or disable groups
- `enable` - bool - if it is true test groups become enabled, else test groups become disabled

### problem.enablePoints
Enable or disable test points for the problem.

#### Parameters:
- `enable` - bool - if it is true test points become enabled, else test points become disabled

### problem.enableTreatPointsFromCheckerAsPercent
Enable or disable treating points returned by checker as percents.

If `enable` is *true* while test points are disabled for the problem, the method returns status "FAILED".

#### Parameters:
- `enable` - bool - if it is true checker points are treated as percents, else this behavior is disabled

### problem.viewTestGroup
Returns test groups for the specified testset.

#### Parameters:
- `testset` - testset name
- `group` - optional - test group name

#### Returns:
A list of [*TestGroup*](#testgroup) objects.

### problem.saveTestGroup
Saves test group. Use if only to save a test group. If you want to create new test group, just add new test with such test group.

#### Parameters:
- `testset` - testset name
- `group` - test group name
- `pointsPolicy` - *optional* - COMPLETE_GROUP or EACH_TEST (leaves old value if no specified)
- `feedbackPolicy` - *optional* - NONE, POINTS, ICPC or COMPLETE (leaves old value if no specified)
- `dependencies` - optional - string of group names from which group should depends on separated by a comma

### problem.viewTags
Returns tags for the problem.

#### Parameters:
None

#### Returns:
A list of strings - tags for the problem.

### problem.saveTags
Saves tags for the problem. Existed tags will be replaced by new tags.

#### Parameters:
- `tags` - string of tags, separated by a comma. If you specified several same tags will be add only one of them.

### problem.viewGeneralDescription
Returns problem general description.

#### Parameters:
None

#### Returns:
A string - the problem general description.

### problem.saveGeneralDescription
Saves problem general description.

#### Parameters:
- `description` - *string* - the problem general description to save. The description may be empty.

### problem.viewGeneralTutorial
Returns problem general tutorial.

#### Parameters:
None

#### Returns:
A string - the problem general  tutorial.

### problem.saveGeneralTutorial
Saves problem general tutorial.

#### Parameters:
- `tutorial` - *string* - the problem general tutorial to save. The tutorial may be empty.

### problem.materials
Returns the publishable material configurations from the current working copy. The result is sorted by material `name` using case-sensitive string ordering. The response is not paginated and may be large.

The method requires READ access, is not available to translators and rejects a working copy with conflicts. It returns stored legacy configurations without applying the stricter validation used by `problem.setMaterial`; consequently, a returned material can contain an empty item or a reference that has become invalid.

#### Parameters:
None besides the common `problemId` and optional `pin` parameters.

#### Returns:
A list of [Material](#material) objects. An empty list is returned when the problem has no materials.

### problem.setMaterial
Idempotently creates, fully replaces, renames or removes one publishable material in the current working copy. The method requires READ access, is not available to translators and rejects a working copy with conflicts. It does not commit the working copy; call `problem.commitChanges` separately to create a revision.

Use an HTTP POST request and send the parameters in the request body. In particular, do not put `items` into a query string.

#### Parameters:
- `name` - *string* - required case-sensitive material name after saving, or the material to remove; must be a valid filename from 1 to 40 characters.
- `originalName` - *string, optional* - previous case-sensitive material name for an atomic rename; when non-empty, it must be a valid filename from 1 to 40 characters. An empty value is treated as absent.
- `publishStrategy` - *NONE/WITH_TUTORIAL/WITH_STATEMENT* - required when saving. `NONE` keeps the material but disables its publication; it does not remove the material.
- `items` - *string* - required when saving; a non-empty JSON array of [MaterialItem](#materialitem) objects, at most 262144 characters long.
- `remove` - *boolean, optional* - `true` removes `name`; `false` or an empty value saves it. Only the lowercase values `true` and `false` are accepted.

#### Behavior:
- Without `originalName`, the method replaces the material named `name`, or creates it if it does not exist.
- With `originalName`, the method replaces that material and renames it to `name`. The destination must not be occupied by a different material.
- Repeating an already completed rename is successful when the material named by `originalName` is absent, `name` already exists and its complete configuration already matches the submitted one. If the destination differs or neither material exists, the request fails without changing either material.
- With `remove=true`, removing an absent material is a successful no-op. Non-empty `originalName`, `publishStrategy` and `items` are forbidden in a removal request; empty values are treated as absent.
- Repeating a request that already produced the requested state is a successful no-op and does not rewrite the materials directory.
- Material names, referenced filenames, solution names and testset names are compared exactly and case-sensitively. Material names are not normalized: forbidden filename characters and surrounding whitespace cause validation errors.

The input must be standard JSON: comments, single-quoted strings and unquoted names or values are rejected. The JSON schema is strict: unknown fields are rejected. Each item must have `type` and exactly one compatible array, `tests` or `names`. Each test selector must have a non-empty `testset` and exactly one mode: an existing integer `index` from 1 through Polygon's current maximum test index (currently 1000), `all=true`, or `asInput=true`. The optional booleans `all` and `asInput` default to `false`. An `all=true` selector requires the testset to contain at least one test. `asInput=true` is accepted only in `TEST_ANSWERS` and requires an effective non-empty `TEST_INPUTS` selection for the same testset in this material. Every referenced test, file and solution must exist when the material is saved, and the material as a whole must contain at least one effective item.

A legacy material with an invalid reference can still be returned by `problem.materials`, but it cannot be replaced or renamed through this method until the submitted configuration is corrected. A real change rewrites the complete stored material list; fields unknown to this Polygon version can therefore be lost from every material file. A no-op does not perform this rewrite.

At most 60 `problem.setMaterial` attempts per minute are allowed for each calling user, in addition to the common API rate limit. Invalid and no-op calls that pass the common problem checks also consume this method-specific limit.

A successful response has status `OK` and no `result` field:

```json
{"status":"OK"}
```

The method returns HTTP 400 with status `FAILED` for invalid parameters or JSON, missing referenced objects, a rename collision or stale rename request, conflicts, an invalid required pin, or an exceeded rate limit.

### problem.packages
Returns a list of [*Package*](#package) objects - list all packages available for the problem.

#### Parameters:
None

### problem.package
Download a package as a zip-archive.

#### Parameters:
- `packageId` - package id
- `type` - string, optional - type of the package: "standard", "linux" or "windows". Standard packages don't contain generated tests, but contain windows executables and scripts for windows and linux via wine. Linux packages contain generated tests, but don't contain compiled binaries. Windows packages contain generated tests and compiled binaries for Windows. If not provided, "standard" is used.

### problem.buildPackage
Starts to build a new [*Package*](#package).

#### Parameters:
- `full` - bool - defines whether to build full package, contains "standard", "linux" and "windows" packages, or only "standard"
Standard packages don't contain generated tests, but contain windows executables and scripts for windows and linux via wine. Linux packages contain generated tests, but don't contain compiled binaries. Windows packages contain generated tests and compiled binaries for Windows.
- `verify` - bool - if that parameter is true all solutions will be invoked on all tests to be sure that tags are valid. Stress tests will run the checker to verify its credibility.

### problem.invocations
Returns invocations of the current working copy: solution runs started on the Invocations page and the verification runs of packages built from this working copy, see [problem.buildPackage](#problembuildpackage). Invocations of other users' working copies are not available.

The method requires READ access and is not available to translators. It works even if the working copy has conflicts.

#### Parameters:
- `packageId` - long, optional - if specified, only the verification invocations of this package are returned: one per verified testset

#### Returns:
A list of [Invocation](#invocation) objects, the newest first.

### problem.invocation
Returns the stored results of an invocation of the current working copy: the result of each solution on each test.

The method requires READ access and is not available to translators. It works even if the working copy has conflicts.

#### Parameters:
- `invocationId` - invocation id, as returned by [problem.invocations](#probleminvocations). An invocation of another working copy or problem is reported as `Invocation not found`.

#### Returns:
An object with the fields:
- `invocation` - an [Invocation](#invocation) object
- `solutionTags` - a list of [SolutionTags](#solutiontags) objects: the tags of the solutions as they were when the invocation started; present only for solutions with stored runs
- `runs` - a list of [InvocationRun](#invocationrun) objects stored by the moment of the request, in the order they were created

The results are complete only if the invocation `status` is `FINISHED` and there is a run for each pair of `solutions` and `tests` of the invocation. Otherwise the invocation is still running, is being rejudged or has been interrupted: read it again later, or rejudge it on the Invocations page if runs are still missing.

When package verification finds a solution violating its tag on the first test of the solution, the remaining tests of this solution are skipped (`RJ` runs without measurements), and the next testsets are not verified. Errors that are not tied to a single run, such as a solution that passed all tests but is tagged as failing, are reported only in the package `comment`, so runs without `violateTag` don't mean that the verification succeeded.

### problem.cautions
Returns structured warnings and package-readiness issues for the problem. Also returns cached "Correction tips from AI", if available.

The method inspects the current working copy. The four caution arrays `common`, `statement`, `structure` and `issues` are always present and may be empty. If both a missing checker/validator caution and the corresponding missing tests caution are detected, the redundant missing tests caution is omitted: `NO_CHECKER_TESTS` is omitted when `NO_CHECKER` is present, and `NO_VALIDATOR_TESTS` is omitted when `NO_VALIDATOR` is present.

AI tips are read from Polygon cache only; this method does not start new AI requests. If problem metadata cannot be built, the method returns status "FAILED".

The method requires READ access and is not available to translators.

#### Parameters:
None

#### Returns:
A [ProblemCautions](#problemcautions-1) object.

### problem.issues
Returns all issues of the problem with their comments. Issues are stored at problem level and are not part of the working copy.

The method requires READ access and is available to translators.

#### Parameters:
None besides the common `problemId` and optional `pin` parameters.

#### Returns:
A list of [Issue](#issue) objects sorted by `modificationTimeSeconds` in descending order. Times have one-second precision, so the order of issues or comments with equal times is not guaranteed; when polling for changes, compare the returned data rather than only the times.

Example response:

```json
{
  "status": "OK",
  "result": [
    {
      "id": 1234,
      "type": "BUG",
      "status": "CLOSED",
      "author": "alice",
      "assignee": "bob",
      "html": "<div class='markup'><p>Test 5 is invalid</p>\n</div>",
      "creationTimeSeconds": 1790000000,
      "modificationTimeSeconds": 1790003600,
      "comments": [
        {
          "author": "bob",
          "html": "<div class='markup'><p>Fixed in revision 12</p>\n</div>",
          "creationTimeSeconds": 1790003600,
          "status": "CLOSED"
        }
      ]
    }
  ]
}
```

### problem.addIssue
Creates a new problem issue.

The method requires WRITE or OWNER access or the reviewer role and is available to translators.

#### Parameters:
- `type` - *DISCUSSION/ENHANCEMENT/BUG* - issue type
- `content` - *string* - issue text in Markdown, 1..16384 characters, UTF-8
- `assignee` - *string, optional* - login of the user to assign the issue to; the user must have effective WRITE or OWNER access to the problem

#### Returns:
The created [Issue](#issue) object with status `OPENED` and an empty `comments` list.

### problem.updateIssue
Updates an issue of the problem: changes its status, type and assignee and/or adds a comment. Like in the web interface, every successful request adds one entry to the issue history.

The method requires WRITE or OWNER access or the reviewer role and is available to translators.

#### Parameters:
- `issueId` - id of an issue of this problem
- `comment` - *string, optional* - comment text in Markdown, up to 16384 characters, UTF-8
- `status` - *CLOSED/REOPENED, optional* - new issue status. `CLOSED` is allowed for `OPENED` and `REOPENED` issues, `REOPENED` only for `CLOSED` issues. A `CLOSED` issue can be updated only together with `status=REOPENED`.
- `type` - *DISCUSSION/ENHANCEMENT/BUG, optional* - new issue type
- `assignee` - *string, optional* - login of the new assignee with effective WRITE or OWNER access to the problem. An empty value removes the assignee; if the parameter is absent, the assignee is not changed.

A `type` or `assignee` equal to the current one is not a change. The request must contain a non-blank `comment` or at least one change; otherwise it fails. Like in the web interface, each change is also described in the text of the history entry, for example `[Status changed from OPEN to CLOSED]`, after the comment if it is given.

#### Returns:
The updated [Issue](#issue) object with all its comments.

#### Common behavior of issue changes:
- Changes take effect immediately; `problem.commitChanges` is not required.
- Both methods send the same email notifications as the web interface and update the issue counters and cautions of the problem.
- Requests that pass all checks are rate-limited for each calling user and each method: 60 per minute on average, short bursts are allowed.
- The methods return HTTP 400 with status `FAILED` for invalid parameters, an invalid status transition, insufficient access, an exceeded rate limit or an invalid required pin. An unknown issue, an issue of another problem and a contest issue all produce `Issue not found`; an unknown assignee login and a user without WRITE access both produce `User not found or has no write access to the problem`.
- Changes are not transactional. After HTTP 500 or a lost response the change may have been saved completely or partially, so check `problem.issues` before retrying.

### problem.stresses
Returns the stresses of the problem with the latest run of each stress.

#### Parameters:
- `stressIndex` - *integer, optional* - index of a stress (1..1000). If specified, only this stress is returned; use it to poll a running stress.

#### Returns:
A list of [Stress](#stress) objects in ascending order of `index`, `[]` if there are no stresses. The result is always a list, also when `stressIndex` is specified.

### problem.saveStress
Creates a new stress or updates an existing one.

#### Parameters:
- `stressIndex` - *integer, optional* - if the parameter is absent, a new stress is created with the smallest free index; otherwise the existing stress with this index is updated.
- `scriptPattern` - *string, required on creation* - generator script pattern, 1..1000 characters, for example `gen 10 [5..100] abacaba`. Each `[a..b]` is replaced with a random integer from the range on every iteration, several runs can be separated with `|`. All generators of the pattern must compile; if the strict run arguments validation is enabled for the problem, its rules apply.
- `solutionNames` - *string, required on creation* - comma-separated names of solutions to compare with the main correct solution. A solution must exist and must not have the tag `DO_NOT_RUN`. The main correct solution is the reference: it is added first if it is not listed. The order is kept, duplicates are ignored.
- `timeLimit` - *integer, optional* - time limit of a solution run, 250..15000 ms. Defaults to the problem time limit on creation.
- `memoryLimit` - *integer, optional* - memory limit of a solution run, 4..1024 MB. Defaults to the problem memory limit on creation.
- `totalTimeLimit` - *integer, optional* - duration of the stress run: 5000, 15000, 30000, 60000, 90000 or 120000 ms. Defaults to 60000 on creation. It is not a deadline for the result: a run may also wait in queues.
- `testset` - *string, optional* - testset context passed to validators, up to 32 lowercase letters, digits and underscores; the testset does not have to exist. An empty value clears it.
- `group` - *string, optional* - test group context passed to validators and assigned to the countertest by `problem.addStressCountertest`, up to 32 characters `[0-9a-zA-Z-]`. An empty value clears it.
- `ignoreValidators` - *boolean, optional* - disables the problem validator and the extra validators; the well-formed check, if it is enabled for the problem, still applies. `false` on creation.
- `description` - *string, optional* - up to 1000 characters. An empty value clears it.

On update, parameters that are not specified keep their values. Every successful save creates a new version of the stress, so the result of its previous run is not returned anymore. A running stress is not cancelled by a save: its job finishes and the result is discarded, call `problem.cancelStresses` first to free invokers. Explicitly specified `solutionNames` detach the stress from the copies created with the Copy action of the web interface; other stresses are not changed. The input and output file names of a stress are taken from the problem on creation and are not changed by the API.

#### Returns:
The saved [Stress](#stress) object without `run`.

### problem.deleteStress
Deletes a stress and the result of its run. Tests already added from the stress are kept. A running stress is not cancelled: its job finishes and the result is discarded, call `problem.cancelStresses` first to free invokers.

#### Parameters:
- `stressIndex` - index of an existing stress

### problem.runStresses
Starts stresses asynchronously with the current files of the working copy. Poll `problem.stresses` for the result.

#### Parameters:
- `stressIndices` - *string, optional* - comma-separated stress indices. If absent, all stresses of the problem are started.

All indices are checked before anything is started. Stresses that are `PENDING` or `RUNNING` are not restarted; a new run of any other stress replaces its previous result. If the user is temporarily locked because of the load on invokers, the method fails with "The problem is locked for you" and starts nothing. Errors of the environment (for example, a deleted solution or an unset checker) are not checked in advance: they are reported in the run result as a `FAILED` or `CRASHED` verdict with a comment.

### problem.cancelStresses
Cancels runs of stresses. Works even if the working copy has conflicts or the user is locked because of the load on invokers.

#### Parameters:
- `stressIndices` - *string, optional* - comma-separated stress indices. If absent, all stresses of the problem.

For a `PENDING` or `RUNNING` stress the run result is removed, so `run` disappears. Jobs not yet sent to invokers are cancelled; a job already running on an invoker may finish, its result is discarded and, as a rule, does not reappear. Stresses that are not running are skipped and keep their finished results.

### problem.addStressCountertest
Adds the countertest found by the latest finished run of a stress to the tests of a testset, like "Add to tests" in the web interface.

#### Parameters:
- `stressIndex` - index of a stress whose latest finished run has a countertest (with any verdict)
- `testset` - name of an existing testset

The test is generated by `countertest.scriptLine`, not by the possibly truncated input, using the current generators and validators. It gets the smallest free index, the group of the stress (if it is set) and a description that mentions the stress; it is not used in statements. A small generated input may be stored as a manual test. The call is synchronous: it waits for the test generation and validation.

The method fails if the testset already has a test with the same `scriptLine`. An equal input is detected by the usual check of manual tests, including the case when the added test is stored as a manual one; other equal inputs (for example, a large input generated by a different script line) are not detected.

#### Returns:
The added [Test](#test).

#### Common behavior of stress methods:
- The methods require READ access to the problem and are not available to translators. They work with the working copy of the calling user. Changes of stresses and added tests are included into the problem revision and packages only after `problem.commitChanges`. Run results are local to the working copy, are not committed and only the latest run of each stress is kept.
- `problem.stresses` and `problem.cancelStresses` work even if the working copy has conflicts; the other methods fail in this case.
- The methods return HTTP 400 with status `FAILED` for invalid parameters, an unknown stress index, an unknown or `DO_NOT_RUN` solution, a problem without a main correct solution, an invalid script pattern or a generator that doesn't compile, the limit of 1000 stresses, the lock because of the load on invokers (`problem.runStresses`), a missing countertest or a duplicate test (`problem.addStressCountertest`), insufficient access or an invalid required pin.
- Changes are not transactional. After HTTP 500 or a lost response check `problem.stresses` (and `problem.tests` after `problem.addStressCountertest`) before retrying. For example, a failure in the middle of `problem.runStresses` may leave some stresses `PENDING` without a runner: cancel them with `problem.cancelStresses` and run again.

## Contest methods
To access contest methods, you have to include *contestId* parameter in your request. If the contest has the pin code, you need to include the parameter *pin* in your request. Wrong pins are counted per pin code (shared with the contest's problems) in hour-long windows, each starting with your first attempt at that pin code after the previous window ended; after 20 wrong pins in a window, the contest's methods fail with `pin: Too many incorrect pin attempts, try again later`, even with the right pin, until the window ends.

### contest.problems
Returns an object mapping problem indices in the contest (`A`, `B`, ...) to [*Problem*](#problem) objects. Deleted problems are not included.

# Return objects

### Problem
Represents a polygon problem.
- `id` - problem id
- `owner` - problem owner handle
- `name` - problem name
- `note` - problem note set by users with write access (may be absent)
- `deleted` - boolean - is a problem deleted
- `favourite` - boolean - is a problem in user's favourites
- `accessType` - *READ/WRITE/OWNER* - user's access type for the problem
- `revision` - current problem revision
- `workingCopyRevision` - current working copy revision (may be absent)
- `latestPackage` - latest revision with package available (may be absent)
- `modified` - is the problem modified (does the working copy have uncommitted modifications)

### ProblemAccess
Represents one direct problem access-control entry returned by `problem.accesses`.
- `login` - user login, or a user-group name prefixed with `@`
- `accessType` - *READ/WRITE/OWNER* - direct access type assigned to this user or group

This object represents a stored direct entry, not a user's computed effective access. Reviewer, supervisor, translator and email-notification flags are intentionally not returned.

### ProblemInfo
Represents the problem's general information.
- `inputFile` - problem's input file
- `outputFile` - problem's output file
- `interactive` - *boolean* - is problem interactive
- `useInteractionLogInExampleTests` - *boolean* - whether to use interaction log in example tests (only for interactive problems)
- `wellFormed` - *boolean* - is tests well-formed
- `skipDuplicatedTestsValidation` - *boolean* - whether checking that tests are unique is skipped
- `runTwice` - *boolean* - whether solutions are run twice on each test
- `interactiveSecondRun` - *boolean* - whether the second run is interactive too (only for interactive problems)
- `timeLimit` - problem's time limit in milliseconds
- `memoryLimit` - problem's memory limit in MB

### CommitResult
Represents result of a `problem.commitChanges` call.
- `committed` - boolean, whether changes were committed
- `conflictOccurred` - boolean, whether a conflict occurred while updating the working copy during commit processing
- `message` - human-readable commit result message

### Statement
Represents a problem's statement.
- `encoding` - statement's encoding
- `name` - problem's name in statement's language
- `legend` - statement legend/main statement text
- `input` - problem's input format
- `output` - problem's output format
- `scoring` - problem's scoring (only if the statement has a scoring section)
- `interaction` - problem's interaction protocol (only for interactive problems)
- `notes` - statement notes
- `tutorial` - problem's tutorial
- `showInReview` - *boolean* - whether to show the statement in the problem review
- `showCautionsAndGrammaticalFixes` - *boolean* - whether to show cautions and grammatical fixes for this statement

### RenderStatements
Represents rendered statements and tutorials for the current working copy.
- `revision` - working copy revision used for rendering
- `renderingTimeSeconds` - unix time in seconds when rendering result was produced
- `statements` - list of [RenderedStatement](#renderedstatement) objects, one for each statement language; always present, may be empty
- `tutorials` - list of [RenderedStatement](#renderedstatement) objects for languages with non-empty tutorial content; always present, may be empty

### RenderedStatement
Represents rendered files for one language.
- `language` - statement language
- `html` - [RenderResult](#renderresult) object for HTML render
- `pdf` - [RenderResult](#renderresult) object for PDF render

### RenderResult
Represents one HTML or PDF render result.
- `status` - OK/FAILED
- `sha256` - SHA-256 hex digest of the rendered file; present when `status` is OK
- `sizeBytes` - rendered file size in bytes; present when `status` is OK
- `contentBase64` - rendered file content encoded as Base64; present only when `status` is OK and `includeContent` is *true*
- `message` - render error message; present when `status` is FAILED

### File
Represents a resource, source or aux file.
- `name` - file name
- `modificationTimeSeconds` - file's modification time in unix format
- `length` - file length
- `sourceType` - (present only for source files) - source file type
- `resourceAdvancedProperties` - (may be absent) Problem resource files can have extra property called *resourceAdvancedProperties* of type ResourceAdvancedProperties

### ResourceAdvancedProperties
Represents special properties of resource files. Basically, they stand for compile- or run-time resources for specific file types and asset types. The most important application is IOI-style graders.
Example: {"forTypes":"cpp.*","main":false,"stages":["COMPILE"],"assets":["SOLUTION"]}
- `forTypes` - colon or semicolon separated list of file types this resource if applied, wildcards are supported (example: "cpp.*" or "pascal.*;java.11")
- `main` - currently reserved to be false,
- `stages` - array of possible string values COMPILE or RUN, meaning the phase when the resource is applicable,
- `assets` - array of possible string values VALIDATOR, INTERACTOR, CHECKER, SOLUTION, meaning the asset types the resource is applicable.

### Solution
Represents a problem solution.
- `name` - solution name
- `modificationTimeSeconds` - solution's modification time in unix format
- `length` - solution length
- `sourceType` - source file type
- `tag` - solution tag

### Test
Represents a test for the problem.
- `index` - test index
- `manual` - boolean - whether test is manual of generated
- `input` - lossy UTF-8 string view of test input (absent for generated tests)
- `inputBase64` - exact Base64-encoded test input bytes (absent for generated tests and for manual tests without input)
- `description` - test description (may be absent)
- `useInStatements` - boolean - whether test is included in statements
- `scriptLine` - script line for generating test (absent for manual tests)
- `group` - test group (may be absent)
- `points` - test points (may be absent)
- `inputForStatement` - input for statements (may be absent)
- `outputForStatement` - output for statements (may be absent)
- `interactionLogForStatement` - interaction log for statements (may be absent)
- `verifyInputOutputForStatements` - boolean - whether to verify input and output for statements (may be absent)

### DeleteTestsResult
Represents structured failure details for `problem.deleteTest`.
- `failures` - list of [TestDeletionFailure](#testdeletionfailure) objects; contains one item for each requested test that can not be deleted

### TestDeletionFailure
Represents a test that can not be deleted.
- `index` - requested test index
- `reason` - DUPLICATE/NOT_FOUND/FREEMARKER_SCRIPT_TEST/DELETE_FAILED
- `message` - human-readable failure message

### TestPreview
Represents preview data for one test.
- `id` - internal preview id (may be absent)
- `session` - working copy session
- `creationTime` - preview creation time, serialized as a legacy Gson date string (may be absent)
- `updateTime` - preview update time, serialized as a legacy Gson date string (may be absent)
- `problemId` - problem id
- `testset` - testset name
- `testIndex` - test index
- `description` - test description (may be absent)
- `useInStatements` - boolean - whether test is included in statements
- `input` - generated preview input; may be absent while preview generation is pending; may contain an error message if preview generation failed
- `inputSha1` - SHA-1 hash of generated preview input (may be absent)
- `answer` - generated preview answer; may be absent while preview generation is pending; may contain an error message if preview generation failed
- `changeAfterLastGenerate` - boolean, whether the test changed after the last preview generation
- `testOverviewLog` - test overview log (may be absent)

### TestGroup
Represents a test group in testset.
- `name` - test group name
- `pointsPolicy` - test group points policy, COMPLETE_GROUP for the complete group points policy, EACH_TEST for the each test points policy
- `feedbackPolicy` - test group feedback policy, COMPLETE for the complete feedback policy, ICPC for the first error feedback policy, POINTS for the only points feedback policy, NONE for no feedback policy.
- `dependencies` - list of group names from which this group depends on (may be empty)

### Material
Represents one publishable material configuration in the current working copy.
- `name` - case-sensitive material name
- `publishStrategy` - *NONE/WITH_TUTORIAL/WITH_STATEMENT* - publication strategy
- `items` - list of [MaterialItem](#materialitem) objects

### MaterialItem
Represents one group of files or tests included in a material.
- `type` - *TEST_INPUTS/TEST_ANSWERS/RESOURCE_FILES/SOURCE_FILES/AUX_FILES/SOLUTIONS* - item type
- `tests` - list of [MaterialTest](#materialtest) objects; present only for `TEST_INPUTS` and `TEST_ANSWERS`
- `names` - list of case-sensitive file or solution names; present only for `RESOURCE_FILES`, `SOURCE_FILES`, `AUX_FILES` and `SOLUTIONS`

An individual `tests` or `names` list may be empty for compatibility with materials created by the web editor. When saving through `problem.setMaterial`, at least one item in the complete material must be effective and non-empty.

### MaterialTest
Represents one test selection inside a `TEST_INPUTS` or `TEST_ANSWERS` material item.
- `testset` - case-sensitive testset name
- `index` - selected test index; present only for an individual-test selection
- `all` - *boolean* - select all tests from the testset
- `asInput` - *boolean* - for `TEST_ANSWERS`, reuse the selected input files for this testset as answer files

Exactly one selection mode must be effective: `index`, `all=true`, or `asInput=true`. On input to `problem.setMaterial`, omitted `all` and `asInput` fields default to `false`, and `index` may be omitted or `null` for the other two modes.

### Package
Represents a package.
- `id` - package's id
- `revision` - revision of the problem for which the package was created
- `creationTimeSeconds` - package's creation time in unix format
- `state` - PENDING/RUNNING/READY/FAILED package's state
- `comment` - comment for the package
- `type` - type of the package: "standard", "linux" or "windows". Standard packages don't contain generated tests, but contain windows executables and scripts for windows and linux via wine. Linux packages contain generated tests, but don't contain compiled binaries. Windows packages contain generated tests and compiled binaries for Windows.

### Invocation
Represents an invocation: runs of solutions on tests of a testset.
- `id` - invocation id
- `description` - invocation description
- `testset` - testset name
- `status` - PENDING/RUNNING/FINISHED/ABORTED invocation's status
- `creationTimeSeconds` - invocation's creation time in unix format
- `packageId` - id of the package verified by this invocation (absent for invocations started on the Invocations page)
- `violateTag` - boolean - the stored flag of the invocation: set when some run violates the solution's tag and on some scheduling errors, so it may be *true* even without runs violating tags; returned as stored
- `solutions` - list of names of the invoked solutions
- `tests` - list of indices of the invoked tests

### SolutionTags
Represents the tags of a solution as they were when the invocation started.
- `name` - solution name
- `tag` - solution's tag code, see [problem.saveSolution](#problemsavesolution) (may be absent)
- `testsetTags` - object mapping testset names to the solution's extra tag codes (absent if there are none)
- `groupTags` - object mapping test group names to the solution's extra tag codes (absent if there are none)

### InvocationRun
Represents a stored run of a solution on a test.
- `id` - run id
- `solution` - solution name (absent if the solution source is no longer stored)
- `test` - test index
- `verdict` - OK/WA/PE/TL/ML/IL/RE/CE/FL/RJ/NO/TS - run verdict; NO - the run is waiting, TS - the run is being tested, RJ - the run was skipped or rejected
- `timeMillis` - time used by the solution in milliseconds; for TL it is capped by the time limit (present only for OK/WA/PE/TL/ML/IL/RE)
- `memoryBytes` - memory used by the solution in bytes (present only for OK/WA/PE/TL/ML/IL/RE)
- `points` - raw points returned by the checker, not the points of the test or the group (may be absent)
- `comment` - checker's or invoker's comment (may be absent)
- `violateTag` - boolean - whether the run violates the solution's tag

### ValidatorTest
Represents a validator's test for the problem.
- `index` - validator test index
- `input` - validator test input
- `expectedVerdict` - INVALID/VALID - expected verdict for the validator test
- `testset` - validator test set (may be absent)
- `group` - validator test group (may be absent)
- `runVerdict` - VALID/INVALID/IN_QUEUE/CANT_RUN - validator test run verdict, if available; absent if the test has not been run
- `runComment` - validator test run comment, if available; absent if unavailable

### CheckerTest
Represents a checker's test for the problem.
- `index` - checker test index
- `input` - checker test input
- `output` - checker test output
- `answer` - checker test answer
- `expectedVerdict` - OK/WRONG_ANSWER/CRASHED/PRESENTATION_ERROR - expected verdict for the checker's test
- `runVerdict` - checker test run verdict, if available; completed runs return raw checker interop verdict name; `IN_QUEUE` means the run has not finished yet; absent if the test has not been run
- `runComment` - checker test run comment, if available; absent if unavailable

### ProblemCautions
Represents structured cautions for the problem.
- `common` - list of [Caution](#caution) objects with COMMON category; always present, may be empty
- `statement` - list of [Caution](#caution) objects with STATEMENT category; always present, may be empty
- `structure` - list of [Caution](#caution) objects with STRUCTURE category; always present, may be empty
- `issues` - list of [Caution](#caution) objects with ISSUES category; always present, may be empty
- `packageReadinessIssues` - list of [PackageReadinessIssue](#packagereadinessissue) objects found by package validation; always present, may be empty
- `latestPackageWarnings` - list of warning strings from the latest READY package: verification warnings and statement languages for which neither HTML nor PDF statement was built; always present, may be empty
- `ai` - [AiTips](#aitips) object with cached AI correction tips; always present

### Caution
Represents one problem caution.
- `type` - caution type, for example NO_TAGS, NO_CHECKER, TESTSET_SEEMS_TO_BE_INCOMPLETE or OPENED_ISSUES
- `severity` - SOFT/HARD
- `category` - COMMON/STATEMENT/STRUCTURE/ISSUES
- `message` - human-readable caution message
- `parameters` - list of string parameters used to format the caution message; may be empty

### PackageReadinessIssue
Represents a pre-package state issue collected by package validation.
- `type` - package validation exception type, for example HAS_MODIFICATIONS, WORKING_COPY_IS_OUTDATED, CHECKER_IS_NOT_SET, NO_TESTS or INVALID_TEST_SCRIPT
- `reason` - optional exception context, for example a source file name or testset name; may be absent
- `message` - human-readable formatted package validation message; fixed for simple types such as HAS_MODIFICATIONS, CHECKER_IS_NOT_SET and NO_TESTS, and may include `reason` and/or an internal exception message for types such as INVALID_TEST_SCRIPT

`problem.cautions` uses fast package validation, so compile-only package checks are not included in `packageReadinessIssues`.

### AiTips
Represents cached "Correction tips from AI" for the problem.
- `disabled` - boolean, whether AI tips are disabled for the problem; always present
- `statements` - list of [StatementAiTip](#statementaitip) objects for statement languages with cached AI correction data; always present, may be empty
- `validator` - [SourceAiTip](#sourceaitip) object with cached validator review comment; may be absent if there is no cached useful comment or if validator review is not applicable
- `checker` - [SourceAiTip](#sourceaitip) object with cached checker review comment; may be absent if there is no cached useful comment or if checker review is not applicable

If `disabled` is *true*, `statements` is empty and `validator` and `checker` are absent. Internal UI confidence flags for AI tips are not returned.

### StatementAiTip
Represents a cached AI correction tip for one statement language.
- `language` - statement language
- `source` - normalized statement text used for the cached AI request; may be large
- `suggestion` - suggested corrected statement text; absent when no suggestion is available, including when `processing` is *true*
- `processing` - boolean, whether the cached AI request is still being processed

If `processing` is *true*, call `problem.cautions` later to check whether the suggestion has appeared.

### SourceAiTip
Represents a cached AI review comment for a source file.
- `name` - source file name
- `comment` - raw cached AI review comment; may be large

### Issue
Represents a problem issue.
- `id` - issue id
- `type` - DISCUSSION/ENHANCEMENT/BUG - issue type
- `status` - OPENED/REOPENED/CLOSED - issue status (`OPENED` is shown as `OPEN` in the web interface)
- `author` - login of the issue author
- `assignee` - login of the assignee (may be absent)
- `html` - issue text as HTML stored by Polygon: the Markdown passed in `content` is converted to HTML and sanitized when saved; the original Markdown is not stored
- `creationTimeSeconds` - issue creation time in unix format
- `modificationTimeSeconds` - time of the last issue change in unix format
- `comments` - list of [IssueComment](#issuecomment) objects in chronological order; always present, may be empty

### IssueComment
Represents an issue comment.
- `author` - login of the comment author
- `html` - comment text as HTML, see `html` in [Issue](#issue)
- `creationTimeSeconds` - comment creation time in unix format
- `status` - issue status set by this comment (absent if the comment did not change it)
- `type` - issue type set by this comment (absent if the comment did not change it)
- `assignee` - login of the assignee set by this comment (absent if the comment did not assign the issue; removing the assignee is not recorded)

### Stress
Represents a stress of the problem returned by [`problem.stresses`](#problemstresses) and [`problem.saveStress`](#problemsavestress).
- `index` - stress index, 1..1000
- `scriptPattern` - generator script pattern
- `solutionNames` - list of solution names, including the main correct solution
- `timeLimit` - time limit of a solution run, ms
- `memoryLimit` - memory limit of a solution run, MB
- `totalTimeLimit` - duration of the stress run, ms
- `testset` - testset context for validators (absent if not set)
- `group` - test group context for validators (absent if not set)
- `ignoreValidators` - boolean, whether the problem validator and the extra validators are disabled
- `description` - stress description, may be empty
- `run` - [StressRun](#stressrun) object with the latest run of the current version of the stress; absent if the stress has not been run since its last save or the run was cancelled

### StressRun
Represents the latest run of a stress.
- `status` - PENDING/RUNNING/FINISHED. `RUNNING` includes waiting in queues; the statistics is written only when the run finishes.
- `verdict` - only for `FINISHED`:
    - `OK` - the stress ran normally. `countertest` is present if a solution failed on a generated test; if it is absent, nothing was found within `totalTimeLimit`, which doesn't prove that the solutions are correct.
    - `FAILED` - the run itself failed (generator, validation of a generated test, the main solution and so on), see `comment`; `countertest` may contain the test on which it happened.
    - `CRASHED` - an unexpected failure, see `comment`.

  Use `countertest`, not `verdict`, to find out whether a countertest was found.
- `comment` - comment of the run (may be absent)
- `judgedTestCount` - number of judged tests, only for `FINISHED`
- `maxConsumedTime` - maximal consumed time of a solution run, ms, only for `FINISHED`
- `maxConsumedMemory` - maximal consumed memory of a solution run, bytes, only for `FINISHED`; the counters may be zero after an early failure
- `countertest` - [StressCountertest](#stresscountertest) object (may be absent)

Example `problem.stresses` response:

```json
{
  "status": "OK",
  "result": [
    {
      "index": 1,
      "scriptPattern": "gen 10 [5..100] abacaba",
      "solutionNames": ["main.cpp", "wa.cpp"],
      "timeLimit": 2000,
      "memoryLimit": 256,
      "totalTimeLimit": 60000,
      "ignoreValidators": false,
      "description": "small random tests",
      "run": {
        "status": "FINISHED",
        "verdict": "OK",
        "judgedTestCount": 412,
        "maxConsumedTime": 31,
        "maxConsumedMemory": 4194304,
        "countertest": {
          "input": "57\n3 1 4 1 5 ...",
          "inputTruncated": true,
          "scriptLine": "gen 10 57 abacaba 2f8a91",
          "reports": [
            {"solutionName": "wa.cpp", "verdict": "WRONG_ANSWER", "consumedTime": 15, "consumedMemory": 2097152,
             "output": "12", "outputTruncated": false, "answer": "13", "answerTruncated": false,
             "comment": "wrong answer expected 13, found 12"}
          ]
        }
      }
    },
    {
      "index": 2,
      "scriptPattern": "gen 1000 [1..1000000000]",
      "solutionNames": ["main.cpp", "slow.cpp"],
      "timeLimit": 2000,
      "memoryLimit": 256,
      "totalTimeLimit": 30000,
      "testset": "tests",
      "ignoreValidators": false,
      "description": "",
      "run": {"status": "RUNNING"}
    }
  ]
}
```

### StressCountertest
Represents a countertest found by a stress run.
- `scriptLine` - generator command line with the random values substituted; [`problem.addStressCountertest`](#problemaddstresscountertest) adds a test with it
- `input` - test input, may be truncated; absent if the run failed before the input was received (for example, when a validator rejected the generated test)
- `inputTruncated` - boolean, whether `input` is truncated
- `reports` - list of [StressSolutionReport](#stresssolutionreport) objects for the solutions that failed this test (may include the main solution); may be empty

### StressSolutionReport
Represents the result of a solution on a countertest.
- `solutionName` - solution name
- `verdict` - WRONG_ANSWER, PRESENTATION_ERROR, TIME_LIMIT_EXCEEDED, MEMORY_LIMIT_EXCEEDED, IDLENESS_LIMIT_EXCEEDED, RUNTIME_ERROR, FAILED or CRASHED (the model also allows TIME_LIMIT_EXCEEDED_OR_ACCEPTED and TIME_LIMIT_EXCEEDED_OR_MEMORY_LIMIT_EXCEEDED)
- `consumedTime` - consumed time, ms
- `consumedMemory` - consumed memory, bytes
- `output` - output of the solution (may be absent or truncated)
- `outputTruncated` - boolean, whether `output` is truncated
- `answer` - answer of the main correct solution (may be absent or truncated)
- `answerTruncated` - boolean, whether `answer` is truncated
- `comment` - checker comment (may be absent)
