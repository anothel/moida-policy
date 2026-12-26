# Moida Privacy Policy

Effective date: December 26, 2026

Moida (the "app") is a calendar-based household ledger that works only on your device.

## 1. Information we collect
We **do not collect** any information about you. The app has no server, no account or sign-in, no ads, no analytics and no crash reporting, and it has no internet permission.

## 2. Information stored on your device
Entries (amount, date, shop, memo and the tags in it), accounts and cards (including account memos and card spending targets), categories, recurring records, budgets, goals, settings, and records imported from another app with their import history (file name, counts) are stored in a database on your device. The app does not send this information to us or anywhere else itself (it has no internet permission). It can still be stored outside your device through Android Auto Backup, device-to-device transfer, or a backup file you create, as described in section 6. A file you pick to import is used only to read its contents, and the app does not keep it. If you pick a file from cloud storage, that storage app may download it.

The app lock settings (PIN, whether biometrics are used, lock timeout and similar) and the notification shortcut setting are stored on the device separately from the database and are in none of the backups in section 6. The PIN is stored only as a salted hash, never as the digits. Biometric unlock uses the device's system feature; the app never receives or stores fingerprint or face data.

## 3. Permissions the app asks for
- **Notifications (Android 13 and later):** asked only when you turn on the notification shortcut in the app's settings. That notification has record and paste buttons and never shows amounts.
- **Run after boot:** used only to show the notification shortcut again (if it is on) and refresh the home-screen widget after the device restarts. You are not asked for this one.

The app does not access SMS, contacts, location, the camera or other apps' notifications.

## 4. Home-screen widget
The large "quick entry" widget shows today's and this month's spending totals on your home screen. With the app lock on, it shows a lock notice instead of amounts. The small widget has buttons only. The widget is built only from data on the device. The 문자 담기 widget and quick-settings tile never show amounts, and the count of messages waiting in the 문자함 may show even when the app lock is on. Tapping the count opens the 문자함; tapping the 문자 담기 button or tile reads the copied message once, as in section 5. After you tap 문자 담기, a result card briefly shows the shop and the amount. With the app lock on, both are hidden.

## 5. Pasted, shared or captured card messages
A card message you paste yourself, send to the app from another app's share menu, or capture with 문자 담기 is read on your device only to find the amount, date, shop, card name and whether it is a cancellation or a decline, and to match it to your own payment methods. If your device is locked, tapping the tile asks you to unlock it first. When the 문자 담기 window gains focus, the app reads the first clipboard item once, if it is text. This is the only time the app reads the clipboard; pasting means you paste into the input field yourself. The app does not monitor the clipboard or automatically read SMS or notifications.

With the app lock on, the parsed result can still be saved as a candidate in the 문자함, but you must unlock the app to confirm it as a transaction. The full original message is not stored in the ledger database or in backups; only the parsed result is kept as a candidate entry. Some words from the message can remain in it, for example as part of the shop name. A message with no amount is not saved as a candidate. A duplicate stays in the 문자함 with a warning, and capturing a message does not confirm it as an expense. Android may keep shared text on your device temporarily until the app has processed it.

## 6. Backup
The app's ledger database is covered by Android Auto Backup and device-to-device transfer, including inbox candidates and the deleted records described in section 8. Other app files (the lock and notification settings in section 2, temporary files, the safety copy below) are not included. Auto Backup goes to your own Google account and is managed by Google. We cannot access it. You can turn it off in your device settings.

The app's backup feature writes an **unencrypted** backup file to a location you choose in the system file picker. That file may include the ledger database, including inbox candidates and the deleted records described in section 8, and you decide where it is stored and look after it. A restore from a backup file only reads a file you pick. Normally, it leaves one safety copy of your previous records on the device (not part of Auto Backup), which you can use to undo the restore. The copy is deleted when you undo the restore or when your next manual backup succeeds, and another restore replaces it. We never receive your backup file.

## 7. Sharing
We hold no data, so nothing is shared with or handed to third parties.

## 8. Deletion
When you delete a transaction, account, goal or budget in the app, it disappears from your screens and totals, but its contents and change history can remain in the database on your device and can be included in backups. The parsed result of a card message you confirmed as a transaction also remains. Deleting a candidate that is still waiting in the 문자함 removes that candidate from the database; it does not affect already confirmed entries or earlier backups.

Uninstalling the app deletes its data on the device. Backup files you saved elsewhere stay; delete them yourself. Auto Backup data in your Google account can be deleted in your Google account settings.

## 9. Children
The app collects no information from anyone, of any age.

## 10. Changes
Changes are posted on this page with a new effective date.

## 11. Contact
anothel1@naver.com
