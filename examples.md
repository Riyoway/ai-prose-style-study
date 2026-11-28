# Worked edits in nine languages

These examples use fictional products and scenarios. Each revision keeps the facts supplied in its scenario. Adapt the wording to the audience and the product's own labels.

## English · CLI release note

The `report` command now supports JSON on standard output through `--format json`. Invalid input exits with code 2, as before.

**Draft**

> This update introduces a more flexible way to handle output formats, making the CLI easier to integrate into a wide range of workflows.

**Revision**

> Run `report --format json` to write JSON to standard output. Invalid input still exits with code 2.

The command tells readers exactly how to use the change. The existing exit code is useful to readers who maintain scripts.

## Japanese · Export error

The export failed because the selected folder is read-only. The user can choose a different folder and retry.

**Draft**

> ファイルの出力に失敗した場合は、保存先の設定をご確認いただくことが重要です。また、変更後に再度操作をお試しいただけます。

**Revision**

> 保存先に書き込めません。別のフォルダを選んで、もう一度書き出してください。

The revision names the failure and puts the recovery next to it. The polite ending fits a product message.

## Simplified Chinese · Help answer

In Usage, the date filter determines the contents of an export. The button is labeled 导出 CSV.

**Draft**

> 报表导出涉及多个环节。您可以根据需要前往相关页面进行操作，以便获得所需的文件。

**Revision**

> 在“用量”页面选择日期范围，然后点击“导出 CSV”。文件只包含所选日期的数据。

The exact page and button replace abstractions. A Traditional Chinese edition would use the product's localized terms for the same controls.

## Korean · Upload recovery

An upload paused when the network disconnected. The user can resume it after reconnecting.

**Draft**

> 요청을 원활하게 처리하려면 네트워크 연결 상태를 확인하는 것이 중요하며, 문제가 지속되는 경우 다시 시도해 주시기 바랍니다.

**Revision**

> 업로드가 멈췄습니다. 인터넷에 다시 연결한 뒤 ‘이어서 업로드’를 누르세요.

The editor preserves a polite register and turns a generic instruction into two actions the reader can perform.

## Spanish (Spain) · Publishing dialog

The session expired. The draft is saved. Signing in again lets the reader publish it.

**Draft**

> La gestión de la sesión es fundamental para garantizar una experiencia de publicación satisfactoria.

**Revision**

> Tu sesión ha caducado. El borrador está guardado. Vuelve a iniciar sesión para publicarlo.

The copy answers the reader's immediate concern about the draft. The second-person forms consistently address the reader as `tú`.

## French (France) · Maintenance notice

Exports will be paused on 12 March, from 22:00 to 22:30 Paris time. Readers can still open and view files.

**Draft**

> Dans le cadre de l’amélioration continue de nos services, la disponibilité de certaines fonctionnalités pourra être temporairement affectée.

**Revision**

> Les exports seront suspendus le 12 mars de 22 h à 22 h 30, heure de Paris. Vous pourrez consulter vos fichiers pendant la maintenance.

The notice gives a time window, states the affected operation, and confirms what readers can continue to do.

## German · Restore instructions

The operator must copy `settings.json` before starting a restore.

**Draft**

> Für die erfolgreiche Durchführung des Wiederherstellungsvorgangs ist die Erstellung einer Sicherungskopie erforderlich.

**Revision**

> Legen Sie vor der Wiederherstellung eine Kopie von `settings.json` an.

The revised sentence names the file and puts the action in the verb. It keeps the project's formal address.

## Brazilian Portuguese · Conversion help

The result appears in the Atividade tab. Baixar becomes available next to the file after conversion completes.

**Draft**

> Este novo fluxo proporciona uma experiência integrada e eficiente de acompanhamento do processamento.

**Revision**

> Abra a aba Atividade. Quando a conversão terminar, o botão Baixar aparece ao lado do arquivo.

The text gives a place to look and a completion signal. A Portugal edition can use its own established UI vocabulary for the same steps.

## Arabic · Sign-in error

A sign-in link expired. The sign-in page lets the user request a new link.

**Draft**

> لضمان تجربة استخدام سلسة، يُرجى اتباع الخطوات اللازمة لمعالجة المشكلة المتعلقة بالوصول إلى الحساب.

**Revision**

> انتهت صلاحية رابط تسجيل الدخول. اطلب رابطًا جديدًا من صفحة تسجيل الدخول.

The revision uses Modern Standard Arabic and identifies both the expired item and the place to recover. Where the product displays mixed-direction content, check the actual rendered line.

See the [evidence notes](evidence.md) for the studies that motivated these edits.
