# Jira Adapter — NACL Reference

This file is loaded automatically by salto-deploy and salto-explore when the workspace contains the `jira` adapter. It provides NACL element types, ID patterns, structural examples, and pitfalls specific to Jira (Cloud and Server/DC).

---

## Element Types and NACL ID Pattern

An element is **declared** as `jira.<type_name> <element_name> { ... }` and **referenced** as:

```
jira.<type_name>.instance.<element_name>
```

`<element_name>` is the element's name, case kept. A name made only of ASCII letters, digits and `_` is used as-is (`Story`), except that a name made only of digits gets a bare `@` (`2024` → `2024@`). Otherwise every character that is not an ASCII letter or digit (`_` too) becomes `_`, and an `@` suffix lists one code per replaced character, in order. When **all** the replaced characters are the same, the code is written only once:

- All the same: `Engineering Review` → `Engineering_Review@s`, `Waiting for Support` → `Waiting_for_Support@s` (not `@ss`).
- Not all the same, so every code is written: `Sales: Lead Workflow` → `Sales__Lead_Workflow@fss`, `Follow-up tasks` → `Follow_up_tasks@bs` (hyphen, space; not `@b` or `@s`).

Before you write a new id, write out the replaced characters in order, each with its code, then build the suffix: `Follow-up tasks` → `-` `b`, space `s` → not all the same → `Follow_up_tasks@bs`. A hyphen `-` is always `b`, even inside a word; only a space is `s`. A dash like `–` is not a hyphen: `a–b` → `a_b@_08211`. Then check the count: the suffix has one code per `_` in `<element_name>` (the part after `.instance.`) before the `@` (`zd` and `_00233` are one code each). The only exceptions: one code when all the replaced characters were the same (all spaces → `@s`), and no suffix when all of them were real `_`.

Codes: `s` space, `b` `-`, `f` `:`, `v` `.`, `d` `/`, `u` `_`, `t` `'`, `j` `(`, `k` `)`, `e` `&`, `a` `?`, `c` `\`, `g` `|`, `h` `[`, `i` `]`, `l` `!`, `m` `@`, `n` `#`, `o` `*`, `p` `%`, `q` `;`, `r` `"`, `w` `^`, `x` `<`, `y` `>`, `za` backtick, `zb` `~`, `zc` `$`, `zd` `,`, `ze` `+`. Any other character's code is `_` plus its 5-digit decimal UTF-16 code: `Café` → `Caf_@_00233`. Each UTF-16 unit counts as one character, so an emoji can become one or more `_` and codes (`✅ Done` → `__Done@_09989s`, `fire 🔥` → `fire___@s_55357_56613`).

Statuses and fields differ:

- **Status** ids are lowercased: `In Progress` → `jira.Status.instance.in_progress@s`.
- **Custom field** ids are `<name>__<type>__c`, escaped as one string: `Risk Score` (type `…:float`) → `jira.Field.instance.Risk_Score__float__c@suuuu`. Salto doesn't use `customfield_10001` as the element id.
- **System field** ids are `<name>__<type>`, with no `__c` (only custom fields end with `__c`). The type is the field's `schema.type`: `Assignee` → `jira.Field.instance.Assignee__user`, `Due date` → `jira.Field.instance.Due_date__date@suu`. A system field with no `schema` is just its name: `jira.Field.instance.Images`. Some fields that look built-in are custom fields, so they end with `__c`: `Sprint__gh_sprint__c@uubuu`, `Start_date__datepicker__c@suuuu`.

When in doubt, copy the id from an existing fetched element rather than deriving it: from the line that declares it (`jira.Project Sales_Ops@s {`) or from a reference to it. Never take an id from a file or folder name, because paths drop the `@` suffix (`Sales_Ops/Sales_Ops.nacl` declares `Sales_Ops@s`).

### Core element types

