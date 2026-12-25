**Title:** "Open Link in Workspace" sends the link to the workspace rule's workspace instead of the one I picked

**Version:** Vivaldi 8.3.4191.52 (worked on the stable build I had in October 2026)
**OS:** macOS 26.6.2 (build 25G83)

**Summary:** When I open a link in a specific workspace on purpose, a workspace rule that matches its URL takes it away and sends it to the rule's workspace. Vivaldi's own "Open Link in Workspace" menu passes `ignoreLinkRouting: true` for exactly this case (`newTab(..., {ignoreLinkRouting: true})` in `bundle.js`), but on this build the flag has no effect. Extensions calling `chrome.tabs.create({ignoreLinkRouting: true})` hit the same problem.

**Steps to reproduce (UI):**
1. Settings → Workspaces → add a rule: URL contains `uw.edu` → workspace **Work**.
2. Have workspaces **Work**, **Tech** and **Home**. Open a page in **Tech** that contains a link to a `uw.edu` address.
3. Right-click the link → **Open Link in Workspace** → **Home**.

**Expected:** The link opens in Home, the workspace I chose.

**Actual:** It ends up in Work, the workspace the rule names.

**Steps to reproduce (extension API):**
1. Settings → Workspaces → add a rule: URL contains `washington.edu` → workspace **Work**.
2. Have a window showing workspace **Work** and a second window showing workspace **Tech**.
3. In the browser UI's DevTools console (or any code that can call the tabs API), run:
   ```js
   chrome.tabs.create({ windowId: <Tech window id>, url: "https://www.washington.edu/", active: false, ignoreLinkRouting: true })
   ```
4. Wait about one second and look at where the tab is.

**Expected:** The tab stays in the Tech window, in the Tech workspace, because `ignoreLinkRouting: true` was passed.

**Actual:** The tab starts out in the Tech window, tagged Tech. About 0.3 to 0.7 s later, when its URL commits, it is either moved to the Work window or left in the Tech window but retagged to Work. Either way it's gone from Tech's tab bar. Passing the newer `workspaceId` property to `tabs.create` as well changes nothing.

**Notes:**
- A tab that is moved instead (`vivaldi.tabsPrivate.move` with a `workspaceId`) is not affected, because nothing navigates. That's the workaround I'm using in an extension.
- The same `ignoreLinkRouting: true` call kept tabs in place in October 2026, so this looks like a regression.

Happy to provide more detail or test a fix if useful.
