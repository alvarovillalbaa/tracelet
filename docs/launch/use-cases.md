# Five tasks for Tracelet

Start on a **single page with synthetic data**. Visible content appears in the video, including text on screen. Close private tabs or panels before recording. Editing a task never redacts video. The [standalone example](index.html) uses a simulated board and records nothing.

## 1. Reopen a project view each morning

In the offline example, approve **Open filters**, choose **Atlas** and approve each remaining action. Confirm that only Atlas remains. With the [extension](../../README.md#install), record equivalent controls that stay on one page. Provide each field value during replay and check the final view manually.

## 2. Document a repeatable support investigation

Record a synthetic issue dashboard while opening a filter and expanding a row. Stop before navigation. In the workspace remove irrelevant clicks, clarify the checklist labels and export Markdown. Check that a teammate can follow the steps without private field values. Share video only after reviewing every visible frame.

## 3. Reproduce a single-page UI bug

Capture the shortest failing path on a test fixture. Stop after the failing control, then compare the timestamped step list with the video. Export the workflow and WebM separately. Annotate the expected outcome in the issue so a dispatched click is distinguishable from a successful page response.

## 4. Detect a changed control before replay

In the demo, select **Simulate a changed target label**. Approval becomes unavailable. On the real site, bind the original page again through the toolbar and verify the target. Re-record a changed action or handle it manually if the control is now ambiguous, sensitive or unsupported.

## 5. Move a reviewed task to a second Chrome profile

Export the task JSON, import it in the new profile and inspect the site, target and action order. Rebind the tab and approve steps individually. Supply the new replay values locally. The JSON is a workflow, so back up any required video separately before deleting the original recording.

See the [capture and replay boundaries](../spec.md) for recording limits and the behavior of partial sessions.
