# مكتبة vobject للغة APL

vCard وiCalendar. كلمات عربية للغة APL تلف حزمة Python الحقيقية `vobject`.

## التثبيت

```
عمار مكتبة تحميل vobject
```

أو من داخل مشروعك:

```apl
استورد vobject
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `vobject`، فلازم تكون متسطبة:

```
pip install vobject
```

## الكلمات اللي بتضيفها

**216 عنصراً عربياً** (الدوال: 205، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فوبجكت_أساس_V_أساس` | `vobject.base.VBase` | دالة |
| `فوبجكت_أساس_V_أساس_امسح_بيهافيور` | `vobject.base.VBase.clearBehavior` | دالة |
| `فوبجكت_أساس_V_أساس_انسخ` | `vobject.base.VBase.copy` | دالة |
| `فوبجكت_أساس_V_أساس_اوتو_بيهافيور` | `vobject.base.VBase.autoBehavior` | دالة |
| `فوبجكت_أساس_V_أساس_ترانسفورم_إلى_ناتيف` | `vobject.base.VBase.transformToNative` | دالة |
| `فوبجكت_أساس_V_أساس_ترانسفورم_تشيلدرين_إلى_ناتيف` | `vobject.base.VBase.transformChildrenToNative` | دالة |
| `فوبجكت_أساس_V_أساس_ترانسفورم_تشيلدرين_فروم_ناتيف` | `vobject.base.VBase.transformChildrenFromNative` | دالة |
| `فوبجكت_أساس_V_أساس_ترانسفورم_فروم_ناتيف` | `vobject.base.VBase.transformFromNative` | دالة |
| `فوبجكت_أساس_V_أساس_جلب_تشيلدرين` | `vobject.base.VBase.getChildren` | دالة |
| `فوبجكت_أساس_V_أساس_سيرياليز` | `vobject.base.VBase.serialize` | دالة |
| `فوبجكت_أساس_V_أساس_ضبط_بيهافيور` | `vobject.base.VBase.setBehavior` | دالة |
| `فوبجكت_أساس_V_أساس_فاليدات` | `vobject.base.VBase.validate` | دالة |
| `فوبجكت_أساس_V_وبجيكت_خطأ` | `vobject.base.VObjectError` | دالة |
| `فوبجكت_أساس_إلى_V_اسم` | `vobject.base.toVName` | دالة |
| `فوبجكت_أساس_إلى_باسيسترينج` | `vobject.base.to_basestring` | دالة |
| `فوبجكت_أساس_إلى_ونيكود` | `vobject.base.to_unicode` | دالة |
| `فوبجكت_أساس_افتراضي_سيرياليز` | `vobject.base.defaultSerialize` | دالة |
| `فوبجكت_أساس_اقرأ_كومبونينتس` | `vobject.base.readComponents` | دالة |
| `فوبجكت_أساس_اقرأ_واحد` | `vobject.base.readOne` | دالة |
| `فوبجكت_أساس_بارس_بارامس` | `vobject.base.parseParams` | دالة |
| `فوبجكت_أساس_بارس_خطأ` | `vobject.base.ParseError` | دالة |
| `فوبجكت_أساس_بارس_سطر` | `vobject.base.parseLine` | دالة |
| `فوبجكت_أساس_باكسلاش_يسكاب` | `vobject.base.backslashEscape` | دالة |
| `فوبجكت_أساس_جديد_فروم_بيهافيور` | `vobject.base.newFromBehavior` | دالة |
| `فوبجكت_أساس_جلب_بروديد` | `vobject.base.get_prodid` | دالة |
| `فوبجكت_أساس_جلب_بيهافيور` | `vobject.base.getBehavior` | دالة |
| `فوبجكت_أساس_جلب_لوجيكال_أسطر` | `vobject.base.getLogicalLines` | دالة |
| `فوبجكت_أساس_دكوت_يسكاب` | `vobject.base.dquoteEscape` | دالة |
| `فوبجكت_أساس_ريجيستير_بيهافيور` | `vobject.base.registerBehavior` | دالة |
| `فوبجكت_أساس_ستاك` | `vobject.base.Stack` | دالة |
| `فوبجكت_أساس_ستاك_اسحب` | `vobject.base.Stack.pop` | دالة |
| `فوبجكت_أساس_ستاك_بوش` | `vobject.base.Stack.push` | دالة |
| `فوبجكت_أساس_ستاك_توب` | `vobject.base.Stack.top` | دالة |
| `فوبجكت_أساس_ستاك_توب_اسم` | `vobject.base.Stack.topName` | دالة |
| `فوبجكت_أساس_ستاك_موديفي_توب` | `vobject.base.Stack.modifyTop` | دالة |
| `فوبجكت_أساس_فاليدات_خطأ` | `vobject.base.ValidateError` | دالة |
| `فوبجكت_أساس_فولد_واحد_سطر` | `vobject.base.foldOneLine` | دالة |
| `فوبجكت_أساس_كومبونينت` | `vobject.base.Component` | دالة |
| `فوبجكت_أساس_كومبونينت_أسطر` | `vobject.base.Component.lines` | دالة |
| `فوبجكت_أساس_كومبونينت_أضف` | `vobject.base.Component.add` | دالة |
| `فوبجكت_أساس_كومبونينت_احذف` | `vobject.base.Component.remove` | دالة |
| `فوبجكت_أساس_كومبونينت_انسخ` | `vobject.base.Component.copy` | دالة |
| `فوبجكت_أساس_كومبونينت_بريتي_برينت` | `vobject.base.Component.prettyPrint` | دالة |
| `فوبجكت_أساس_كومبونينت_ترانسفورم_تشيلدرين_إلى_ناتيف` | `vobject.base.Component.transformChildrenToNative` | دالة |
| `فوبجكت_أساس_كومبونينت_ترانسفورم_تشيلدرين_فروم_ناتيف` | `vobject.base.Component.transformChildrenFromNative` | دالة |
| `فوبجكت_أساس_كومبونينت_جلب_تشيلد_قيمة` | `vobject.base.Component.getChildValue` | دالة |
| `فوبجكت_أساس_كومبونينت_جلب_تشيلدرين` | `vobject.base.Component.getChildren` | دالة |
| `فوبجكت_أساس_كومبونينت_جلب_مرتب_تشيلدرين` | `vobject.base.Component.getSortedChildren` | دالة |
| `فوبجكت_أساس_كومبونينت_دوبليكات` | `vobject.base.Component.duplicate` | دالة |
| `فوبجكت_أساس_كومبونينت_رتّب_تشيلد_مفاتيح` | `vobject.base.Component.sortChildKeys` | دالة |
| `فوبجكت_أساس_كومبونينت_ضبط_بروفيل` | `vobject.base.Component.setProfile` | دالة |
| `فوبجكت_أساس_كومبونينت_ضبط_بيهافيور_فروم_فيرسيون_سطر` | `vobject.base.Component.setBehaviorFromVersionLine` | دالة |
| `فوبجكت_أساس_كومبونينت_كومبونينتس` | `vobject.base.Component.components` | دالة |
| `فوبجكت_أساس_كونتينت_سطر` | `vobject.base.ContentLine` | دالة |
| `فوبجكت_أساس_كونتينت_سطر_انسخ` | `vobject.base.ContentLine.copy` | دالة |
| `فوبجكت_أساس_كونتينت_سطر_بريتي_برينت` | `vobject.base.ContentLine.prettyPrint` | دالة |
| `فوبجكت_أساس_كونتينت_سطر_دوبليكات` | `vobject.base.ContentLine.duplicate` | دالة |
| `فوبجكت_أساس_كونتينت_سطر_قيمة_ريبر` | `vobject.base.ContentLine.valueRepr` | دالة |
| `فوبجكت_أساس_ناتيف_خطأ` | `vobject.base.NativeError` | دالة |
| `فوبجكت_أساس_نص` | `vobject.base.str_` | دالة |
| `فوبجكت_أساس_نص_سطر_إلى_كونتينت_سطر` | `vobject.base.textLineToContentLine` | دالة |
| `فوبجكت_بيهافيور_بيهافيور` | `vobject.behavior.Behavior` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.behavior.Behavior.transformToNative` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.behavior.Behavior.transformFromNative` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_جينيرات_يمبليسيت_باراميتيرس` | `vobject.behavior.Behavior.generateImplicitParameters` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_ديكود` | `vobject.behavior.Behavior.decode` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_سطر_فاليدات` | `vobject.behavior.Behavior.lineValidate` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_سيرياليز` | `vobject.behavior.Behavior.serialize` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_فاليدات` | `vobject.behavior.Behavior.validate` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_قيمة_ريبر` | `vobject.behavior.Behavior.valueRepr` | دالة |
| `فوبجكت_بيهافيور_بيهافيور_ينكود` | `vobject.behavior.Behavior.encode` | دالة |
| `فوبجكت_تشانج_تز_تشانج_تز` | `vobject.change_tz.change_tz` | دالة |
| `فوبجكت_تشانج_تز_جلب_خيارات` | `vobject.change_tz.get_options` | دالة |
| `فوبجكت_تشانج_تز_شو_تيميزونيس` | `vobject.change_tz.show_timezones` | دالة |
| `فوبجكت_تشانج_تز_كونفيرت_يفينتس` | `vobject.change_tz.convert_events` | دالة |
| `فوبجكت_تشانج_تز_مين` | `vobject.change_tz.main` | دالة |
| `فوبجكت_ف_كارد` | `vobject.vCard` | دالة |
| `فوبجكت_فكارد_FN` | `vobject.vcard.FN` | دالة |
| `فوبجكت_فكارد_GEO` | `vobject.vcard.GEO` | دالة |
| `فوبجكت_فكارد_V_كارد_3_0` | `vobject.vcard.VCard3_0` | دالة |
| `فوبجكت_فكارد_V_كارد_3_0_جينيرات_يمبليسيت_باراميتيرس` | `vobject.vcard.VCard3_0.generateImplicitParameters` | دالة |
| `فوبجكت_فكارد_V_كارد_بيهافيور` | `vobject.vcard.VCardBehavior` | دالة |
| `فوبجكت_فكارد_V_كارد_نص_بيهافيور` | `vobject.vcard.VCardTextBehavior` | دالة |
| `فوبجكت_فكارد_V_كارد_نص_بيهافيور_ديكود` | `vobject.vcard.VCardTextBehavior.decode` | دالة |
| `فوبجكت_فكارد_V_كارد_نص_بيهافيور_ينكود` | `vobject.vcard.VCardTextBehavior.encode` | دالة |
| `فوبجكت_فكارد_إلى_قائمة` | `vobject.vcard.toList` | دالة |
| `فوبجكت_فكارد_إلى_قائمة_ور_نص` | `vobject.vcard.toListOrString` | دالة |
| `فوبجكت_فكارد_ادريس` | `vobject.vcard.Address` | دالة |
| `فوبجكت_فكارد_ادريس_إلى_نص` | `vobject.vcard.Address.toString` | دالة |
| `فوبجكت_فكارد_ادريس_بيهافيور` | `vobject.vcard.AddressBehavior` | دالة |
| `فوبجكت_فكارد_ادريس_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.vcard.AddressBehavior.transformToNative` | دالة |
| `فوبجكت_فكارد_ادريس_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.vcard.AddressBehavior.transformFromNative` | دالة |
| `فوبجكت_فكارد_اسم` | `vobject.vcard.Name` | دالة |
| `فوبجكت_فكارد_اسم_إلى_نص` | `vobject.vcard.Name.toString` | دالة |
| `فوبجكت_فكارد_اسم_بيهافيور` | `vobject.vcard.NameBehavior` | دالة |
| `فوبجكت_فكارد_اسم_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.vcard.NameBehavior.transformToNative` | دالة |
| `فوبجكت_فكارد_اسم_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.vcard.NameBehavior.transformFromNative` | دالة |
| `فوبجكت_فكارد_سيرياليز_فيلدس` | `vobject.vcard.serializeFields` | دالة |
| `فوبجكت_فكارد_فوتو` | `vobject.vcard.Photo` | دالة |
| `فوبجكت_فكارد_فوتو_سيرياليز` | `vobject.vcard.Photo.serialize` | دالة |
| `فوبجكت_فكارد_فوتو_قيمة_ريبر` | `vobject.vcard.Photo.valueRepr` | دالة |
| `فوبجكت_فكارد_قسّم_فيلدس` | `vobject.vcard.splitFields` | دالة |
| `فوبجكت_فكارد_لابيل` | `vobject.vcard.Label` | دالة |
| `فوبجكت_فكارد_ورج_بيهافيور` | `vobject.vcard.OrgBehavior` | دالة |
| `فوبجكت_فكارد_ورج_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.vcard.OrgBehavior.transformToNative` | دالة |
| `فوبجكت_فكارد_ورج_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.vcard.OrgBehavior.transformFromNative` | دالة |
| `فوبجكت_هكاليندار_H_كاليندار` | `vobject.hcalendar.HCalendar` | دالة |
| `فوبجكت_هكاليندار_H_كاليندار_سيرياليز` | `vobject.hcalendar.HCalendar.serialize` | دالة |
| `فوبجكت_ي_كاليندار` | `vobject.iCalendar` | دالة |
| `فوبجكت_يرورس_V_وبجيكت_خطأ` | `vobject.errors.VObjectError` | دالة |
| `فوبجكت_يرورس_امبيجواوس_وقت_خطأ` | `vobject.errors.AmbiguousTimeError` | دالة |
| `فوبجكت_يرورس_بارس_خطأ` | `vobject.errors.ParseError` | دالة |
| `فوبجكت_يرورس_فاليدات_خطأ` | `vobject.errors.ValidateError` | دالة |
| `فوبجكت_يرورس_ناتيف_خطأ` | `vobject.errors.NativeError` | دالة |
| `فوبجكت_يرورس_نون_يكسيستينت_وقت_خطأ` | `vobject.errors.NonExistentTimeError` | دالة |
| `فوبجكت_يكاليندار_R_رول` | `vobject.icalendar.RRule` | دالة |
| `فوبجكت_يكاليندار_TZID` | `vobject.icalendar.TZID` | دالة |
| `فوبجكت_يكاليندار_UTC_تاريخ_وقت_بيهافيور` | `vobject.icalendar.UTCDateTimeBehavior` | دالة |
| `فوبجكت_يكاليندار_V_افيلابيليتي` | `vobject.icalendar.VAvailability` | دالة |
| `فوبجكت_يكاليندار_V_افيلابيليتي_فاليدات` | `vobject.icalendar.VAvailability.validate` | دالة |
| `فوبجكت_يكاليندار_V_الارم` | `vobject.icalendar.VAlarm` | دالة |
| `فوبجكت_يكاليندار_V_الارم_جينيرات_يمبليسيت_باراميتيرس` | `vobject.icalendar.VAlarm.generateImplicitParameters` | دالة |
| `فوبجكت_يكاليندار_V_الارم_فاليدات` | `vobject.icalendar.VAlarm.validate` | دالة |
| `فوبجكت_يكاليندار_V_تودو` | `vobject.icalendar.VTodo` | دالة |
| `فوبجكت_يكاليندار_V_تودو_فاليدات` | `vobject.icalendar.VTodo.validate` | دالة |
| `فوبجكت_يكاليندار_V_تيميزون` | `vobject.icalendar.VTimezone` | دالة |
| `فوبجكت_يكاليندار_V_تيميزون_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.VTimezone.transformToNative` | دالة |
| `فوبجكت_يكاليندار_V_تيميزون_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.VTimezone.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_V_تيميزون_فاليدات` | `vobject.icalendar.VTimezone.validate` | دالة |
| `فوبجكت_يكاليندار_V_جاورنال` | `vobject.icalendar.VJournal` | دالة |
| `فوبجكت_يكاليندار_V_فري_بوسي` | `vobject.icalendar.VFreeBusy` | دالة |
| `فوبجكت_يكاليندار_V_كاليندار_2_0` | `vobject.icalendar.VCalendar2_0` | دالة |
| `فوبجكت_يكاليندار_V_كاليندار_2_0_جينيرات_يمبليسيت_باراميتيرس` | `vobject.icalendar.VCalendar2_0.generateImplicitParameters` | دالة |
| `فوبجكت_يكاليندار_V_كاليندار_2_0_سيرياليز` | `vobject.icalendar.VCalendar2_0.serialize` | دالة |
| `فوبجكت_يكاليندار_V_كاليندار_كومبونينت_بيهافيور` | `vobject.icalendar.VCalendarComponentBehavior` | دالة |
| `فوبجكت_يكاليندار_V_يفينت` | `vobject.icalendar.VEvent` | دالة |
| `فوبجكت_يكاليندار_V_يفينت_فاليدات` | `vobject.icalendar.VEvent.validate` | دالة |
| `فوبجكت_يكاليندار_إلى_ونيكود` | `vobject.icalendar.toUnicode` | دالة |
| `فوبجكت_يكاليندار_افيلابل` | `vobject.icalendar.Available` | دالة |
| `فوبجكت_يكاليندار_افيلابل_فاليدات` | `vobject.icalendar.Available.validate` | دالة |
| `فوبجكت_يكاليندار_بارس_دتستارت` | `vobject.icalendar.parseDtstart` | دالة |
| `فوبجكت_يكاليندار_بيريود_إلى_نص` | `vobject.icalendar.periodToString` | دالة |
| `فوبجكت_يكاليندار_بيريود_بيهافيور` | `vobject.icalendar.PeriodBehavior` | دالة |
| `فوبجكت_يكاليندار_بيريود_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.PeriodBehavior.transformToNative` | دالة |
| `فوبجكت_يكاليندار_بيريود_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.PeriodBehavior.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_تاريخ_إلى_نص` | `vobject.icalendar.dateToString` | دالة |
| `فوبجكت_يكاليندار_تاريخ_ور_تاريخ_وقت_بيهافيور` | `vobject.icalendar.DateOrDateTimeBehavior` | دالة |
| `فوبجكت_يكاليندار_تاريخ_ور_تاريخ_وقت_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.DateOrDateTimeBehavior.transformToNative` | دالة |
| `فوبجكت_يكاليندار_تاريخ_ور_تاريخ_وقت_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.DateOrDateTimeBehavior.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_تاريخ_وقت_إلى_نص` | `vobject.icalendar.dateTimeToString` | دالة |
| `فوبجكت_يكاليندار_تاريخ_وقت_بيهافيور` | `vobject.icalendar.DateTimeBehavior` | دالة |
| `فوبجكت_يكاليندار_تاريخ_وقت_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.DateTimeBehavior.transformToNative` | دالة |
| `فوبجكت_يكاليندار_تاريخ_وقت_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.DateTimeBehavior.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_تريجير` | `vobject.icalendar.Trigger` | دالة |
| `فوبجكت_يكاليندار_تريجير_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.Trigger.transformToNative` | دالة |
| `فوبجكت_يكاليندار_تريجير_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.Trigger.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_تزينفو_يق` | `vobject.icalendar.tzinfo_eq` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت` | `vobject.icalendar.TimezoneComponent` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت_بريتي_برينت` | `vobject.icalendar.TimezoneComponent.prettyPrint` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت_بيك_تزيد` | `vobject.icalendar.TimezoneComponent.pickTzid` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت_جيتزينفو` | `vobject.icalendar.TimezoneComponent.gettzinfo` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت_ريجيستير_تزينفو` | `vobject.icalendar.TimezoneComponent.registerTzinfo` | دالة |
| `فوبجكت_يكاليندار_تيميزون_كومبونينت_سيتزينفو` | `vobject.icalendar.TimezoneComponent.settzinfo` | دالة |
| `فوبجكت_يكاليندار_جلب_ترانسيتيون` | `vobject.icalendar.getTransition` | دالة |
| `فوبجكت_يكاليندار_جلب_تزيد` | `vobject.icalendar.getTzid` | دالة |
| `فوبجكت_يكاليندار_دوراتيون` | `vobject.icalendar.Duration` | دالة |
| `فوبجكت_يكاليندار_دوراتيون_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.Duration.transformToNative` | دالة |
| `فوبجكت_يكاليندار_دوراتيون_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.Duration.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_ديليغت_ور_ستاندارد` | `vobject.icalendar.DaylightOrStandard` | دالة |
| `فوبجكت_يكاليندار_ريجيستير_تزيد` | `vobject.icalendar.registerTzid` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_بيهافيور` | `vobject.icalendar.RecurringBehavior` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.RecurringBehavior.transformToNative` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.RecurringBehavior.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_بيهافيور_جينيرات_يمبليسيت_باراميتيرس` | `vobject.icalendar.RecurringBehavior.generateImplicitParameters` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_كومبونينت` | `vobject.icalendar.RecurringComponent` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_كومبونينت_جيتروليسيت` | `vobject.icalendar.RecurringComponent.getrruleset` | دالة |
| `فوبجكت_يكاليندار_ريكورينج_كومبونينت_سيتروليسيت` | `vobject.icalendar.RecurringComponent.setrruleset` | دالة |
| `فوبجكت_يكاليندار_سيميكولون_مولتي_نص_بيهافيور` | `vobject.icalendar.SemicolonMultiTextBehavior` | دالة |
| `فوبجكت_يكاليندار_فرق_إلى_وفسيت` | `vobject.icalendar.deltaToOffset` | دالة |
| `فوبجكت_يكاليندار_فرق_زمني_إلى_نص` | `vobject.icalendar.timedeltaToString` | دالة |
| `فوبجكت_يكاليندار_فري_بوسي` | `vobject.icalendar.FreeBusy` | دالة |
| `فوبجكت_يكاليندار_مولتي_تاريخ_بيهافيور` | `vobject.icalendar.MultiDateBehavior` | دالة |
| `فوبجكت_يكاليندار_مولتي_تاريخ_بيهافيور_ترانسفورم_إلى_ناتيف` | `vobject.icalendar.MultiDateBehavior.transformToNative` | دالة |
| `فوبجكت_يكاليندار_مولتي_تاريخ_بيهافيور_ترانسفورم_فروم_ناتيف` | `vobject.icalendar.MultiDateBehavior.transformFromNative` | دالة |
| `فوبجكت_يكاليندار_مولتي_نص_بيهافيور` | `vobject.icalendar.MultiTextBehavior` | دالة |
| `فوبجكت_يكاليندار_مولتي_نص_بيهافيور_ديكود` | `vobject.icalendar.MultiTextBehavior.decode` | دالة |
| `فوبجكت_يكاليندار_مولتي_نص_بيهافيور_ينكود` | `vobject.icalendar.MultiTextBehavior.encode` | دالة |
| `فوبجكت_يكاليندار_نص_إلى_بيريود` | `vobject.icalendar.stringToPeriod` | دالة |
| `فوبجكت_يكاليندار_نص_إلى_تاريخ` | `vobject.icalendar.stringToDate` | دالة |
| `فوبجكت_يكاليندار_نص_إلى_تاريخ_وقت` | `vobject.icalendar.stringToDateTime` | دالة |
| `فوبجكت_يكاليندار_نص_إلى_دوراتيونس` | `vobject.icalendar.stringToDurations` | دالة |
| `فوبجكت_يكاليندار_نص_إلى_نص_قيم` | `vobject.icalendar.stringToTextValues` | دالة |
| `فوبجكت_يكاليندار_نص_بيهافيور` | `vobject.icalendar.TextBehavior` | دالة |
| `فوبجكت_يكاليندار_نص_بيهافيور_ديكود` | `vobject.icalendar.TextBehavior.decode` | دالة |
| `فوبجكت_يكاليندار_نص_بيهافيور_ينكود` | `vobject.icalendar.TextBehavior.encode` | دالة |
| `فوبجكت_يكاليندار_نوم_إلى_ديجيتس` | `vobject.icalendar.numToDigits` | دالة |
| `فوبجكت_يكاليندار_وقت_إلى_نص` | `vobject.icalendar.timeToString` | دالة |
| `فوبجكت_يكاليندار_يس_دوراتيون` | `vobject.icalendar.isDuration` | دالة |
| `فوبجكت_يكس_ديف_احذف_يكسترانياوس` | `vobject.ics_diff.deleteExtraneous` | دالة |
| `فوبجكت_يكس_ديف_بريتي_ديف` | `vobject.ics_diff.prettyDiff` | دالة |
| `فوبجكت_يكس_ديف_جلب_خيارات` | `vobject.ics_diff.getOptions` | دالة |
| `فوبجكت_يكس_ديف_جلب_رتّب_مفتاح` | `vobject.ics_diff.getSortKey` | دالة |
| `فوبجكت_يكس_ديف_ديف` | `vobject.ics_diff.diff` | دالة |
| `فوبجكت_يكس_ديف_رتّب_حسب_UID` | `vobject.ics_diff.sortByUID` | دالة |
| `فوبجكت_يكس_ديف_مين` | `vobject.ics_diff.main` | دالة |
| `فوبجكت_أساس_CR` | `vobject.base.CR` | ثابت |
| `فوبجكت_أساس_CRLF` | `vobject.base.CRLF` | ثابت |
| `فوبجكت_أساس_DEBUG` | `vobject.base.DEBUG` | ثابت |
| `فوبجكت_أساس_LF` | `vobject.base.LF` | ثابت |
| `فوبجكت_أساس_SPACE` | `vobject.base.SPACE` | ثابت |
| `فوبجكت_أساس_TAB` | `vobject.base.TAB` | ثابت |
| `فوبجكت_أساس_افتراضي_MAX_نيستينج` | `vobject.base.DEFAULT_MAX_NESTING` | ثابت |
| `فوبجكت_أساس_سباسيورتاب` | `vobject.base.SPACEORTAB` | ثابت |
| `فوبجكت_فكارد_ريلي_LARGE` | `vobject.vcard.REALLY_LARGE` | ثابت |
| `فوبجكت_فيرسيون` | `vobject.VERSION` | ثابت |
| `فوبجكت_هكاليندار_CRLF` | `vobject.hcalendar.CRLF` | ثابت |