| NACL type name                  | Jira concept                                                            |
| ------------------------------- | ----------------------------------------------------------------------- |
| `Project`                       | Project                                                                 |
| `ProjectCategory`               | Project category                                                        |
| `ProjectRole`                   | Project role definition                                                 |
| `ProjectRoleMembership`         | Project role members: one user or group's roles in a project (opt-in)   |
| `IssueType`                     | Issue type                                                              |
| `IssueTypeScheme`               | Issue type scheme (which issue types a project allows)                  |
| `IssueTypeScreenScheme`         | Mapping of issue type → screen scheme                                   |
| `Screen`                        | Screen (which fields appear on a view)                                  |
| `ScreenScheme`                  | Screen scheme (mapping of screen → operation: view/create/edit)         |
| `WorkflowConfiguration`         | Workflow definition (statuses + transitions) — **Cloud**                |
| `Workflow`                      | Workflow definition (statuses + transitions) — **Server / DC**          |
| `WorkflowScheme`                | Mapping of issue type → workflow within a project                       |
| `Status`                        | Workflow status (e.g. To Do, In Progress, Done)                         |
| `StatusCategory`                | Status category (To Do, In Progress, Done) — referenced by `Status`     |
| `Priority`                      | Priority value                                                          |
| `Resolution`                    | Resolution value                                                        |
| `Field`                         | Custom field (any type — see subtypes)                                  |
| `FieldConfiguration`            | Field configuration (which fields are required / hidden per scheme)     |
| `FieldConfigurationScheme`      | Mapping of issue type → field configuration                             |
| `PermissionScheme`              | Permission scheme (holds the permission grants)                         |
| `NotificationScheme`            | Notification scheme                                                     |
| `SecurityScheme`                | Issue security scheme                                                   |
| `SecurityLevel`                 | Security level inside a security scheme                                 |
| `Group`                         | User group                                                              |
| `Filter`                        | Saved JQL filter                                                        |
| `Dashboard`                     | Dashboard                                                               |
| `Automation`                    | Automation rule                                                         |
| `Board`                         | Agile board                                                             |
| `CustomFieldContext`            | Context defining which projects + issue types a custom field applies to |
| `CustomFieldContextOption`      | Option of a select-list field, scoped to one `CustomFieldContext`       |
| `FieldContextOptionsOrder`      | Order of a context's options (must list every option)                   |
| `Webhook`                       | Webhook                                                                 |

---

## NACL Structure Examples

### Project

```nacl
jira.Project Platform {
  key = "PLAT"
  name = "Platform"
  projectTypeKey = "software"
  projectTemplateKey = "com.pyxis.greenhopper.jira:gh-scrum-template"
  leadAccountId = {
    id = "5b10ac8d82e05b22cc7d4ef5"
  }
  workflowScheme = jira.WorkflowScheme.instance.Engineering_Default@s
  issueTypeScheme = jira.IssueTypeScheme.instance.Engineering
  permissionScheme = jira.PermissionScheme.instance.Engineering_Permissions@s
  notificationScheme = jira.NotificationScheme.instance.Engineering
  description = "Platform team's project"
  url = "https://example.com/platform"
}
```

### Issue type

```nacl
jira.IssueType Story {
  name = "Story"
  description = "User-facing story"
  hierarchyLevel = 0
}
```

### Workflow (Cloud: `WorkflowConfiguration`)

Statuses are references to global `Status` elements. Transitions are a **map**, not a list, keyed `<name>__From__<from status>__<Type>` (the escaped form of `<name>::From: <from status>::<Type>`; initial transitions use `none`, global ones use `any status`).

- **Several source statuses:** the names are sorted by character code (so uppercase letters come before lowercase) and joined with `,`. `Reopen` from `Done` and `In Review` → `Reopen__From__Done_In_Review__Directed@fffszdsff`.
- **Loop transitions** (no `links` and no `toStatusReference`; on Server / DC, no `from` and no `to`) use `any status` and the type `Circular`, although their `type` is global: `Refresh__From__any_status__Circular@fffssff`.
- **Duplicate keys:** when transitions get the same key, each one gets `::1`, `::2`, … before escaping (`Approve__From__In_Review__Directed__1@fffssffff`), and fetch warns that they are not unique. Salto blocks deploying a workflow that has such keys ("Workflow transitions must be unique"), so before you change that workflow, rename the transitions in Jira so they are unique and fetch again.

