---
title: Wird – Join a group khatm
permalink: /khatm/
---

# Join a group khatm

**English** · [Français](#rejoindre-un-khatm-en-groupe) · [العربية](#الانضمام-إلى-ختمة-جماعية)

Someone invited you to read the Quran together in **Wird** ("وِرد"): each member
takes one or more juz, and the group finishes the khatm together.

<p id="code-line" style="display:none">Group code: <strong id="code"></strong></p>

1. Install Wird from
   [Google Play](https://play.google.com/store/apps/details?id=com.beyapps.hifzplanner) (free).
2. <a id="open-link" href="hifzplanner://khatm">Open the invitation in the app</a>, or in the app tap
   **Group khatm** on Home, then **Join with a code**.

Installed from the link above, Wird opens this invitation by itself at the end of its set-up.

No sign-up is needed. Members see the group, who took which juz, and the name each member chose.

## Rejoindre un khatm en groupe

On vous invite à lire le Coran ensemble dans **Wird** : chaque membre prend un ou
plusieurs juz, et le groupe termine le khatm ensemble.

1. Installez Wird depuis
   [Google Play](https://play.google.com/store/apps/details?id=com.beyapps.hifzplanner) (gratuit).
2. Ouvrez l'invitation dans l'application (lien ci-dessus), ou touchez **Khatm en groupe** sur
   l'accueil, puis **Rejoindre avec un code**.

Installé depuis le lien ci-dessus, Wird ouvre cette invitation de lui-même à la fin de la configuration.

## الانضمام إلى ختمة جماعية

<div dir="rtl" markdown="1">

دعاك أحدهم إلى قراءة القرآن معًا في تطبيق **وِرد**: يأخذ كل عضو جزءًا أو أكثر، وتختم المجموعة
معًا.

1. ثبّت التطبيق من
   [Google Play](https://play.google.com/store/apps/details?id=com.beyapps.hifzplanner) (مجانًا).
2. افتح الدعوة في التطبيق (الرابط أعلاه)، أو اضغط **ختمة جماعية** في الصفحة الرئيسية ثم **انضم برمز**.

إذا ثبّتّ التطبيق من الرابط أعلاه فسيفتح هذه الدعوة وحده بعد الإعداد.

</div>

<script>
  // The code comes from the link (?code=...): shown here and passed to the app.
  var code = (new URLSearchParams(location.search).get('code') || '').replace(/[^A-Za-z0-9]/g, '').toUpperCase();
  if (code) {
    document.getElementById('code').textContent = code;
    document.getElementById('code-line').style.display = 'block';
    document.getElementById('open-link').href = 'hifzplanner://khatm/' + code;
    // Google Play hands the code to the app after the install (src/khatm/InviteFromInstall.tsx).
    document.querySelectorAll('a[href*="play.google.com/store/apps"]').forEach(function (link) {
      link.href += '&referrer=' + encodeURIComponent('khatm=' + code);
    });
  }
</script>
