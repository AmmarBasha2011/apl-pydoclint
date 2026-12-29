Last updated: 2026-12-07

# مكتبة pydoclint للغة APL

مكتبة docs للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `docs`.

## التثبيت

```
عمار مكتبة تحميل pydoclint
```

أو من داخل مشروعك:

```apl
استورد docs
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `docs`، فلازم تكون متسطبة:

```
pip install pydoclint
```

## الكلمات اللي بتضيفها

**157 عنصراً عربياً** (الدوال: 135، الثوابت: 22).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيدوكلينت_بارس_إعداد_بارس_تومل` | `pydoclint.parse_config.parseToml` | دالة |
| `بيدوكلينت_بارس_إعداد_بارس_واحد_تومل_ملف` | `pydoclint.parse_config.parseOneTomlFile` | دالة |
| `بيدوكلينت_بارس_إعداد_جد_كومون_بارينت_فولدير` | `pydoclint.parse_config.findCommonParentFolder` | دالة |
| `بيدوكلينت_بارس_إعداد_حدّث_كتكس_افتراضي_طبّق` | `pydoclint.parse_config.updateCtxDefaultMap` | دالة |
| `بيدوكلينت_بارس_إعداد_ميسينج_بيدوكلينت_سيكتيون_خطأ` | `pydoclint.parse_config.MissingPydoclintSectionError` | دالة |
| `بيدوكلينت_بارس_إعداد_ينجيكت_افتراضي_خيارات_فروم_وسير_سبيسيفيد_تومل_ملف_مسار` | `pydoclint.parse_config.injectDefaultOptionsFromUserSpecifiedTomlFilePath` | دالة |
| `بيدوكلينت_باسيلين_بارس_باسيلين` | `pydoclint.baseline.parseBaseline` | دالة |
| `بيدوكلينت_باسيلين_جينيرات_باسيلين` | `pydoclint.baseline.generateBaseline` | دالة |
| `بيدوكلينت_باسيلين_حدّث_باسيلين_ويث_ونفيكسيد_فيولاتيونس` | `pydoclint.baseline.updateBaselineWithUnfixedViolations` | دالة |
| `بيدوكلينت_باسيلين_ري_يفالوات_باسيلين` | `pydoclint.baseline.reEvaluateBaseline` | دالة |
| `بيدوكلينت_باسيلين_كالك_ونفيكسيد_باسيلين_فيولاتيونس_اند_ريمينينج_فيولاتيونس` | `pydoclint.baseline.calcUnfixedBaselineViolationsAndRemainingViolations` | دالة |
| `بيدوكلينت_فلاك_8_ينتري_بلوجين` | `pydoclint.flake8_entry.Plugin` | دالة |
| `بيدوكلينت_فلاك_8_ينتري_بلوجين_أضف_خيارات` | `pydoclint.flake8_entry.Plugin.add_options` | دالة |
| `بيدوكلينت_فلاك_8_ينتري_بلوجين_بارس_خيارات` | `pydoclint.flake8_entry.Plugin.parse_options` | دالة |
| `بيدوكلينت_فلاك_8_ينتري_بلوجين_شغّل` | `pydoclint.flake8_entry.Plugin.run` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور` | `pydoclint.visitor.Visitor` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_ارجومينتس` | `pydoclint.visitor.Visitor.checkArguments` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_ريتورن_اند_يلد` | `pydoclint.visitor.Visitor.checkReturnAndYield` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_ريتورنس` | `pydoclint.visitor.Visitor.checkReturns` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_ريتورنس_اند_يلدس_ين_كلاس_كونستروكتور` | `pydoclint.visitor.Visitor.checkReturnsAndYieldsInClassConstructor` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_ريسيس` | `pydoclint.visitor.Visitor.checkRaises` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_تشيك_يلدس` | `pydoclint.visitor.Visitor.checkYields` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_فيسيت_اسينك_فونكتيون_ديف` | `pydoclint.visitor.Visitor.visit_AsyncFunctionDef` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_فيسيت_ريس` | `pydoclint.visitor.Visitor.visit_Raise` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_فيسيت_فونكتيون_ديف` | `pydoclint.visitor.Visitor.visit_FunctionDef` | دالة |
| `بيدوكلينت_فيسيتور_فيسيتور_فيسيت_كلاس_ديف` | `pydoclint.visitor.Visitor.visit_ClassDef` | دالة |
| `بيدوكلينت_مين_فاليدات_استثناء_باتيرن` | `pydoclint.main.validateExcludePattern` | دالة |
| `بيدوكلينت_مين_فاليدات_ستيل_قيمة` | `pydoclint.main.validateStyleValue` | دالة |
| `بيدوكلينت_مين_فاليدات_ناتيف_نمط_نوقا_لوكاتيون` | `pydoclint.main.validateNativeModeNoqaLocation` | دالة |
| `بيدوكلينت_وتيلس_إعداد_خيار_ريموفال_ميساجيس_جلب_شاولد_دوكومينت_بريفات_كلاس_اتريبوتيس_ريموفيد_ميساج` | `pydoclint.utils.config_option_removal_messages.getShouldDocumentPrivateClassAttributesRemovedMessage` | دالة |
| `بيدوكلينت_وتيلس_إعداد_خيار_ريموفال_ميساجيس_جلب_يجنور_ونديرسكور_ارجس_ريموفيد_ميساج` | `pydoclint.utils.config_option_removal_messages.getIgnoreUnderscoreArgsRemovedMessage` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج` | `pydoclint.utils.arg.Arg` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_اسم_يكوالس` | `pydoclint.utils.arg.Arg.nameEquals` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_ارج_ويث_مابينج` | `pydoclint.utils.arg.Arg.fromArgWithMapping` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_است_ارج` | `pydoclint.utils.arg.Arg.fromAstArg` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_است_ارج_ويث_مابينج` | `pydoclint.utils.arg.Arg.fromAstArgWithMapping` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_است_ان_اسيجن` | `pydoclint.utils.arg.Arg.fromAstAnnAssign` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_دوكسترينج_اتر` | `pydoclint.utils.arg.Arg.fromDocstringAttr` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_فروم_دوكسترينج_بارام` | `pydoclint.utils.arg.Arg.fromDocstringParam` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة` | `pydoclint.utils.arg.ArgList` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_أدرج_عند` | `pydoclint.utils.arg.ArgList.insertAt` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_جد_ارجس_ويث_ديفيرينت_نوع_هينتس` | `pydoclint.utils.arg.ArgList.findArgsWithDifferentTypeHints` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_جلب` | `pydoclint.utils.arg.ArgList.get` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_سوبتراكت` | `pydoclint.utils.arg.ArgList.subtract` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_فروم_است_اسيجن` | `pydoclint.utils.arg.ArgList.fromAstAssign` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_فروم_دوكسترينج_اتر` | `pydoclint.utils.arg.ArgList.fromDocstringAttr` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_فروم_دوكسترينج_بارام` | `pydoclint.utils.arg.ArgList.fromDocstringParam` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_نو_نوع_هينتس` | `pydoclint.utils.arg.ArgList.noTypeHints` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_يحتوي` | `pydoclint.utils.arg.ArgList.contains` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_يكوالس` | `pydoclint.utils.arg.ArgList.equals` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_يملك_نوع_هينت_ين_أي_ارج` | `pydoclint.utils.arg.ArgList.hasTypeHintInAnyArg` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_قائمة_يملك_نوع_هينت_ين_كل_ارجس` | `pydoclint.utils.arg.ArgList.hasTypeHintInAllArgs` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_نوت_ستار_ارج` | `pydoclint.utils.arg.Arg.notStarArg` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_هل_ستار_ارج` | `pydoclint.utils.arg.Arg.isStarArg` | دالة |
| `بيدوكلينت_وتيلس_ارج_ارج_يملك_نوع_هينت` | `pydoclint.utils.arg.Arg.hasTypeHint` | دالة |
| `بيدوكلينت_وتيلس_بارس_دوكسترينج_بارس_دوكسترينج` | `pydoclint.utils.parse_docstring.parseDocstring` | دالة |
| `بيدوكلينت_وتيلس_بارس_دوكسترينج_بارس_دوكسترينج_ين_جيفين_ستيل` | `pydoclint.utils.parse_docstring.parseDocstringInGivenStyle` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_ألحق_ارجس_إلى_تشيك_إلى_V_105` | `pydoclint.utils.generic.appendArgsToCheckToV105` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_اسم_كيند` | `pydoclint.utils.generic.NameKind` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_بويلد_فونك_ارج_إلى_افتراضي_مابينج` | `pydoclint.utils.generic.buildFuncArgToDefaultMapping` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_بويلد_كلاس_اتر_إلى_افتراضي_مابينج` | `pydoclint.utils.generic.buildClassAttrToDefaultMapping` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_جلب_دوكسترينج` | `pydoclint.utils.generic.getDocstring` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_جلب_فونكتيون_يد` | `pydoclint.utils.generic.getFunctionId` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_جلب_نود_اسم` | `pydoclint.utils.generic.getNodeName` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_جينيرات_فونك_مسج_بريفيكس` | `pydoclint.utils.generic.generateFuncMsgPrefix` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_جينيرات_كلاس_مسج_بريفيكس` | `pydoclint.utils.generic.generateClassMsgPrefix` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_دو_قائمة_1_عناصر_بدء_ويث_قائمة_2_عناصر` | `pydoclint.utils.generic.doList1ItemsStartWithList2Items` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_ديتيكت_ميثود_نوع` | `pydoclint.utils.generic.detectMethodType` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_سبيسيال_يكوال` | `pydoclint.utils.generic.specialEqual` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_ستريب_باكتيك_غلاف` | `pydoclint.utils.generic.stripBacktickWrapper` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_ستريب_كوتيس` | `pydoclint.utils.generic.stripQuotes` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_ستريب_كومينتس_فروم_نوع_هينتس` | `pydoclint.utils.generic.stripCommentsFromTypeHints` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_كلاسيفي_اسم` | `pydoclint.utils.generic.classifyName` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_كوليكت_فونك_ارجس` | `pydoclint.utils.generic.collectFuncArgs` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_هل_آخر_كونستروكتور` | `pydoclint.utils.generic.isLastConstructor` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_هل_بريفات_اسم` | `pydoclint.utils.generic.isPrivateName` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_هل_بلاسيهولدير_افتراضي` | `pydoclint.utils.generic.isPlaceholderDefault` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_هل_ستوب_فيلينام` | `pydoclint.utils.generic.isStubFilename` | دالة |
| `بيدوكلينت_وتيلس_جينيريك_هل_ونديرسكور_فقط_اسم` | `pydoclint.utils.generic.isUnderscoreOnlyName` | دالة |
| `بيدوكلينت_وتيلس_دوك_دوك` | `pydoclint.utils.doc.Doc` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_ارج_ريتورن_ارج` | `pydoclint.utils.return_arg.ReturnArg` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_انو_ريتورن_انوتاتيون` | `pydoclint.utils.return_anno.ReturnAnnotation` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_انو_ريتورن_انوتاتيون_بوت_انوتاتيون_ين_قائمة` | `pydoclint.utils.return_anno.ReturnAnnotation.putAnnotationInList` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_انو_ريتورن_انوتاتيون_ديكومبوس` | `pydoclint.utils.return_anno.ReturnAnnotation.decompose` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_جلب_جينيراتور_انوتاتيون_كيند` | `pydoclint.utils.return_yield_raise.getGeneratorAnnotationKind` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_جلب_ريسيد_يكسيبتيونس` | `pydoclint.utils.return_yield_raise.getRaisedExceptions` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_جينيراتور_انوتاتيون_كيند` | `pydoclint.utils.return_yield_raise.GeneratorAnnotationKind` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_هل_ريتورن_انوتاتيون_لاشيء` | `pydoclint.utils.return_yield_raise.isReturnAnnotationNone` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_هل_ريتورن_انوتاتيون_نو_ريتورن` | `pydoclint.utils.return_yield_raise.isReturnAnnotationNoReturn` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_اسيرت_ستاتيمينتس` | `pydoclint.utils.return_yield_raise.hasAssertStatements` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_بار_ريتورن_ستاتيمينتس` | `pydoclint.utils.return_yield_raise.hasBareReturnStatements` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_جينيراتور_اس_ريتورن_انوتاتيون` | `pydoclint.utils.return_yield_raise.hasGeneratorAsReturnAnnotation` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_ريتورن_انوتاتيون` | `pydoclint.utils.return_yield_raise.hasReturnAnnotation` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_ريتورن_ستاتيمينتس` | `pydoclint.utils.return_yield_raise.hasReturnStatements` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_ريس_ستاتيمينتس` | `pydoclint.utils.return_yield_raise.hasRaiseStatements` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_مكرر_ور_يتيرابل_اس_ريتورن_انوتاتيون` | `pydoclint.utils.return_yield_raise.hasIteratorOrIterableAsReturnAnnotation` | دالة |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_يملك_يلد_ستاتيمينتس` | `pydoclint.utils.return_yield_raise.hasYieldStatements` | دالة |
| `بيدوكلينت_وتيلس_سبيسيال_ميثودس_تشيك_ميثود_يحتوي_سبيسيفيد_مزخرف` | `pydoclint.utils.special_methods.checkMethodContainsSpecifiedDecorator` | دالة |
| `بيدوكلينت_وتيلس_سبيسيال_ميثودس_تشيك_هل_بروبيرتي_ميثود` | `pydoclint.utils.special_methods.checkIsPropertyMethod` | دالة |
| `بيدوكلينت_وتيلس_سبيسيال_ميثودس_تشيك_هل_مجرد_ميثود` | `pydoclint.utils.special_methods.checkIsAbstractMethod` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_أضف_ستارس_إلى_دوكسترينج_ارجس_وهين_ابليكابل` | `pydoclint.utils.visitor_helper.addStarsToDocstringArgsWhenApplicable` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_أضف_ميسماتشيد_ريسيس_استثناء_فيولاتيون` | `pydoclint.utils.visitor_helper.addMismatchedRaisesExceptionViolation` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_احذف_دوكسترينج_ديفاولتس` | `pydoclint.utils.visitor_helper.removeDocstringDefaults` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_اسم_وردير_اند_نوع_هينتس_من_دوك_ارجس_اجينست_اكتوال_ارجس` | `pydoclint.utils.visitor_helper.checkNameOrderAndTypeHintsOfDocArgsAgainstActualArgs` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_دوك_ارجس_طول_اجينست_اكتوال_ارجس` | `pydoclint.utils.visitor_helper.checkDocArgsLengthAgainstActualArgs` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_ريتورن_أنواع_فور_جوجل_ور_سفينكس_ستيل` | `pydoclint.utils.visitor_helper.checkReturnTypesForGoogleOrSphinxStyle` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_ريتورن_أنواع_فور_فيولاتيونس` | `pydoclint.utils.visitor_helper.checkReturnTypesForViolations` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_ريتورن_أنواع_فور_نومبي_ستيل` | `pydoclint.utils.visitor_helper.checkReturnTypesForNumpyStyle` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_كلاس_اتريبوتيس_اجينست_كلاس_دوكسترينج` | `pydoclint.utils.visitor_helper.checkClassAttributesAgainstClassDocstring` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_تشيك_يلد_أنواع_فور_فيولاتيونس` | `pydoclint.utils.visitor_helper.checkYieldTypesForViolations` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_جلب_دوكومينتيد_اند_اكتوال_كلاس_ارج_ليستس` | `pydoclint.utils.visitor_helper.getDocumentedAndActualClassArgLists` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_جلب_ريتورن_نوع_إلى_دوكومينت` | `pydoclint.utils.visitor_helper.getReturnTypeToDocument` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_حدّث_دوكومينتيد_ارج_قائمة_ويث_ينلين_دوكسترينجس` | `pydoclint.utils.visitor_helper.updateDocumentedArgListWithInlineDocstrings` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_شاولد_سكيب_تشيكينج_بريفات_فونكتيون` | `pydoclint.utils.visitor_helper.shouldSkipCheckingPrivateFunction` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_شاولد_يجنور_ارجومينت_اسم` | `pydoclint.utils.visitor_helper.shouldIgnoreArgumentName` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_شاولد_يجنور_كلاس_اتريبوت_اسم` | `pydoclint.utils.visitor_helper.shouldIgnoreClassAttributeName` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_يكستراكت_ريتورن_نوع_فروم_جينيراتور_انوتاتيون` | `pydoclint.utils.visitor_helper.extractReturnTypeFromGeneratorAnnotation` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_يكستراكت_كلاس_اتريبوتيس_فروم_نود` | `pydoclint.utils.visitor_helper.extractClassAttributesFromNode` | دالة |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_يكستراكت_يلد_نوع_فروم_جينيراتور_ور_مكرر_انوتاتيون` | `pydoclint.utils.visitor_helper.extractYieldTypeFromGeneratorOrIteratorAnnotation` | دالة |
| `بيدوكلينت_وتيلس_فيولاتيون_فيولاتيون` | `pydoclint.utils.violation.Violation` | دالة |
| `بيدوكلينت_وتيلس_فيولاتيون_فيولاتيون_ألحق_مور_مسج` | `pydoclint.utils.violation.Violation.appendMoreMsg` | دالة |
| `بيدوكلينت_وتيلس_فيولاتيون_فيولاتيون_جلب_معلومات_فور_فلاك_8` | `pydoclint.utils.violation.Violation.getInfoForFlake8` | دالة |
| `بيدوكلينت_وتيلس_ميثود_نوع_ميثود_نوع` | `pydoclint.utils.method_type.MethodType` | دالة |
| `بيدوكلينت_وتيلس_نوقا_بارس_نوقا_كومينت` | `pydoclint.utils.noqa.parseNoqaComment` | دالة |
| `بيدوكلينت_وتيلس_نوقا_كود_هل_سوبريسيد` | `pydoclint.utils.noqa.codeIsSuppressed` | دالة |
| `بيدوكلينت_وتيلس_نوقا_كوليكت_ناتيف_نوقا_سوبريسيون` | `pydoclint.utils.noqa.collectNativeNoqaSuppression` | دالة |
| `بيدوكلينت_وتيلس_نوقا_كوليكت_نوقا_كوديس_حسب_سطر` | `pydoclint.utils.noqa.collectNoqaCodesByLine` | دالة |
| `بيدوكلينت_وتيلس_والك_تكرار_تشيلد_نوديس` | `pydoclint.utils.walk.iter_child_nodes` | دالة |
| `بيدوكلينت_وتيلس_والك_والك` | `pydoclint.utils.walk.walk` | دالة |
| `بيدوكلينت_وتيلس_والك_والك_دفس` | `pydoclint.utils.walk.walk_dfs` | دالة |
| `بيدوكلينت_وتيلس_ونبارسير_كوستوم_ريبلاك_صف_براكيت` | `pydoclint.utils.unparser_custom.replaceTupleBracket` | دالة |
| `بيدوكلينت_وتيلس_ونبارسير_كوستوم_ونبارس_اسم` | `pydoclint.utils.unparser_custom.unparseName` | دالة |
| `بيدوكلينت_وتيلس_يدج_كاس_خطأ_يدج_كاس_خطأ` | `pydoclint.utils.edge_case_error.EdgeCaseError` | دالة |
| `بيدوكلينت_وتيلس_يلد_ارج_يلد_ارج` | `pydoclint.utils.yield_arg.YieldArg` | دالة |
| `بيدوكلينت_وتيلس_ينفيسيبل_تشارس_ريبلاك_ينفيسيبل_تشارس` | `pydoclint.utils.invisible_chars.replaceInvisibleChars` | دالة |
| `بيدوكلينت_بارس_إعداد_TYPE_تشيكينج` | `pydoclint.parse_config.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_باسيلين_LEN_يندينت` | `pydoclint.baseline.LEN_INDENT` | ثابت |
| `بيدوكلينت_باسيلين_ONE_SPACE` | `pydoclint.baseline.ONE_SPACE` | ثابت |
| `بيدوكلينت_باسيلين_TYPE_تشيكينج` | `pydoclint.baseline.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_باسيلين_سيباراتور` | `pydoclint.baseline.SEPARATOR` | ثابت |
| `بيدوكلينت_باسيلين_يندينت` | `pydoclint.baseline.INDENT` | ثابت |
| `بيدوكلينت_فلاك_8_ينتري_TYPE_تشيكينج` | `pydoclint.flake8_entry.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_فيسيتور_TYPE_تشيكينج` | `pydoclint.visitor.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_مين_STUB_FILE_باتيرن` | `pydoclint.main.STUB_FILE_PATTERN` | ثابت |
| `بيدوكلينت_مين_بيثون_FILE_باتيرن` | `pydoclint.main.PYTHON_FILE_PATTERN` | ثابت |
| `بيدوكلينت_وتيلس_ارج_TYPE_تشيكينج` | `pydoclint.utils.arg.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_وتيلس_جينيريك_STUB_FILE_باتيرن` | `pydoclint.utils.generic.STUB_FILE_PATTERN` | ثابت |
| `بيدوكلينت_وتيلس_جينيريك_TYPE_تشيكينج` | `pydoclint.utils.generic.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_وتيلس_جينيريك_بيثون_FILE_باتيرن` | `pydoclint.utils.generic.PYTHON_FILE_PATTERN` | ثابت |
| `بيدوكلينت_وتيلس_ريتورن_انو_MIN_TUPLE_انوتاتيون_طول` | `pydoclint.utils.return_anno.MIN_TUPLE_ANNOTATION_LENGTH` | ثابت |
| `بيدوكلينت_وتيلس_ريتورن_يلد_ريس_TYPE_تشيكينج` | `pydoclint.utils.return_yield_raise.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_ASYNC_جينيراتور_MAX_ARG_COUNT` | `pydoclint.utils.visitor_helper.ASYNC_GENERATOR_MAX_ARG_COUNT` | ثابت |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_TYPE_تشيكينج` | `pydoclint.utils.visitor_helper.TYPE_CHECKING` | ثابت |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_جينيراتور_MAX_ARG_COUNT` | `pydoclint.utils.visitor_helper.GENERATOR_MAX_ARG_COUNT` | ثابت |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_جينيراتور_ريتورن_TYPE_ARG_INDEX` | `pydoclint.utils.visitor_helper.GENERATOR_RETURN_TYPE_ARG_INDEX` | ثابت |
| `بيدوكلينت_وتيلس_فيسيتور_هيلبير_سفينكس_MSG_بوستفيكس` | `pydoclint.utils.visitor_helper.SPHINX_MSG_POSTFIX` | ثابت |
| `بيدوكلينت_وتيلس_نوقا_TYPE_تشيكينج` | `pydoclint.utils.noqa.TYPE_CHECKING` | ثابت |
