---
name: spot-os-design
description: The Spot OS design language ("Classic", Notion-style) - tokens, components, layout, motion and copy rules. Use for any Spot OS work that people will see - building or changing a page, component, dialog, table, chart, empty state or piece of UI copy, reviewing or polishing existing UI, or making a mockup, HTML page or other app that should look like Spot OS. Also use when asked to show or explain the Spot OS design system.
---

# Spot OS design

Spot OS looks like a calm Notion workspace: white pages, warm near-black text, hairlines made of transparent ink, one blue accent, muted pastel tags, small radii, and almost no decoration. New UI should look like it was always there.

This look is settled. When a general design skill or habit pulls toward something bolder (display fonts, gradients, big cards, more colour), this skill wins.

## What's here

- [design-system.md](design-system.md): the full spec with exact values. Read the sections for what you're building: §2 tokens, §3 type, §4 spacing and elevation, §5 layout, §6 components, §9 motion, §10 interaction, §11 copy.
- [showcase.html](showcase.html): every core component on one page, with theme, palette and typeface switches. Open it in a browser to see the language. It loads the app's real stylesheet, so keep it inside the repo.

## Working in the Spot OS app

1. **Find the closest existing screen first** and match its structure. Read it before writing markup.
2. **Reuse components** from the table below. Write a new one only when nothing fits, and build it from the same tokens.
3. **Use token classes**: `bg-bg`, `bg-subtle`, `bg-hover`, `bg-active`, `text-fg`, `text-fg-2`, `text-fg-3`, `border-line`, `bg-accent`, `text-danger`, `shadow-menu`. Never Tailwind's own colours (`gray-200`, `blue-500`) or raw hex: they break dark mode and the colour palettes.
4. **Check the result** in light and dark, at phone width (375px), and with empty and long content.

| Need | Use | From `src/components/` |
|---|---|---|
| Page frame, title | `Page`, `PageTitle` | `shell/page` |
| Button, icon button | `Button` (primary, secondary, ghost, danger), `IconButton` | `ui/button` |
| Text entry | `TextInput`, `AutoTextarea`, `EditableText`, `MentionTextarea` | `ui/input`, `ui/mention-textarea` |
| On/off | `Checkbox`, `Toggle` | `ui/input` |
| Category, status | `Tag`, `StatusTag`, `Dot` | `ui/tag` |
| People | `Avatar`, `PersonChip`, `AvatarStack` | `ui/avatar` |
| Editable properties | `PropertyRow`, `OptionField`, `PersonField`, `PeopleField`, `DateField`, `ProjectField`, `MilestoneField`, `TagsField` | `ui/fields`, `ui/tags-field` |
| Menu, dropdown, searchable list | `Popover` + `usePopover`, `MenuList`, `MenuItem`, `Picker` | `ui/popover`, `ui/menu`, `ui/picker` |
| Modal, confirmation | `Dialog`, `useConfirm` | `ui/dialog`, `ui/confirm` |
| Record detail without leaving the list | `SidePeek` | `ui/side-peek` |
| Feedback, undo | `useToast` | `ui/toast` |
| Switching views, page sections | `ViewTabs`, `UnderlineTabs` | `ui/tabs` |
| Sorting | `SortHead`, `SortMenu` | `ui/sort` |
| Section label, empty, loading | `SectionHeading`, `EmptyState`, `Skeleton` | `ui/misc` |
| Note, progress, shortcut | `Callout`, `ProgressBar`, `Kbd` | `ui/misc` |
| Figures, column chart | `StatRow`, `BarChart` | `insights/stat-row`, `insights/bar-chart` |
| Settings | `SettingsSection`, `SettingsRow` | `settings/settings-ui` |

Status, priority and type colours come from `src/lib/constants.ts`. Don't pick new ones per screen. Icons are Lucide.

Hide or disable editing controls for view-only members (`canEdit` from `useWorkspace()`).

## Working outside the app

For a mockup, HTML page or another app, copy the token block from design-system.md §2, then follow the same rules. §14 is a short prompt to give another AI builder.

## The rules that matter most

- **Flat pages.** Separate things with space, hairlines and text levels. Only floating things (menus, dialogs, toasts, the quick add button) get real shadows; board cards get the faint one in §4.
- **Outlines are rings**: `shadow-[inset_0_0_0_1px_var(--border-strong)]`. They don't shift layout.
- **One accent.** Use it for primary actions, focus, selection and today, not decoration. Aim for one primary button per view.
- **Text has three levels**: `text-fg` for content, `text-fg-2` for labels, `text-fg-3` for hints and empty values. `text-fg-3` is faint, so never put something people must read in it.
- **Small type.** 14px body, 13px secondary, 12px meta. Only the page title is large. Add `tabular` to dates, counts and money.
- **Compact controls.** 28px or 32px tall with a 6px radius. Cards are 8px; dialogs and section cards are 12px.
- **Edit in place.** Values look like text, fill softly on hover, and open an editor on click. Open records in a side peek.
- **Undo over asking.** Reversible actions get a toast with Undo. Only permanent deletion gets `useConfirm`.
- **Quiet motion.** Use `anim-fade`, `anim-pop` and `anim-peek`. Nothing bounces, and closing is instant.
- **Plain copy.** Sentence case, short and friendly: "No results", "Due this week". A few older labels are uppercase; don't copy them.

## Keeping this current

When a change adds or alters a token, a shared component or a pattern, update design-system.md and showcase.html in the same commit. The code is the source of truth.
