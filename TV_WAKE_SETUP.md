# Turn on the TV for the adhan: setup from an Android phone

[English](#english) · [Deutsch](#deutsch) · [العربية](#العربية)

## English

Azan Times can turn on your TV at prayer time. Fire TV needs a one-time setup for this. You can do it with an Android phone in about 10 minutes, without a computer.

This feature is experimental and does not work with every TV. Without this setup, the adhan still plays when the TV is on.

### You need
- Azan Times 0.2.0 or newer on your Fire TV. Check it under **Explore → About & Contact**.
- An Android phone on the same Wi-Fi as the Fire TV.
- HDMI-CEC turned on in the settings of your TV and your Fire TV. TV makers often use their own name for it, such as Anynet+ (Samsung) or Simplink (LG).

### 1. Prepare the Fire TV
1. Open **Settings → My Fire TV → About**. On some models, My Fire TV is called **Device & Software**.
2. If you do not see **Developer Options** under My Fire TV, select the device name under About and press OK 7 times.
3. Under **My Fire TV → Developer Options**, turn on **ADB Debugging**.
4. Open **My Fire TV → About → Network** and write down the **IP address**, for example `192.168.1.20`.

### 2. Connect the phone
1. Install **Remote ADB Shell** by Cameron Gutman from Google Play.
2. Enter the IP address of your Fire TV and the port `5555`, then connect.
3. Your TV asks whether to allow debugging. Choose **OK**. If you do not see the question, connect again.

### 3. Run the command
Copy this whole line, paste it into the app and send it:

```
s=com.aljasemtech.azantimes/com.aljasemtech.azantimes.TvHomeService; c=$(settings get secure enabled_accessibility_services); case "$c" in *$s*) ;; null|"") c=$s;; *) c=$c:$s;; esac; settings put secure enabled_accessibility_services "$c"; settings put secure accessibility_enabled 1; echo DONE
```

The answer must end with `DONE`. The command only turns on the part of Azan Times that switches on the TV. Other apps' accessibility services stay as they are.

### 4. Turn it on in Azan Times and test
1. Open **Settings** in Azan Times and turn on **Auto-play Azan for selected prayers**.
2. Turn on **Turn on the TV when it is off**, select your prayers and save.
3. Open Settings again, choose **Test in 2 minutes** and turn off the TV.
4. The TV should turn on after about 2 minutes. The adhan starts up to 30 seconds later. Press Back or OK to stop it.

### 5. Turn ADB Debugging off again
Go back to **Developer Options** and turn **ADB Debugging** off. You no longer need it, and your Fire TV is safer without it.

### If it does not work
- **No connection:** check that both devices are on the same Wi-Fi and that ADB Debugging is on. Guest Wi-Fi often blocks connections between devices.
- **The TV stays off:** check HDMI-CEC on the TV and the Fire TV. Connect the Fire TV Stick to its own power adapter, not to the TV's USB port.
- **It stopped working:** if you force-stop Azan Times, clear its data or reinstall it, repeat steps 1 to 3.

---

## Deutsch

Azan Times kann deinen Fernseher zur Gebetszeit einschalten. Dafür braucht Fire TV eine einmalige Einrichtung. Sie dauert mit einem Android-Handy etwa 10 Minuten, ein Computer ist nicht nötig.

Die Funktion ist experimentell und klappt nicht mit jedem Fernseher. Auch ohne diese Einrichtung wird der Adhan abgespielt, wenn der Fernseher an ist.

### Du brauchst
- Azan Times 0.2.0 oder neuer auf deinem Fire TV. Die Version steht unter **Entdecken → Info & Kontakt**.
- Ein Android-Handy im selben WLAN wie das Fire TV.
- HDMI-CEC, eingeschaltet am Fernseher und am Fire TV. Viele Hersteller nennen es anders, zum Beispiel Anynet+ (Samsung) oder Simplink (LG).

### 1. Fire TV vorbereiten
1. Öffne **Einstellungen → Mein Fire TV → Info**. Bei manchen Modellen heißt der Punkt **Geräte und Software**.
2. Falls unter Mein Fire TV keine **Entwickleroptionen** erscheinen, wähle unter Info den Gerätenamen aus und drücke 7-mal OK.
3. Schalte unter **Mein Fire TV → Entwickleroptionen** das **ADB-Debugging** ein.
4. Öffne **Mein Fire TV → Info → Netzwerk** und notiere die **IP-Adresse**, zum Beispiel `192.168.1.20`.

### 2. Handy verbinden
1. Installiere **Remote ADB Shell** von Cameron Gutman aus Google Play.
2. Gib die IP-Adresse deines Fire TV und den Port `5555` ein und verbinde dich.
3. Der Fernseher fragt, ob du das Debugging zulassen möchtest. Wähle **OK**. Falls die Frage nicht erscheint, verbinde dich noch einmal.

### 3. Befehl ausführen
Kopiere diese ganze Zeile, füge sie in der App ein und sende sie ab:

```
s=com.aljasemtech.azantimes/com.aljasemtech.azantimes.TvHomeService; c=$(settings get secure enabled_accessibility_services); case "$c" in *$s*) ;; null|"") c=$s;; *) c=$c:$s;; esac; settings put secure enabled_accessibility_services "$c"; settings put secure accessibility_enabled 1; echo DONE
```

Die Antwort muss mit `DONE` enden. Der Befehl schaltet nur den Teil von Azan Times ein, der den Fernseher einschaltet. Bedienungshilfen anderer Apps bleiben unverändert.

### 4. In Azan Times einschalten und testen
1. Öffne in Azan Times die **Einstellungen** und schalte **Adhan für ausgewählte Gebete automatisch abspielen** ein.
2. Schalte **Fernseher einschalten, wenn er aus ist** ein, wähle deine Gebete aus und speichere.
3. Öffne die Einstellungen noch einmal, wähle **In 2 Minuten testen** und schalte den Fernseher aus.
4. Nach etwa 2 Minuten sollte der Fernseher angehen. Der Adhan beginnt bis zu 30 Sekunden später. Mit Zurück oder OK stoppst du ihn.

### 5. ADB-Debugging wieder ausschalten
Schalte das **ADB-Debugging** in den **Entwickleroptionen** wieder aus. Du brauchst es nicht mehr, und dein Fire TV ist ohne es sicherer.

### Wenn es nicht klappt
- **Keine Verbindung:** Prüfe, ob beide Geräte im selben WLAN sind und ADB-Debugging an ist. Ein Gäste-WLAN blockiert oft Verbindungen zwischen Geräten.
- **Der Fernseher bleibt aus:** Prüfe HDMI-CEC am Fernseher und am Fire TV. Schließe den Fire TV Stick an sein eigenes Netzteil an, nicht an den USB-Anschluss des Fernsehers.
- **Es klappt nicht mehr:** Wenn du das Beenden von Azan Times erzwingst, die App-Daten löschst oder die App neu installierst, wiederhole die Schritte 1 bis 3.

---

## العربية

<div dir="rtl">

يستطيع تطبيق Azan Times تشغيل التلفاز عند دخول وقت الصلاة. يحتاج Fire TV لذلك إلى إعداد لمرة واحدة، ويمكنك إجراؤه بهاتف أندرويد في نحو 10 دقائق من دون حاسوب.

هذه الميزة تجريبية ولا تعمل مع كل تلفاز. ومن دون هذا الإعداد يُشغَّل الأذان أيضًا عندما يكون التلفاز قيد التشغيل.

### ما تحتاج إليه
- الإصدار 0.2.0 أو أحدث من Azan Times على جهاز Fire TV. تجد رقم الإصدار في **استكشف ← حول والتواصل**.
- هاتف أندرويد متصل بشبكة Wi-Fi نفسها التي يتصل بها Fire TV.
- تفعيل HDMI-CEC في إعدادات التلفاز وفي Fire TV. تسميه بعض الشركات باسم آخر، مثل Anynet+‎ (سامسونج) أو Simplink (إل جي).

### ١. تجهيز Fire TV
قد تظهر قوائم Fire TV بلغة أخرى، لذلك كُتبت أسماؤها هنا بالإنجليزية.

1. افتح <bdi>**Settings → My Fire TV → About**</bdi>. في بعض الأجهزة يكون الاسم <bdi>**Device & Software**</bdi>.
2. إذا لم يظهر خيار <bdi>**Developer Options**</bdi>، فحدد اسم الجهاز في صفحة About واضغط OK سبع مرات.
3. من <bdi>**My Fire TV → Developer Options**</bdi> فعّل <bdi>**ADB Debugging**</bdi>.
4. افتح <bdi>**My Fire TV → About → Network**</bdi> واكتب عنوان IP، مثل <bdi>`192.168.1.20`</bdi>.

### ٢. توصيل الهاتف
1. ثبّت تطبيق <bdi>**Remote ADB Shell**</bdi> للمطوّر Cameron Gutman من Google Play.
2. أدخل عنوان IP الخاص بجهاز Fire TV والمنفذ `5555`، ثم اتصل.
3. سيسألك التلفاز عن السماح بتصحيح الأخطاء. اختر **OK**. إذا لم يظهر السؤال، فاتصل مرة أخرى.

### ٣. تنفيذ الأمر
انسخ هذا السطر كاملًا، والصقه في التطبيق، ثم أرسله:

</div>

```
s=com.aljasemtech.azantimes/com.aljasemtech.azantimes.TvHomeService; c=$(settings get secure enabled_accessibility_services); case "$c" in *$s*) ;; null|"") c=$s;; *) c=$c:$s;; esac; settings put secure enabled_accessibility_services "$c"; settings put secure accessibility_enabled 1; echo DONE
```

<div dir="rtl">

يجب أن ينتهي الرد بكلمة `DONE`. يفعّل هذا الأمر فقط الجزء الذي يشغّل التلفاز في Azan Times، ولا يغيّر خدمات إمكانية الوصول للتطبيقات الأخرى.

### ٤. التفعيل في Azan Times والاختبار
1. افتح **الإعدادات** في Azan Times وفعّل **تشغيل الأذان تلقائيًا للصلوات المحددة**.
2. فعّل **تشغيل التلفاز إذا كان مطفأً**، واختر الصلوات، ثم احفظ الإعدادات.
3. افتح الإعدادات مرة أخرى، واختر **اختبار بعد دقيقتين**، ثم أطفئ التلفاز.
4. يُفترض أن يعمل التلفاز بعد نحو دقيقتين، ويبدأ الأذان خلال 30 ثانية بعد ذلك. لإيقافه اضغط زر الرجوع أو OK.

### ٥. إيقاف ADB Debugging
ارجع إلى <bdi>**Developer Options**</bdi> وأوقف <bdi>**ADB Debugging**</bdi>. لم تعد بحاجة إليه، وجهازك أكثر أمانًا من دونه.

### إذا لم ينجح الأمر
- **تعذّر الاتصال:** تأكد من أن الجهازين على شبكة Wi-Fi نفسها وأن ADB Debugging مفعّل. شبكات الضيوف تمنع غالبًا الاتصال بين الأجهزة.
- **بقي التلفاز مطفأً:** تحقق من HDMI-CEC في التلفاز وفي Fire TV. صِل جهاز Fire TV Stick بمحوّل الطاقة الخاص به، لا بمنفذ USB في التلفاز.
- **توقفت الميزة عن العمل:** إذا أوقفت Azan Times إجباريًا أو مسحت بياناته أو أعدت تثبيته، فكرر الخطوات من ١ إلى ٣.

</div>