```nacl
jira.WorkflowConfiguration Engineering_Review@s {
  scope = {
    type = "GLOBAL"
  }
  name = "Engineering Review"
  description = "Workflow with mandatory engineering review step"
  statuses = [
    {
      statusReference = jira.Status.instance.to_do@s
      name = "To Do"
    },
    {
      statusReference = jira.Status.instance.in_review@s
      name = "In Review"
    },
    {
      statusReference = jira.Status.instance.done
      name = "Done"
    },
  ]
  transitions = {
    Create__From__none__Initial@fffsff = {
      type = "INITIAL"
      toStatusReference = jira.Status.instance.to_do@s
      name = "Create"
    }
    Start_review__From__To_Do__Directed@sfffssff = {
      type = "DIRECTED"
      toStatusReference = jira.Status.instance.in_review@s
      links = [
        {
          fromStatusReference = jira.Status.instance.to_do@s
        },
      ]
      name = "Start review"
    }
    Complete__From__In_Review__Directed@fffssff = {
      type = "DIRECTED"
      toStatusReference = jira.Status.instance.done
      links = [
        {
          fromStatusReference = jira.Status.instance.in_review@s
        },
      ]
      name = "Complete"
    }
  }
}
```

**Server / DC** uses `jira.Workflow` with the same transition map but different field names: statuses are `{ id = jira.Status.instance.<status>, name = "..." }`, a transition's target is `to`, its sources are `from = [{ id = jira.Status.instance.<status> }]`, and `type` is lowercase (`"initial"`, `"global"`, and `"common"` or `"ordinary"` for directed transitions).

A status's category belongs to the `Status` element, not the workflow:

```nacl
jira.Status in_review@s {
  name = "In Review"
  statusCategory = jira.StatusCategory.instance.In_Progress@s
}
```

### Custom field

```nacl
jira.Field Risk_Score__float__c@suuuu {
  name = "Risk Score"
  type = "com.atlassian.jira.plugin.system.customfieldtypes:float"
  description = "1.0 – 10.0 risk rating"
  searcherKey = "com.atlassian.jira.plugin.system.customfieldtypes:exactnumber"
}
```

### Permission scheme

```nacl
jira.PermissionScheme Engineering_Permissions@s {
  name = "Engineering Permissions"
  description = "Default permissions for engineering projects"
  permissions = [
    {
      permission = "ADMINISTER_PROJECTS"
      holder = { type = "projectRole", parameter = jira.ProjectRole.instance.Administrators }
    },
    {
      permission = "EDIT_ISSUES"
      holder = { type = "projectRole", parameter = jira.ProjectRole.instance.Developers }
    },
  ]
}
```

### Project role members (`ProjectRoleMembership`)

Opt-in, on Cloud and Server / DC: set `enableProjectRoleMemberships = true` under `fetch` in `salto.config/adapters/jira/jira.nacl`, then fetch. If you can't edit that file (for example, the environment is managed in Salto), ask the user to turn the option on. Deploying these elements also needs the flag. Each element is one user or one group in one project, with every role it holds there. The files are in the project's folder, under `projectRoleMemberships/`.

```nacl
jira.ProjectRoleMembership Platform_5b10ac8d82e05b22cc7d4ef5 {
  accountId = {
    id = "5b10ac8d82e05b22cc7d4ef5"
    displayName = "Jane Doe"
  }
  roles = [
    jira.ProjectRole.instance.Administrators,
    jira.ProjectRole.instance.Developers,
  ]
  _parent = [
    jira.Project.instance.Platform,
  ]
  _alias = "Jane Doe (PLAT)"
}

jira.ProjectRoleMembership Platform_group_platform_team@uub {
  group = jira.Group.instance.platform_team@b
  roles = [
    jira.ProjectRole.instance.Developers,
  ]
  _parent = [
    jira.Project.instance.Platform,
  ]
  _alias = "platform-team (PLAT)"
}
```

- Set exactly one of `accountId` (a user; `id` is the account id on Cloud and the username on Server / DC) or `group` (a `Group` reference; a fetched `group` can also be a plain name string, so leave it as it is).
- The element id starts from the project's element id with the `@` escaping undone (`Sales_Ops@s` → `Sales Ops`). Add `_<account id or username>` or `_group_<group name>`, then escape the whole string again: `Sales_Ops_5b10ac8d82e05b22cc7d4ef5@su`, `Sales_Ops_group_platform_team@suub`. `<group name>` is the group's name in Jira, which can differ from its `Group` element id, so copy existing ids when you can.
- `roles` must hold at least one `ProjectRole` reference, and not `atlassian-addons-project-access`. To move a member between roles, edit `roles`. To remove a member from the project, delete the element. A membership can't move to another project.
- Members are fetched only for company-managed projects. Team-managed projects and app users (such as Automation for Jira) are skipped. On Cloud, if fetch can't read the user list, it keeps app users and shows a warning.
- If fetch can't read the roles of every project (or `Project` or `ProjectRole` is excluded), it keeps all existing membership elements and shows a warning. Removals made in Jira show up only after a fully successful fetch.
- Turning the flag off removes these elements from the workspace on the next fetch. Nothing is deleted in Jira.

