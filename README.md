Last updated: 2026-12-06

# مكتبة landingai_ade للغة APL

مكتبة landingai_ade للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `landingai_ade`.

## التثبيت

```
عمار مكتبة تحميل landingai_ade
```

أو من داخل مشروعك:

```apl
استورد landingai_ade
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `landingai_ade`، فلازم تكون متسطبة:

```
pip install landingai-ade
```

## الكلمات اللي بتضيفها

**257 عنصراً عربياً** (الدوال: 246، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `لاندينجي_اد_API_خطأ` | `landingai_ade.APIError` | دالة |
| `لاندينجي_اد_API_ريسبونس_فاليداتيون_خطأ` | `landingai_ade.APIResponseValidationError` | دالة |
| `لاندينجي_اد_API_ستاتوس_خطأ` | `landingai_ade.APIStatusError` | دالة |
| `لاندينجي_اد_API_كونيكتيون_خطأ` | `landingai_ade.APIConnectionError` | دالة |
| `لاندينجي_اد_API_مهلة_خطأ` | `landingai_ade.APITimeoutError` | دالة |
| `لاندينجي_اد_أساس_موديل` | `landingai_ade.BaseModel` | دالة |
| `لاندينجي_اد_أساس_موديل_إلى_جسون` | `landingai_ade.BaseModel.to_json` | دالة |
| `لاندينجي_اد_أساس_موديل_إلى_قاموس` | `landingai_ade.BaseModel.to_dict` | دالة |
| `لاندينجي_اد_أساس_موديل_كونستروكت` | `landingai_ade.BaseModel.construct` | دالة |
| `لاندينجي_اد_أساس_موديل_موديل_كونستروكت` | `landingai_ade.BaseModel.model_construct` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_إنشاء_بارامس_بارس_جوب_إنشاء_بارامس` | `landingai_ade.types.parse_job_create_params.ParseJobCreateParams` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_إنشاء_بارامس_كوستوم_برومبتس` | `landingai_ade.types.parse_job_create_params.CustomPrompts` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_إنشاء_ريسبونس_بارس_جوب_إنشاء_ريسبونس` | `landingai_ade.types.parse_job_create_response.ParseJobCreateResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بارس_جوب_جلب_ريسبونس` | `landingai_ade.types.parse_job_get_response.ParseJobGetResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس` | `landingai_ade.types.parse_job_get_response.DataParseResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_تابل_سيل_جراوندينج` | `landingai_ade.types.parse_job_get_response.DataParseResponseGroundingParseResponseTableCellGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_تابل_سيل_جراوندينج_بوسيتيون` | `landingai_ade.types.parse_job_get_response.DataParseResponseGroundingParseResponseTableCellGroundingPosition` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_جراوندينج` | `landingai_ade.types.parse_job_get_response.DataParseResponseGroundingParseResponseGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_جراوندينج_لو_كونفيدينك_سبان` | `landingai_ade.types.parse_job_get_response.DataParseResponseGroundingParseResponseGroundingLowConfidenceSpan` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_قسّم` | `landingai_ade.types.parse_job_get_response.DataParseResponseSplit` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_مقطع` | `landingai_ade.types.parse_job_get_response.DataParseResponseChunk` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_بارس_ريسبونس_مقطع_جراوندينج` | `landingai_ade.types.parse_job_get_response.DataParseResponseChunkGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_سبريدشيت_بارس_ريسبونس` | `landingai_ade.types.parse_job_get_response.DataSpreadsheetParseResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_سبريدشيت_بارس_ريسبونس_قسّم` | `landingai_ade.types.parse_job_get_response.DataSpreadsheetParseResponseSplit` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_سبريدشيت_بارس_ريسبونس_مقطع` | `landingai_ade.types.parse_job_get_response.DataSpreadsheetParseResponseChunk` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_سبريدشيت_بارس_ريسبونس_مقطع_جراوندينج` | `landingai_ade.types.parse_job_get_response.DataSpreadsheetParseResponseChunkGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_جلب_ريسبونس_بيانات_سبريدشيت_بارس_ريسبونس_ميتاداتا` | `landingai_ade.types.parse_job_get_response.DataSpreadsheetParseResponseMetadata` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_قائمة_بارامس_بارس_جوب_قائمة_بارامس` | `landingai_ade.types.parse_job_list_params.ParseJobListParams` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_قائمة_ريسبونس_بارس_جوب_قائمة_ريسبونس` | `landingai_ade.types.parse_job_list_response.ParseJobListResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_جوب_قائمة_ريسبونس_جوب` | `landingai_ade.types.parse_job_list_response.Job` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_بارس_ريسبونس` | `landingai_ade.types.parse_response.ParseResponse` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_تابل_سيل_جراوندينج` | `landingai_ade.types.parse_response.GroundingParseResponseTableCellGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_تابل_سيل_جراوندينج_بوسيتيون` | `landingai_ade.types.parse_response.GroundingParseResponseTableCellGroundingPosition` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_جراوندينج` | `landingai_ade.types.parse_response.GroundingParseResponseGrounding` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_جراوندينج_بارس_ريسبونس_جراوندينج_لو_كونفيدينك_سبان` | `landingai_ade.types.parse_response.GroundingParseResponseGroundingLowConfidenceSpan` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_قسّم` | `landingai_ade.types.parse_response.Split` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_مقطع` | `landingai_ade.types.parse_response.Chunk` | دالة |
| `لاندينجي_اد_أنواع_بارس_ريسبونس_مقطع_جراوندينج` | `landingai_ade.types.parse_response.ChunkGrounding` | دالة |
| `لاندينجي_اد_أنواع_سيكتيون_ريسبونس_تابل_من_كونتينت` | `landingai_ade.types.section_response.TableOfContent` | دالة |
| `لاندينجي_اد_أنواع_سيكتيون_ريسبونس_سيكتيون_ريسبونس` | `landingai_ade.types.section_response.SectionResponse` | دالة |
| `لاندينجي_اد_أنواع_سيكتيون_ريسبونس_ميتاداتا` | `landingai_ade.types.section_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_شاريد_بارس_جراوندينج_بوكس_بارس_جراوندينج_بوكس` | `landingai_ade.types.shared.parse_grounding_box.ParseGroundingBox` | دالة |
| `لاندينجي_اد_أنواع_شاريد_بارس_ميتاداتا_بارس_ميتاداتا` | `landingai_ade.types.shared.parse_metadata.ParseMetadata` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_باج` | `landingai_ade.types.v2.parse_response.V2ParsePage` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_بوكس` | `landingai_ade.types.v2.parse_response.V2ParseBox` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_بيلينج` | `landingai_ade.types.v2.parse_response.V2ParseBilling` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_جراوندينج` | `landingai_ade.types.v2.parse_response.V2ParseGrounding` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_جراوندينج_باج` | `landingai_ade.types.v2.parse_response.V2ParseGroundingPage` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_جراوندينج_يليمينت` | `landingai_ade.types.v2.parse_response.V2ParseGroundingElement` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_جراوندينج_ينتري` | `landingai_ade.types.v2.parse_response.V2ParseGroundingEntry` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_ريسبونس` | `landingai_ade.types.v2.parse_response.V2ParseResponse` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_ستروكتور` | `landingai_ade.types.v2.parse_response.V2ParseStructure` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_مدى` | `landingai_ade.types.v2.parse_response.V2ParseRange` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_ميتاداتا` | `landingai_ade.types.v2.parse_response.V2ParseMetadata` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_نود_جراوندينج` | `landingai_ade.types.v2.parse_response.V2ParseNodeGrounding` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بارس_ريسبونس_V_2_بارس_يليمينت` | `landingai_ade.types.v2.parse_response.V2ParseElement` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بويلد_ستشيما_ريسبونس_V_2_بويلد_ستشيما_بيلينج` | `landingai_ade.types.v2.build_schema_response.V2BuildSchemaBilling` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بويلد_ستشيما_ريسبونس_V_2_بويلد_ستشيما_ريسبونس` | `landingai_ade.types.v2.build_schema_response.V2BuildSchemaResponse` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بويلد_ستشيما_ريسبونس_V_2_بويلد_ستشيما_ميتاداتا` | `landingai_ade.types.v2.build_schema_response.V2BuildSchemaMetadata` | دالة |
| `لاندينجي_اد_أنواع_ف_2_بويلد_ستشيما_ريسبونس_V_2_بويلد_ستشيما_وارنينج` | `landingai_ade.types.v2.build_schema_response.V2BuildSchemaWarning` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جراوند_ريسبونس_V_2_جراوند_بيلينج` | `landingai_ade.types.v2.ground_response.V2GroundBilling` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جراوند_ريسبونس_V_2_جراوند_ميتاداتا` | `landingai_ade.types.v2.ground_response.V2GroundMetadata` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جراوند_ريسبونس_V_2_جراوند_نتيجة` | `landingai_ade.types.v2.ground_response.V2GroundResult` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب` | `landingai_ade.types.v2.job.Job` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_خطأ` | `landingai_ade.types.v2.job.JobError` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس` | `landingai_ade.types.v2.job.JobStatus` | دالة |
| `لاندينجي_اد_أنواع_ف_2_يكستراكت_ريسبونس_V_2_يكستراكت_بيلينج` | `landingai_ade.types.v2.extract_response.V2ExtractBilling` | دالة |
| `لاندينجي_اد_أنواع_ف_2_يكستراكت_ريسبونس_V_2_يكستراكت_ميتاداتا` | `landingai_ade.types.v2.extract_response.V2ExtractMetadata` | دالة |
| `لاندينجي_اد_أنواع_ف_2_يكستراكت_ريسبونس_V_2_يكستراكت_نتيجة` | `landingai_ade.types.v2.extract_response.V2ExtractResult` | دالة |
| `لاندينجي_اد_أنواع_قسّم_ريسبونس_قسّم` | `landingai_ade.types.split_response.Split` | دالة |
| `لاندينجي_اد_أنواع_قسّم_ريسبونس_قسّم_ريسبونس` | `landingai_ade.types.split_response.SplitResponse` | دالة |
| `لاندينجي_اد_أنواع_قسّم_ريسبونس_ميتاداتا` | `landingai_ade.types.split_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_كلاسيفي_ريسبونس_كلاسيفي_ريسبونس` | `landingai_ade.types.classify_response.ClassifyResponse` | دالة |
| `لاندينجي_اد_أنواع_كلاسيفي_ريسبونس_كلاسيفيكاتيون` | `landingai_ade.types.classify_response.Classification` | دالة |
| `لاندينجي_اد_أنواع_كلاسيفي_ريسبونس_ميتاداتا` | `landingai_ade.types.classify_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_كلينت_بارس_بارامس_كلينت_بارس_بارامس` | `landingai_ade.types.client_parse_params.ClientParseParams` | دالة |
| `لاندينجي_اد_أنواع_كلينت_بارس_بارامس_كوستوم_برومبتس` | `landingai_ade.types.client_parse_params.CustomPrompts` | دالة |
| `لاندينجي_اد_أنواع_كلينت_سيكتيون_بارامس_كلينت_سيكتيون_بارامس` | `landingai_ade.types.client_section_params.ClientSectionParams` | دالة |
| `لاندينجي_اد_أنواع_كلينت_قسّم_بارامس_قسّم_كلاس` | `landingai_ade.types.client_split_params.SplitClass` | دالة |
| `لاندينجي_اد_أنواع_كلينت_قسّم_بارامس_كلينت_قسّم_بارامس` | `landingai_ade.types.client_split_params.ClientSplitParams` | دالة |
| `لاندينجي_اد_أنواع_كلينت_كلاسيفي_بارامس_كلاس` | `landingai_ade.types.client_classify_params.Class` | دالة |
| `لاندينجي_اد_أنواع_كلينت_كلاسيفي_بارامس_كلينت_كلاسيفي_بارامس` | `landingai_ade.types.client_classify_params.ClientClassifyParams` | دالة |
| `لاندينجي_اد_أنواع_كلينت_يكستراكت_بارامس_كلينت_يكستراكت_بارامس` | `landingai_ade.types.client_extract_params.ClientExtractParams` | دالة |
| `لاندينجي_اد_أنواع_كلينت_يكستراكت_بويلد_ستشيما_بارامس_كلينت_يكستراكت_بويلد_ستشيما_بارامس` | `landingai_ade.types.client_extract_build_schema_params.ClientExtractBuildSchemaParams` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_بويلد_ستشيما_ريسبونس_ميتاداتا` | `landingai_ade.types.extract_build_schema_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_بويلد_ستشيما_ريسبونس_ميتاداتا_وارنينج` | `landingai_ade.types.extract_build_schema_response.MetadataWarning` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_بويلد_ستشيما_ريسبونس_يكستراكت_بويلد_ستشيما_ريسبونس` | `landingai_ade.types.extract_build_schema_response.ExtractBuildSchemaResponse` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_إنشاء_بارامس_يكستراكت_جوب_إنشاء_بارامس` | `landingai_ade.types.extract_job_create_params.ExtractJobCreateParams` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_إنشاء_ريسبونس_يكستراكت_جوب_إنشاء_ريسبونس` | `landingai_ade.types.extract_job_create_response.ExtractJobCreateResponse` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_بيانات` | `landingai_ade.types.extract_job_get_response.Data` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_بيانات_ميتاداتا` | `landingai_ade.types.extract_job_get_response.DataMetadata` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_بيانات_ميتاداتا_وارنينج` | `landingai_ade.types.extract_job_get_response.DataMetadataWarning` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_ميتاداتا` | `landingai_ade.types.extract_job_get_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_ميتاداتا_وارنينج` | `landingai_ade.types.extract_job_get_response.MetadataWarning` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_جلب_ريسبونس_يكستراكت_جوب_جلب_ريسبونس` | `landingai_ade.types.extract_job_get_response.ExtractJobGetResponse` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_قائمة_بارامس_يكستراكت_جوب_قائمة_بارامس` | `landingai_ade.types.extract_job_list_params.ExtractJobListParams` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_قائمة_ريسبونس_جوب` | `landingai_ade.types.extract_job_list_response.Job` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_جوب_قائمة_ريسبونس_يكستراكت_جوب_قائمة_ريسبونس` | `landingai_ade.types.extract_job_list_response.ExtractJobListResponse` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_ريسبونس_ميتاداتا` | `landingai_ade.types.extract_response.Metadata` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_ريسبونس_ميتاداتا_وارنينج` | `landingai_ade.types.extract_response.MetadataWarning` | دالة |
| `لاندينجي_اد_أنواع_يكستراكت_ريسبونس_يكستراكت_ريسبونس` | `landingai_ade.types.extract_response.ExtractResponse` | دالة |
| `لاندينجي_اد_اسينك_تدفق` | `landingai_ade.AsyncStream` | دالة |
| `لاندينجي_اد_اسينك_تدفق_أغلق` | `landingai_ade.AsyncStream.close` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE` | `landingai_ade.AsyncLandingAIADE` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_انسخ` | `landingai_ade.AsyncLandingAIADE.copy` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_بارس` | `landingai_ade.AsyncLandingAIADE.parse` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_بارس_جوبس` | `landingai_ade.AsyncLandingAIADE.parse_jobs` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_سيكتيون` | `landingai_ade.AsyncLandingAIADE.section` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_ف_2` | `landingai_ade.AsyncLandingAIADE.v2` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_قسّم` | `landingai_ade.AsyncLandingAIADE.split` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_كلاسيفي` | `landingai_ade.AsyncLandingAIADE.classify` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_ويث_خيارات` | `landingai_ade.AsyncLandingAIADE.with_options` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_ويث_راو_ريسبونس` | `landingai_ade.AsyncLandingAIADE.with_raw_response` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_ويث_ستريمينج_ريسبونس` | `landingai_ade.AsyncLandingAIADE.with_streaming_response` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_يكستراكت` | `landingai_ade.AsyncLandingAIADE.extract` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_يكستراكت_بويلد_ستشيما` | `landingai_ade.AsyncLandingAIADE.extract_build_schema` | دالة |
| `لاندينجي_اد_اسينك_لاندينج_AIADE_يكستراكت_جوبس` | `landingai_ade.AsyncLandingAIADE.extract_jobs` | دالة |
| `لاندينجي_اد_اوثينتيكاتيون_خطأ` | `landingai_ade.AuthenticationError` | دالة |
| `لاندينجي_اد_باد_ريكويست_خطأ` | `landingai_ade.BadRequestError` | دالة |
| `لاندينجي_اد_بيرميسيون_دينيد_خطأ` | `landingai_ade.PermissionDeniedError` | دالة |
| `لاندينجي_اد_تدفق` | `landingai_ade.Stream` | دالة |
| `لاندينجي_اد_تدفق_أغلق` | `landingai_ade.Stream.close` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_جلب` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_قائمة` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_ويث_راو_ريسبونس` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource.with_raw_response` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_ويث_راو_ريسبونس_2` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResourceWithRawResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_ويث_ستريمينج_ريسبونس` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResource.with_streaming_response` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_اسينك_بارس_جوبس_ريساورك_ويث_ستريمينج_ريسبونس_2` | `landingai_ade.resources.parse_jobs.AsyncParseJobsResourceWithStreamingResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك` | `landingai_ade.resources.parse_jobs.ParseJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.parse_jobs.ParseJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_جلب` | `landingai_ade.resources.parse_jobs.ParseJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_قائمة` | `landingai_ade.resources.parse_jobs.ParseJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_ويث_راو_ريسبونس` | `landingai_ade.resources.parse_jobs.ParseJobsResource.with_raw_response` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_ويث_راو_ريسبونس_2` | `landingai_ade.resources.parse_jobs.ParseJobsResourceWithRawResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_ويث_ستريمينج_ريسبونس` | `landingai_ade.resources.parse_jobs.ParseJobsResource.with_streaming_response` | دالة |
| `لاندينجي_اد_ريساورسيس_بارس_جوبس_بارس_جوبس_ريساورك_ويث_ستريمينج_ريسبونس_2` | `landingai_ade.resources.parse_jobs.ParseJobsResourceWithStreamingResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_جوبس_ريساورك` | `landingai_ade.resources.v2.parse.AsyncParseJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.parse.AsyncParseJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.parse.AsyncParseJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.parse.AsyncParseJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.parse.AsyncParseJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_ريساورك` | `landingai_ade.resources.v2.parse.AsyncParseResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_اسينك_بارس_ريساورك_شغّل` | `landingai_ade.resources.v2.parse.AsyncParseResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_جوبس_ريساورك` | `landingai_ade.resources.v2.parse.ParseJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.parse.ParseJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.parse.ParseJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.parse.ParseJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.parse.ParseJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_ريساورك` | `landingai_ade.resources.v2.parse.ParseResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_بارس_ريساورك_شغّل` | `landingai_ade.resources.v2.parse.ParseResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_جوبس_ريساورك` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_ريساورك` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_اسينك_بويلد_ستشيما_ريساورك_شغّل` | `landingai_ade.resources.v2.build_schema.AsyncBuildSchemaResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_جوبس_ريساورك` | `landingai_ade.resources.v2.build_schema.BuildSchemaJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.build_schema.BuildSchemaJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.build_schema.BuildSchemaJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.build_schema.BuildSchemaJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.build_schema.BuildSchemaJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_ريساورك` | `landingai_ade.resources.v2.build_schema.BuildSchemaResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_بويلد_ستشيما_ريساورك_شغّل` | `landingai_ade.resources.v2.build_schema.BuildSchemaResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_جراوند_اسينك_جراوند_ريساورك` | `landingai_ade.resources.v2.ground.AsyncGroundResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_جراوند_اسينك_جراوند_ريساورك_شغّل` | `landingai_ade.resources.v2.ground.AsyncGroundResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_جراوند_جراوند_ريساورك` | `landingai_ade.resources.v2.ground.GroundResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_جراوند_جراوند_ريساورك_شغّل` | `landingai_ade.resources.v2.ground.GroundResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك` | `landingai_ade.resources.v2.v2.V2Resource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك_بارس` | `landingai_ade.resources.v2.v2.V2Resource.parse` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك_بارس_جوبس` | `landingai_ade.resources.v2.v2.V2Resource.parse_jobs` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك_جراوند` | `landingai_ade.resources.v2.v2.V2Resource.ground` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك_يكستراكت` | `landingai_ade.resources.v2.v2.V2Resource.extract` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_V_2_ريساورك_يكستراكت_جوبس` | `landingai_ade.resources.v2.v2.V2Resource.extract_jobs` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك` | `landingai_ade.resources.v2.v2.AsyncV2Resource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك_بارس` | `landingai_ade.resources.v2.v2.AsyncV2Resource.parse` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك_بارس_جوبس` | `landingai_ade.resources.v2.v2.AsyncV2Resource.parse_jobs` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك_جراوند` | `landingai_ade.resources.v2.v2.AsyncV2Resource.ground` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك_يكستراكت` | `landingai_ade.resources.v2.v2.AsyncV2Resource.extract` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_اسينك_V_2_ريساورك_يكستراكت_جوبس` | `landingai_ade.resources.v2.v2.AsyncV2Resource.extract_jobs` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_جوبس_ريساورك` | `landingai_ade.resources.v2.extract.AsyncExtractJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.extract.AsyncExtractJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.extract.AsyncExtractJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.extract.AsyncExtractJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.extract.AsyncExtractJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_ريساورك` | `landingai_ade.resources.v2.extract.AsyncExtractResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_اسينك_يكستراكت_ريساورك_شغّل` | `landingai_ade.resources.v2.extract.AsyncExtractResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_جوبس_ريساورك` | `landingai_ade.resources.v2.extract.ExtractJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.v2.extract.ExtractJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_جوبس_ريساورك_انتظار` | `landingai_ade.resources.v2.extract.ExtractJobsResource.wait` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_جوبس_ريساورك_جلب` | `landingai_ade.resources.v2.extract.ExtractJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_جوبس_ريساورك_قائمة` | `landingai_ade.resources.v2.extract.ExtractJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_ريساورك` | `landingai_ade.resources.v2.extract.ExtractResource` | دالة |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_يكستراكت_ريساورك_شغّل` | `landingai_ade.resources.v2.extract.ExtractResource.run` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_جلب` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_قائمة` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_ويث_راو_ريسبونس` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource.with_raw_response` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_ويث_راو_ريسبونس_2` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResourceWithRawResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_ويث_ستريمينج_ريسبونس` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResource.with_streaming_response` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_اسينك_يكستراكت_جوبس_ريساورك_ويث_ستريمينج_ريسبونس_2` | `landingai_ade.resources.extract_jobs.AsyncExtractJobsResourceWithStreamingResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك` | `landingai_ade.resources.extract_jobs.ExtractJobsResource` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_إنشاء` | `landingai_ade.resources.extract_jobs.ExtractJobsResource.create` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_جلب` | `landingai_ade.resources.extract_jobs.ExtractJobsResource.get` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_قائمة` | `landingai_ade.resources.extract_jobs.ExtractJobsResource.list` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_ويث_راو_ريسبونس` | `landingai_ade.resources.extract_jobs.ExtractJobsResource.with_raw_response` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_ويث_راو_ريسبونس_2` | `landingai_ade.resources.extract_jobs.ExtractJobsResourceWithRawResponse` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_ويث_ستريمينج_ريسبونس` | `landingai_ade.resources.extract_jobs.ExtractJobsResource.with_streaming_response` | دالة |
| `لاندينجي_اد_ريساورسيس_يكستراكت_جوبس_يكستراكت_جوبس_ريساورك_ويث_ستريمينج_ريسبونس_2` | `landingai_ade.resources.extract_jobs.ExtractJobsResourceWithStreamingResponse` | دالة |
| `لاندينجي_اد_ريكويست_خيارات` | `landingai_ade.RequestOptions` | دالة |
| `لاندينجي_اد_كونفليكت_خطأ` | `landingai_ade.ConflictError` | دالة |
| `لاندينجي_اد_لاندينج_AIADE` | `landingai_ade.LandingAIADE` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_انسخ` | `landingai_ade.LandingAIADE.copy` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_بارس` | `landingai_ade.LandingAIADE.parse` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_بارس_جوبس` | `landingai_ade.LandingAIADE.parse_jobs` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_سيكتيون` | `landingai_ade.LandingAIADE.section` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_ف_2` | `landingai_ade.LandingAIADE.v2` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_قسّم` | `landingai_ade.LandingAIADE.split` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_كلاسيفي` | `landingai_ade.LandingAIADE.classify` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_ويث_خيارات` | `landingai_ade.LandingAIADE.with_options` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_ويث_راو_ريسبونس` | `landingai_ade.LandingAIADE.with_raw_response` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_ويث_ستريمينج_ريسبونس` | `landingai_ade.LandingAIADE.with_streaming_response` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_يكستراكت` | `landingai_ade.LandingAIADE.extract` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_يكستراكت_بويلد_ستشيما` | `landingai_ade.LandingAIADE.extract_build_schema` | دالة |
| `لاندينجي_اد_لاندينج_AIADE_يكستراكت_جوبس` | `landingai_ade.LandingAIADE.extract_jobs` | دالة |
| `لاندينجي_اد_لاندينج_ياد_خطأ` | `landingai_ade.LandingAiadeError` | دالة |
| `لاندينجي_اد_ليب_ستشيما_وتيلس_بيدانتيك_إلى_جسون_ستشيما` | `landingai_ade.lib.schema_utils.pydantic_to_json_schema` | دالة |
| `لاندينجي_اد_ليب_ستشيما_وتيلس_بيدانتيك_إلى_ستشيما_قاموس` | `landingai_ade.lib.schema_utils.pydantic_to_schema_dict` | دالة |
| `لاندينجي_اد_ليب_ستشيما_وتيلس_كويرك_ستشيما_إلى_قاموس` | `landingai_ade.lib.schema_utils.coerce_schema_to_dict` | دالة |
| `لاندينجي_اد_ليب_ف_2_يرورس_V_2_تزامن_مهلة_خطأ` | `landingai_ade.lib.v2_errors.V2SyncTimeoutError` | دالة |
| `لاندينجي_اد_ليب_ف_2_يرورس_جوب_انتظار_مهلة_خطأ` | `landingai_ade.lib.v2_errors.JobWaitTimeoutError` | دالة |
| `لاندينجي_اد_ليب_ف_2_يرورس_جوب_فيليد_خطأ` | `landingai_ade.lib.v2_errors.JobFailedError` | دالة |
| `لاندينجي_اد_ليب_ف_2_يرورس_ريس_يف_تزامن_مهلة` | `landingai_ade.lib.v2_errors.raise_if_sync_timeout` | دالة |
| `لاندينجي_اد_ليب_ورل_وتيلس_كونفيرت_ورل_إلى_ملف_يف_لوكال` | `landingai_ade.lib.url_utils.convert_url_to_file_if_local` | دالة |
| `لاندينجي_اد_معدل_حد_خطأ` | `landingai_ade.RateLimitError` | دالة |
| `لاندينجي_اد_ملف_فروم_مسار` | `landingai_ade.file_from_path` | دالة |
| `لاندينجي_اد_مهلة` | `landingai_ade.Timeout` | دالة |
| `لاندينجي_اد_مهلة_اس_قاموس` | `landingai_ade.Timeout.as_dict` | دالة |
| `لاندينجي_اد_نوت_جيفين` | `landingai_ade.NotGiven` | دالة |
| `لاندينجي_اد_نوت_فاوند_خطأ` | `landingai_ade.NotFoundError` | دالة |
| `لاندينجي_اد_وميت` | `landingai_ade.Omit` | دالة |
| `لاندينجي_اد_ونبروسيسابل_ينتيتي_خطأ` | `landingai_ade.UnprocessableEntityError` | دالة |
| `لاندينجي_اد_ينتيرنال_سيرفير_خطأ` | `landingai_ade.InternalServerError` | دالة |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس_بروسيسينج` | `landingai_ade.types.v2.job.JobStatus.PROCESSING` | ثابت |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس_بيندينج` | `landingai_ade.types.v2.job.JobStatus.PENDING` | ثابت |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس_فيليد` | `landingai_ade.types.v2.job.JobStatus.FAILED` | ثابت |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس_كانسيليد` | `landingai_ade.types.v2.job.JobStatus.CANCELLED` | ثابت |
| `لاندينجي_اد_أنواع_ف_2_جوب_جوب_ستاتوس_كومبليتيد` | `landingai_ade.types.v2.job.JobStatus.COMPLETED` | ثابت |
| `لاندينجي_اد_افتراضي_MAX_ريتريس` | `landingai_ade.DEFAULT_MAX_RETRIES` | ثابت |
| `لاندينجي_اد_ريساورسيس_ف_2_بارس_افتراضي_WAIT_مهلة` | `landingai_ade.resources.v2.parse.DEFAULT_WAIT_TIMEOUT` | ثابت |
| `لاندينجي_اد_ريساورسيس_ف_2_بويلد_ستشيما_افتراضي_WAIT_مهلة` | `landingai_ade.resources.v2.build_schema.DEFAULT_WAIT_TIMEOUT` | ثابت |
| `لاندينجي_اد_ريساورسيس_ف_2_ف_2_TYPE_تشيكينج` | `landingai_ade.resources.v2.v2.TYPE_CHECKING` | ثابت |
| `لاندينجي_اد_ريساورسيس_ف_2_يكستراكت_افتراضي_WAIT_مهلة` | `landingai_ade.resources.v2.extract.DEFAULT_WAIT_TIMEOUT` | ثابت |
| `لاندينجي_اد_ليب_ستشيما_وتيلس_بيدانتيك_V1` | `landingai_ade.lib.schema_utils.PYDANTIC_V1` | ثابت |
