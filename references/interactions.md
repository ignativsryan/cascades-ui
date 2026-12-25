# Interaction reference

Page references follow BlackBerry 10 UI Guidelines, March 2015.

## Forms and controls (pp. 57–61, 82–85, 89–90, 103–109)

- Focus the intended field when typing is the main task. In a reading-first chat thread, wait for a tap. If a form starts with a non-text control, avoid jumping past it. Match the keyboard to the input, advance with Enter and scroll the next field into view. Avoid word prediction for names, phone numbers and passwords.
- Group related fields. Preselect useful defaults and reveal dependent fields after the controlling choice. Accept common input formats. Keep required positive actions disabled until validation passes.
- Pick a dropdown for one choice from a long list, an inline picker for two or three linked sets such as date parts, radio buttons for more than two mutually exclusive options, checkboxes for independent choices, and toggles for two states. Label a toggle with its state. Make the entire checkbox or radio row tappable.
- Use short verb labels on buttons. Never make a destructive action the default. Use section headers for named groups and dividers for simple separation. Show list text while images load.
- Keep settings shallow, ideally within two levels. Show important settings first, group related ones, and save implicitly. Use the title bar for context and the action bar for Back.

## Feedback, recovery and persistence (pp. 73–75, 86–102, 111–114)

| Situation | Response |
| --- | --- |
| Empty collection | Explain the absence and offer a relevant first action, such as creating an item or syncing. |
| Press or hold | Highlight a pressed control. Cancel its highlight on exit or list scroll. Keep a dragged slider highlighted until release. Progressively highlight a held item before opening its context menu. |
| Wait over three seconds | Show determinate progress for known work or activity for unknown duration. Prefer an inline indicator. Block interaction only when work must finish first. |
| Invalid input | Explain the fix near the affected field as early as practical. Keep non-confidential input. Avoid blame. |
| Brief feedback without a suitable inline location | Show a one-line toast near the action for about three seconds. Reserve buttons in toasts for undoing deletion. |
| Required decision | Give the dialog a short title, at most two sentences and specific verb buttons in a consistent horizontal order. |
| Ordinary edit | Save on leaving and reflect the change on the originating screen. For costly work such as a draft, provide explicit choices to prevent loss. |
| Delete, remove or reset | Confirm critical losses such as an account removal or reset. Offer Undo for important recoverable items. Skip confirmation for easy-to-reproduce changes. Keep Delete at the bottom of the relevant menu and Reset in Settings. |

## Notifications and other apps (pp. 61–72)

Use an icon badge for an occasional update, Hub messages for communications and the Hub notification list for significant non-message events. Clear obsolete notices. Reserve interruption for time-critical events such as alarms. Keep local feedback inside the task.

To let people finish a related task without switching apps, use a previewer for viewing, a composer for creating or a picker for selecting. The latter two use a sheet. On other platforms, map the intent to the host's available preview, share or selection flow.