---

## Common Change Patterns

### Adding a custom field

1. Create `jira.Field <name>__<type>__c { ... }` (see the naming rules above). Don't set an `id`; Jira assigns the `customfield_<n>` id on deploy.
2. Required: `name`, `type` (the full plugin-prefixed key, e.g. `com.atlassian.jira.plugin.system.customfieldtypes:textfield`).
3. **A custom field is not visible anywhere until you also create a `CustomFieldContext`** binding it to the relevant projects + issue types. Without a context, the field exists but doesn't appear on any screen.
4. If the field should be on existing screens, also update the appropriate `Screen` elements to include it.
5. For select-list fields, options are separate `jira.CustomFieldContextOption` elements, each with `value`, `disabled` and `_parent = [jira.CustomFieldContext.instance.<context>]`. Options are scoped per context, not per field. Each context also has one `jira.FieldContextOptionsOrder` element (`_parent` = the context) whose `options` list must reference every option; otherwise Salto blocks the deploy.

### Adding a project

1. Create `jira.Project <project name> { ... }` (the element id comes from the project's name, not its key). The `key` field holds the Jira project key (uppercase, 2–10 chars).
2. **Reference, don't inline, all schemes** — `workflowScheme`, `issueTypeScheme`, `permissionScheme`, `notificationScheme`, `fieldConfigurationScheme` should all be references to existing scheme elements. Creating a project that references not-yet-existing schemes makes Salto's planner unhappy.
3. The project lead is `leadAccountId = { id = "<accountId>" }` (Cloud account id; on Server / DC, the username). Jira rejects projects without a valid lead.
4. After create, the project shows up in subsequent fetches with auto-generated stuff (default board, default issue type screen scheme bindings). Don't try to predict these in your NACL — let the post-deployment fetch surface them.

### Adding a filter

1. Create `jira.Filter <filter name> { ... }`: the element id comes from the filter's `name`, escaped as above. Set `name` and `jql` (a template, see **References and IDs**).
2. Leave out `owner` unless the user names one. Jira makes the Jira user that Salto deploys with the owner (not the person who asked), and the next fetch adds it. Don't copy `owner` from another filter: that gives the new filter to another person.

### Modifying a workflow

Workflows are the most fragile element type in Jira. Adding a status or transition typically requires:

1. Modifying the workflow itself (`WorkflowConfiguration` on Cloud, `Workflow` on Server / DC).
2. Updating the `Screen` for the transition (if it has a custom screen).
3. Confirming the new status exists at the top level (`jira.Status.instance.<status_id>`, lowercased; statuses are global, not per-workflow).
4. Setting the new status's category on the `Status` element: `statusCategory = jira.StatusCategory.instance.To_Do@s`, `In_Progress@s` or `Done`.

The Jira backend is strict about workflow correctness. A workflow with an unreachable status or a transition to a non-existent status will be rejected.

### Renaming a status

You can't truly rename a status in Jira — the rename is treated as add+remove. To avoid orphan transitions:

1. Add the new status.
2. Update all transitions to point to the new status.
3. Update all workflows to use the new status.
4. Remove the old status (only after every workflow has been migrated).

Salto's planner may collapse these into a single planItem if you do them in one change — review the detailedChanges carefully.

---

## References and IDs

**Use NACL references for cross-element pointers:**

```nacl
# Correct
workflowScheme = jira.WorkflowScheme.instance.Engineering_Default@s

# Wrong — string lookup won't survive a rename
workflowScheme = "Engineering Default"
```

**Fields inside JQL and automations are references too**, not `"customfield_10042"` strings. Keep that form when editing:

- JQL (for example a `Filter`'s `jql` or a `Board`'s `subQuery`) is stored as a template, `ORDER BY` included. Salto lowercases each field token and matches it to field ids first. A match becomes `${ jira.Field.instance.<field> }` with no `.name`: most system fields (`project`, `status`, `created` or `Created`, `duedate`), and `cf[10042]` → `cf[${ jira.Field.instance.<field> }]`. An id with capitals, like `fixVersions`, never matches and stays plain text (its name, for example `"Fix versions"` on Cloud, does match; the JQL alias `fixVersion` also stays plain text). Otherwise a field name becomes `${ jira.Field.instance.<field>.name }`: custom fields (`"Risk Score"`) and system fields written by name (`"Due date"`). Values such as projects and statuses become references too. `project = PLAT AND "Risk Score" > 5 AND status != Done ORDER BY created DESC` is stored as:

  ```nacl
  jql = "${ jira.Field.instance.Project__project } = ${ jira.Project.instance.Platform.key } AND \"${ jira.Field.instance.Risk_Score__float__c@suuuu.name }\" > 5 AND ${ jira.Field.instance.Status__status } != ${ jira.Status.instance.done.name } ORDER BY ${ jira.Field.instance.Created__datetime } DESC"
  ```

- In automations, a field selector's `value` is a `Field` reference, or `jira.Field.instance.<field>.name` when the rule stores the field's name:

  ```nacl
  field = {
    type = "ID"
    value = jira.Field.instance.Risk_Score__float__c@suuuu
  }
  ```

  Smart values use the same references: `{{issue.${ jira.Field.instance.Risk_Score__float__c@suuuu.name }}}` by name, or `{{issue.${ jira.Field.instance.Risk_Score__float__c@suuuu }}}` by id.

A raw `customfield_10042` or field name means Salto couldn't match it, for example because the field isn't fetched or two fields have that name (for JQL and smart values, fetch warns about the second case). JQL and smart values also stay plain text when the workspace sets `fetch.parseTemplateExpressions = false`. Plain strings aren't tracked by Salto's reference graph.

---

## Validation Pitfalls

**Status category** — a status belongs to To Do, In Progress or Done (Jira keys `new`, `indeterminate`, `done`). In NACL a `Status` references the `StatusCategory` element (`To_Do@s`, `In_Progress@s` or `Done`) rather than using these strings.

**Workflow scheme draft vs. published** — Jira maintains a draft of any scheme that's been modified but not yet published to projects. Salto deploys to the published version directly; if a draft exists, the deploy may fail with "scheme has a draft". Discard the draft in the Jira UI before deploying.

**Custom field type strings are plugin-prefixed** — `text`, `select`, `number`, etc. are NOT valid `type` values. The actual values look like `com.atlassian.jira.plugin.system.customfieldtypes:textfield`. Reuse types from existing fields if unsure.

**Project key length** — Jira project keys are 2–10 uppercase chars (some Cloud orgs allow letters/digits). Don't change keys after project creation; the rename is not supported by the API.

**Permission grants for project roles vs. users** — `holder.type` must be one of `user`, `group`, `projectRole`, `applicationRole`, `reporter`, `currentAssignee`, etc. Mismatched holder types are a common deploy error.

**Cloud vs. Server / DC differences** — workflows are `WorkflowConfiguration` on Cloud and `Workflow` on Server / DC, with different field names (see the Workflow example). If the source env is Cloud and target is Server (or vice versa), filter the diff carefully — most cross-deploy attempts fail at the type level.

**Boards are agile-only** — they require Jira Software (not just Jira Core). Don't expect them on a Service Desk-only env.

---

## Deploy Considerations

- **Order matters across schemes** — Jira's API enforces dependency ordering: you cannot reference a workflow scheme from a project until the workflow scheme exists. Salto's planner usually handles this within a single deploy, but cross-deploy edits (e.g. delete workflow scheme in one PR, delete its project in another) can race.

- **Atlassian Cloud rate limits** — Cloud REST APIs are aggressively rate-limited. Bulk changes (dozens of automations, large permission scheme rewrites) can stall. Salto retries with backoff; if you see deploys taking 10+ minutes, that's likely rate-limiting, not Salto being slow.

- **Workflow editing requires inactive projects** — modifying an active workflow with running issues in transition is restricted. Many workflow changes need the workflow's projects to be temporarily quiesced; review the deploy output for "active issues" warnings.

- **Audit log signal** — Atlassian Cloud's audit log captures every change Salto makes. The "deployed by" user is whoever's API token Salto used. Tag your `SALTO_API_TOKEN` user appropriately if compliance is sensitive.

- **Server / DC quirks** — older Jira Server / Data Center versions return slightly different field shapes than Cloud. Don't assume the same NACL deploys cleanly to both; verify against each target env's adapter version.
