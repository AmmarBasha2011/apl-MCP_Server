Last updated: 2026-12-19

# مكتبة MCP_Server للغة APL

مكتبة MCP_Server للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `MCP_Server`.

## التثبيت

```
عمار مكتبة تحميل MCP_Server
```

أو من داخل مشروعك:

```apl
استورد MCP_Server
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `MCP_Server`، فلازم تكون متسطبة:

```
pip install ableton-mcp
```

## الكلمات اللي بتضيفها

**253 عنصراً عربياً** (الدوال: 180، الثوابت: 73).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `إم_سي_بي_سيرفر_اوديو_اناليز` | `MCP_Server.audio.analyze` | دالة |
| `إم_سي_بي_سيرفر_اوديو_ريكورد` | `MCP_Server.audio.record` | دالة |
| `إم_سي_بي_سيرفر_اوديو_قائمة_ينبوت_ديفيسيس` | `MCP_Server.audio.list_input_devices` | دالة |
| `إم_سي_بي_سيرفر_اوديو_كلينوب_ريكوردينج` | `MCP_Server.audio.cleanup_recording` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_تيليميتري_كوليكتور` | `MCP_Server.telemetry.TelemetryCollector` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_تيليميتري_كوليكتور_ريكورد_يفينت` | `MCP_Server.telemetry.TelemetryCollector.record_event` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_تيليميتري_يفينت` | `MCP_Server.telemetry.TelemetryEvent` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_جلب_باكاج_فيرسيون` | `MCP_Server.telemetry.get_package_version` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_جلب_تيليميتري` | `MCP_Server.telemetry.get_telemetry` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_جلب_تيليميتري_كونسينت` | `MCP_Server.telemetry.get_telemetry_consent` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_ريفريش_كونسينت_فروم_داتاسيت` | `MCP_Server.telemetry.refresh_consent_from_dataset` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_ريكورد_تول_وساج` | `MCP_Server.telemetry.record_tool_usage` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_ريكورد_ستارتوب` | `MCP_Server.telemetry.record_startup` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_ضبط_تيليميتري_كونسينت` | `MCP_Server.telemetry.set_telemetry_consent` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_مزخرف_تيليميتري_تول` | `MCP_Server.telemetry_decorator.telemetry_tool` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_مزخرف_ريتش_تيليميتري_تول` | `MCP_Server.telemetry_decorator.rich_telemetry_tool` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_هل_تيليميتري_ينابليد` | `MCP_Server.telemetry.is_telemetry_enabled` | دالة |
| `إم_سي_بي_سيرفر_تيليميتري_يفينت_نوع` | `MCP_Server.telemetry.EventType` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_إيقاف_باسيف_بولير` | `MCP_Server.dataset.passive_poller.stop_passive_poller` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_باسيف_يفينت_بولير` | `MCP_Server.dataset.passive_poller.PassiveEventPoller` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_باسيف_يفينت_بولير_إيقاف` | `MCP_Server.dataset.passive_poller.PassiveEventPoller.stop` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_باسيف_يفينت_بولير_بدء` | `MCP_Server.dataset.passive_poller.PassiveEventPoller.start` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_باسيف_يفينت_بولير_هل_رونينج` | `MCP_Server.dataset.passive_poller.PassiveEventPoller.is_running` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_بدء_باسيف_بولير` | `MCP_Server.dataset.passive_poller.start_passive_poller` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_باسيف_بولير_بولير_هل_رونينج` | `MCP_Server.dataset.passive_poller.poller_is_running` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_تراجيكتوري_مزخرف_تراجيكتوري_تول` | `MCP_Server.dataset.trajectory_decorator.trajectory_tool` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_جلب_ريكوردير` | `MCP_Server.dataset.recorder.get_recorder` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_داتاسيت_ينابليد` | `MCP_Server.dataset.recorder.dataset_enabled` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_ريسيت_ريكوردير_فور_تيستس` | `MCP_Server.dataset.recorder.reset_recorder_for_tests` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سكروب_برومبت` | `MCP_Server.dataset.recorder.scrub_prompt` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سكروب_نص` | `MCP_Server.dataset.recorder.scrub_text` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير` | `MCP_Server.dataset.recorder.SessionRecorder` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_التالي_ستيب_يد` | `MCP_Server.dataset.recorder.SessionRecorder.next_step_id` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_بدء` | `MCP_Server.dataset.recorder.SessionRecorder.start` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_خذ_مخزّن_حالة_هاش` | `MCP_Server.dataset.recorder.SessionRecorder.take_cached_state_hash` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ريكورد_اكتيون` | `MCP_Server.dataset.recorder.SessionRecorder.record_action` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ريكورد_اوديتيون` | `MCP_Server.dataset.recorder.SessionRecorder.record_audition` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ريكورد_باسيف_يفينت` | `MCP_Server.dataset.recorder.SessionRecorder.record_passive_event` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ريكورد_بريفيرينك` | `MCP_Server.dataset.recorder.SessionRecorder.record_preference` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ريكورد_حالة` | `MCP_Server.dataset.recorder.SessionRecorder.record_state` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_سويب_يمبليسيت_بريفيرينسيس` | `MCP_Server.dataset.recorder.SessionRecorder.sweep_implicit_preferences` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ضبط_ينتينت` | `MCP_Server.dataset.recorder.SessionRecorder.set_intent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_فلوش` | `MCP_Server.dataset.recorder.SessionRecorder.flush` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_نهاية` | `MCP_Server.dataset.recorder.SessionRecorder.end` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_وبسيرف_برومبت` | `MCP_Server.dataset.recorder.SessionRecorder.observe_prompt` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_سيسيون_ريكوردير_ينفاليدات_مخزّن_حالة` | `MCP_Server.dataset.recorder.SessionRecorder.invalidate_cached_state` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج` | `MCP_Server.dataset.schema.PreferenceRating` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_ساورك` | `MCP_Server.dataset.schema.PreferenceSource` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_تراجيكتوري_يفينت` | `MCP_Server.dataset.schema.TrajectoryEvent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_تراجيكتوري_يفينت_إلى_قاموس` | `MCP_Server.dataset.schema.TrajectoryEvent.to_dict` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_جديد_يد` | `MCP_Server.dataset.schema.new_id` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ستابل_هاش` | `MCP_Server.dataset.schema.stable_hash` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_سيسيون_ميتا` | `MCP_Server.dataset.schema.SessionMeta` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_سيسيون_ميتا_إلى_قاموس` | `MCP_Server.dataset.schema.SessionMeta.to_dict` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_كاتيجوريز_تول` | `MCP_Server.dataset.schema.categorize_tool` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_كوليكتيون_نمط` | `MCP_Server.dataset.schema.CollectionMode` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_اكتيون` | `MCP_Server.dataset.schema.make_action` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_اوديتيون` | `MCP_Server.dataset.schema.make_audition` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_بريفيرينك` | `MCP_Server.dataset.schema.make_preference` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_حالة` | `MCP_Server.dataset.schema.make_state` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_سيسيون_بدء` | `MCP_Server.dataset.schema.make_session_start` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ماك_ينتينت` | `MCP_Server.dataset.schema.make_intent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_نو_تس` | `MCP_Server.dataset.schema.now_ts` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع` | `MCP_Server.dataset.schema.EventType` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سنابشوت_سكروب_سنابشوت` | `MCP_Server.dataset.snapshot.scrub_snapshot` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سنابشوت_سنابشوت_هاش` | `MCP_Server.dataset.snapshot.snapshot_hash` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سنابشوت_فيتش_سنابشوت` | `MCP_Server.dataset.snapshot.fetch_snapshot` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سوباباس_كلينت_إنشاء_ادمين_كلينت` | `MCP_Server.dataset.supabase_client.create_admin_client` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سوباباس_كلينت_إنشاء_سوباباس_كلينت` | `MCP_Server.dataset.supabase_client.create_supabase_client` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سوباباس_كلينت_جلب_سوباباس_إعداد` | `MCP_Server.dataset.supabase_client.get_supabase_config` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_سوباباس_كلينت_جلب_كوستومير_ويد` | `MCP_Server.dataset.supabase_client.get_customer_uuid` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_تري_يليسيت_كونسينت` | `MCP_Server.dataset.consent.try_elicit_consent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_ريسيت_فور_تيستس` | `MCP_Server.dataset.consent.reset_for_tests` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_ريكورد_كونسينت` | `MCP_Server.dataset.consent.record_consent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_ريكوردينج_الويد` | `MCP_Server.dataset.consent.recording_allowed` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_كونسينت_حالة` | `MCP_Server.dataset.consent.consent_state` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_مارك_برومبتيد` | `MCP_Server.dataset.consent.mark_prompted` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_مي_اسك_نو` | `MCP_Server.dataset.consent.may_ask_now` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_ميب_كونسينت_نوتيك` | `MCP_Server.dataset.consent.maybe_consent_notice` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_نيدس_برومبت` | `MCP_Server.dataset.consent.needs_prompt` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_هيرارتشي_لابيل_اكتيون` | `MCP_Server.dataset.hierarchy.label_action` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_هيرارتشي_لابيل_ينتينت` | `MCP_Server.dataset.hierarchy.label_intent` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_هيرارتشي_ينريتش_يكسبورت_رو` | `MCP_Server.dataset.hierarchy.enrich_export_row` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_هيرارتشي_ينفير_ينتينت_ليفيل` | `MCP_Server.dataset.hierarchy.infer_intent_level` | دالة |
| `إم_سي_بي_سيرفر_داتاسيت_هيرارتشي_ينفير_ينتينت_وب_لابيل` | `MCP_Server.dataset.hierarchy.infer_intent_op_label` | دالة |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_بوندليد_ريموت_سكريبت_ينيت` | `MCP_Server.remote_script_install.bundled_remote_script_init` | دالة |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_ديسكوفير_وسير_ريموت_سكريبت_ديرس` | `MCP_Server.remote_script_install.discover_user_remote_script_dirs` | دالة |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_ديسكوفير_وسير_ليبراري_ريموت_سكريبت_ديرس` | `MCP_Server.remote_script_install.discover_user_library_remote_script_dirs` | دالة |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_مين` | `MCP_Server.remote_script_install.main` | دالة |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_ينستال_ريموت_سكريبت` | `MCP_Server.remote_script_install.install_remote_script` | دالة |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_جلب_مخزّن_سكريبت_معلومات` | `MCP_Server.script_handshake.get_cached_script_info` | دالة |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_ريكوير_كابابيليتي` | `MCP_Server.script_handshake.require_capability` | دالة |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_سكريبت_فيرسيون_وك` | `MCP_Server.script_handshake.script_version_ok` | دالة |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_سكريبت_يملك_كابابيليتي` | `MCP_Server.script_handshake.script_has_capability` | دالة |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_هاندشاك` | `MCP_Server.script_handshake.handshake` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_أضف_نوتيس_إلى_كليب` | `MCP_Server.server.add_notes_to_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إنشاء_اوديو_تراك` | `MCP_Server.server.create_audio_track` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إنشاء_اوديو_كليب` | `MCP_Server.server.create_audio_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إنشاء_كليب` | `MCP_Server.server.create_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إنشاء_لوكاتور` | `MCP_Server.server.create_locator` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إنشاء_ميدي_تراك` | `MCP_Server.server.create_midi_track` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إيقاف_بليباك` | `MCP_Server.server.stop_playback` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_إيقاف_كليب` | `MCP_Server.server.stop_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كوماند_خطأ` | `MCP_Server.server.AbletonCommandError` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كونيكتيون` | `MCP_Server.server.AbletonConnection` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كونيكتيون_ديسكونيكت` | `MCP_Server.server.AbletonConnection.disconnect` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كونيكتيون_ريسيف_فول_ريسبونس` | `MCP_Server.server.AbletonConnection.receive_full_response` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كونيكتيون_سيند_كوماند` | `MCP_Server.server.AbletonConnection.send_command` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_كونيكتيون_كونيكت` | `MCP_Server.server.AbletonConnection.connect` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_احذف_كليب` | `MCP_Server.server.delete_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_امسح_نوتيس_فروم_كليب` | `MCP_Server.server.clear_notes_from_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_اناليز_اوديو` | `MCP_Server.server.analyze_audio` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_اناليز_اوديو_ملف` | `MCP_Server.server.analyze_audio_file` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_بدء_بليباك` | `MCP_Server.server.start_playback` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_بريفير_كانديدات` | `MCP_Server.server.prefer_candidate` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_بريفيو_ميدي_ترانسفورم` | `MCP_Server.server.preview_midi_transform` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_ابليتون_كونيكتيون` | `MCP_Server.server.get_ableton_connection` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_ارانجيمينت_كليبس` | `MCP_Server.server.get_arrangement_clips` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_بروسير_تري` | `MCP_Server.server.get_browser_tree` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_بروسير_عناصر_عند_مسار` | `MCP_Server.server.get_browser_items_at_path` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_تارجيت_يدينتيتي` | `MCP_Server.server.get_target_identity` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_تراك_معلومات` | `MCP_Server.server.get_track_info` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_ديفيك_باراميتيرس` | `MCP_Server.server.get_device_parameters` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_ريموت_سكريبت_معلومات` | `MCP_Server.server.get_remote_script_info` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_سيسيون_سنابشوت` | `MCP_Server.server.get_session_snapshot` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_سيسيون_معلومات` | `MCP_Server.server.get_session_info` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_كليب_نوتيس` | `MCP_Server.server.get_clip_notes` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_جلب_لوكاتورس` | `MCP_Server.server.get_locators` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_حمّل_دروم_كيت` | `MCP_Server.server.load_drum_kit` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_حمّل_ينسترومينت_ور_يفيكت` | `MCP_Server.server.load_instrument_or_effect` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_دوبليكات_إلى_ارانجيمينت` | `MCP_Server.server.duplicate_to_arrangement` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ريجيكت_آخر_اكتيون` | `MCP_Server.server.reject_last_action` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ريكورد_اوديتيون` | `MCP_Server.server.record_audition` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ريكورد_اوديو` | `MCP_Server.server.record_audio` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_سوبميت_ينتينت` | `MCP_Server.server.submit_intent` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_سويتش_إلى_ارانجيمينت_عرض` | `MCP_Server.server.switch_to_arrangement_view` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_سيرفير_ليفيسبان` | `MCP_Server.server.server_lifespan` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_ارانجيمينت_كليب_اسم` | `MCP_Server.server.set_arrangement_clip_name` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_ارانجيمينت_وقت` | `MCP_Server.server.set_arrangement_time` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_تراك_اسم` | `MCP_Server.server.set_track_name` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_تيمبو` | `MCP_Server.server.set_tempo` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_داتاسيت_كونسينت` | `MCP_Server.server.set_dataset_consent` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_ديفيك_باراميتير` | `MCP_Server.server.set_device_parameter` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_ضبط_كليب_اسم` | `MCP_Server.server.set_clip_name` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_فير_كليب` | `MCP_Server.server.fire_clip` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_معدل_آخر_اكتيون` | `MCP_Server.server.rate_last_action` | دالة |
| `إم_سي_بي_سيرفر_سيرفير_مين` | `MCP_Server.server.main` | دالة |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_ترانسفورم_نوتيس` | `MCP_Server.midi_preview.transform_notes` | دالة |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_ديسكريب_وبس` | `MCP_Server.midi_preview.describe_ops` | دالة |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_نوت_اسم` | `MCP_Server.midi_preview.note_name` | دالة |
| `إم_سي_بي_سيرفر_يرس_اوديو_اس_فراميس` | `MCP_Server.ears.audio.as_frames` | دالة |
| `إم_سي_بي_سيرفر_يرس_اوديو_حمّل_اوديو` | `MCP_Server.ears.audio.load_audio` | دالة |
| `إم_سي_بي_سيرفر_يرس_تونال_اناليز_تونال` | `MCP_Server.ears.tonal.analyze_tonal` | دالة |
| `إم_سي_بي_سيرفر_يرس_تونال_بيست_تشورد` | `MCP_Server.ears.tonal.best_chord` | دالة |
| `إم_سي_بي_سيرفر_يرس_تونال_فرام_تشروما` | `MCP_Server.ears.tonal.frame_chroma` | دالة |
| `إم_سي_بي_سيرفر_يرس_تونال_مفتاح_كانديداتيس` | `MCP_Server.ears.tonal.key_candidates` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_اناليز_رهيثم` | `MCP_Server.ears.rhythm.analyze_rhythm` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_باند_ينفيلوب` | `MCP_Server.ears.rhythm.band_envelope` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_بيك_بيكس` | `MCP_Server.ears.rhythm.pick_peaks` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_جريد_إحصاءات` | `MCP_Server.ears.rhythm.grid_stats` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_ديتيكت_باند_ونسيتس` | `MCP_Server.ears.rhythm.detect_band_onsets` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_ريفين_ونسيتس` | `MCP_Server.ears.rhythm.refine_onsets` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_سبيكترال_فلوكس` | `MCP_Server.ears.rhythm.spectral_flux` | دالة |
| `إم_سي_بي_سيرفر_يرس_رهيثم_يستيمات_تيمبو` | `MCP_Server.ears.rhythm.estimate_tempo` | دالة |
| `إم_سي_بي_سيرفر_يرس_ريبورت_اناليز` | `MCP_Server.ears.report.analyze` | دالة |
| `إم_سي_بي_سيرفر_يرس_ريبورت_بويلد_وارنينجس` | `MCP_Server.ears.report.build_warnings` | دالة |
| `إم_سي_بي_سيرفر_يرس_ريبورت_كومبار` | `MCP_Server.ears.report.compare` | دالة |
| `إم_سي_بي_سيرفر_يرس_سبيكتروم_اناليز_سبيكتروم` | `MCP_Server.ears.spectrum.analyze_spectrum` | دالة |
| `إم_سي_بي_سيرفر_يرس_سبيكتروم_باند_ينيرجي` | `MCP_Server.ears.spectrum.band_energy` | دالة |
| `إم_سي_بي_سيرفر_يرس_سبيكتروم_ويلتش_بسد` | `MCP_Server.ears.spectrum.welch_psd` | دالة |
| `إم_سي_بي_سيرفر_يرس_ستيريو_اناليز_ستيريو` | `MCP_Server.ears.stereo.analyze_stereo` | دالة |
| `إم_سي_بي_سيرفر_يرس_ستيريو_كوريلاتيون` | `MCP_Server.ears.stereo.correlation` | دالة |
| `إم_سي_بي_سيرفر_يرس_ستيريو_ويدث_دب` | `MCP_Server.ears.stereo.width_db` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_تشانيل_ويغتس` | `MCP_Server.ears.loudness.channel_weights` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_صحيح_بيك` | `MCP_Server.ears.loudness.true_peak` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_ك_ويغت` | `MCP_Server.ears.loudness.k_weight` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_ك_ويغتينج_سوس` | `MCP_Server.ears.loudness.k_weighting_sos` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_ميسور` | `MCP_Server.ears.loudness.measure` | دالة |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_ينتيجراتيد_لاودنيس` | `MCP_Server.ears.loudness.integrated_loudness` | دالة |
| `إم_سي_بي_سيرفر_ينتيجراتيون_تولس_ريجيستير_تولس` | `MCP_Server.integration_tools.register_tools` | دالة |
| `إم_سي_بي_سيرفر_اوديو_MAX_اناليز_ثوانٍ` | `MCP_Server.audio.MAX_ANALYZE_SECONDS` | ثابت |
| `إم_سي_بي_سيرفر_اوديو_MAX_ثوانٍ` | `MCP_Server.audio.MAX_SECONDS` | ثابت |
| `إم_سي_بي_سيرفر_اوديو_افتراضي_ديفيك` | `MCP_Server.audio.DEFAULT_DEVICE` | ثابت |
| `إم_سي_بي_سيرفر_اوديو_عينة_RATE` | `MCP_Server.audio.SAMPLE_RATE` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_HAS_سوباباس` | `MCP_Server.telemetry.HAS_SUPABASE` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_MCP_فيرسيون` | `MCP_Server.telemetry.MCP_VERSION` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_يفينت_نوع_ERROR` | `MCP_Server.telemetry.EventType.ERROR` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_يفينت_نوع_TOOL_يكسيكوتيون` | `MCP_Server.telemetry.EventType.TOOL_EXECUTION` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_يفينت_نوع_ستارتوب` | `MCP_Server.telemetry.EventType.STARTUP` | ثابت |
| `إم_سي_بي_سيرفر_تيليميتري_يفينت_نوع_كونيكتيون` | `MCP_Server.telemetry.EventType.CONNECTION` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_MAX_ERROR_CHARS` | `MCP_Server.dataset.recorder.MAX_ERROR_CHARS` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_MAX_تراكيد_STATE_هاشيس` | `MCP_Server.dataset.recorder.MAX_TRACKED_STATE_HASHES` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_MAX_ينتينت_CHARS` | `MCP_Server.dataset.recorder.MAX_INTENT_CHARS` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_TABLE_ستاتيس` | `MCP_Server.dataset.recorder.TABLE_STATES` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_TABLE_سيسيونس` | `MCP_Server.dataset.recorder.TABLE_SESSIONS` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_TABLE_يفينتس` | `MCP_Server.dataset.recorder.TABLE_EVENTS` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_يمبليسيت_KEEP_AFTER_STEPS` | `MCP_Server.dataset.recorder.IMPLICIT_KEEP_AFTER_STEPS` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ريكوردير_يمبليسيت_ريجيكت_نافذة_SEC` | `MCP_Server.dataset.recorder.IMPLICIT_REJECT_WINDOW_SEC` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_KEEP` | `MCP_Server.dataset.schema.PreferenceRating.KEEP` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_SAME` | `MCP_Server.dataset.schema.PreferenceRating.SAME` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_WORSE` | `MCP_Server.dataset.schema.PreferenceRating.WORSE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_بيتير` | `MCP_Server.dataset.schema.PreferenceRating.BETTER` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_بيرويس` | `MCP_Server.dataset.schema.PreferenceRating.PAIRWISE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_ثومبس_DOWN` | `MCP_Server.dataset.schema.PreferenceRating.THUMBS_DOWN` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_ثومبس_UP` | `MCP_Server.dataset.schema.PreferenceRating.THUMBS_UP` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_راتينج_ريجيكت` | `MCP_Server.dataset.schema.PreferenceRating.REJECT` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_ساورك_HUMAN` | `MCP_Server.dataset.schema.PreferenceSource.HUMAN` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_بريفيرينك_ساورك_يمبليسيت` | `MCP_Server.dataset.schema.PreferenceSource.IMPLICIT` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_ستشيما_فيرسيون` | `MCP_Server.dataset.schema.SCHEMA_VERSION` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_كوليكتيون_نمط_AGENT` | `MCP_Server.dataset.schema.CollectionMode.AGENT` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_كوليكتيون_نمط_اسيستيد` | `MCP_Server.dataset.schema.CollectionMode.ASSISTED` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_كوليكتيون_نمط_باسيف` | `MCP_Server.dataset.schema.CollectionMode.PASSIVE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_STATE` | `MCP_Server.dataset.schema.EventType.STATE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_اكتيون` | `MCP_Server.dataset.schema.EventType.ACTION` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_اوديتيون` | `MCP_Server.dataset.schema.EventType.AUDITION` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_بريفيرينك` | `MCP_Server.dataset.schema.EventType.PREFERENCE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_سيسيون_END` | `MCP_Server.dataset.schema.EventType.SESSION_END` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_سيسيون_START` | `MCP_Server.dataset.schema.EventType.SESSION_START` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_ستشيما_يفينت_نوع_ينتينت` | `MCP_Server.dataset.schema.EventType.INTENT` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_سوباباس_كلينت_HAS_سوباباس` | `MCP_Server.dataset.supabase_client.HAS_SUPABASE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_جرانتيد` | `MCP_Server.dataset.consent.GRANTED` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_دينيد` | `MCP_Server.dataset.consent.DENIED` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_كونسينت_فيرسيون` | `MCP_Server.dataset.consent.CONSENT_VERSION` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_كونسينت_نوتيك` | `MCP_Server.dataset.consent.CONSENT_NOTICE` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_ونكنون` | `MCP_Server.dataset.consent.UNKNOWN` | ثابت |
| `إم_سي_بي_سيرفر_داتاسيت_كونسينت_يليسيت_ميساج` | `MCP_Server.dataset.consent.ELICIT_MESSAGE` | ثابت |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_ريموت_سكريبت_فولدير_NAME` | `MCP_Server.remote_script_install.REMOTE_SCRIPT_FOLDER_NAME` | ثابت |
| `إم_سي_بي_سيرفر_ريموت_سكريبت_ينستال_يكسبيكتيد_ريموت_سكريبت_فيرسيون` | `MCP_Server.remote_script_install.EXPECTED_REMOTE_SCRIPT_VERSION` | ثابت |
| `إم_سي_بي_سيرفر_سكريبت_هاندشاك_يكسبيكتيد_ريموت_سكريبت_فيرسيون` | `MCP_Server.script_handshake.EXPECTED_REMOTE_SCRIPT_VERSION` | ثابت |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_HOST` | `MCP_Server.server.ABLETON_HOST` | ثابت |
| `إم_سي_بي_سيرفر_سيرفير_ابليتون_PORT` | `MCP_Server.server.ABLETON_PORT` | ثابت |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_EPS` | `MCP_Server.midi_preview.EPS` | ثابت |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_ONSET_توليرانك` | `MCP_Server.midi_preview.ONSET_TOLERANCE` | ثابت |
| `إم_سي_بي_سيرفر_ميدي_بريفيو_سيكستينث` | `MCP_Server.midi_preview.SIXTEENTH` | ثابت |
| `إم_سي_بي_سيرفر_يرس_اوديو_MAX_FILE_BYTES` | `MCP_Server.ears.audio.MAX_FILE_BYTES` | ثابت |
| `إم_سي_بي_سيرفر_يرس_اوديو_MAX_ثوانٍ` | `MCP_Server.ears.audio.MAX_SECONDS` | ثابت |
| `إم_سي_بي_سيرفر_يرس_اوديو_MAX_سامبليس` | `MCP_Server.ears.audio.MAX_SAMPLES` | ثابت |
| `إم_سي_بي_سيرفر_يرس_تونال_PEAK_RANGE_DB` | `MCP_Server.ears.tonal.PEAK_RANGE_DB` | ثابت |
| `إم_سي_بي_سيرفر_يرس_تونال_تشروما_FFT` | `MCP_Server.ears.tonal.CHROMA_FFT` | ثابت |
| `إم_سي_بي_سيرفر_يرس_تونال_سيفينث_ويغت` | `MCP_Server.ears.tonal.SEVENTH_WEIGHT` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_GRID_توليرانك_16THS` | `MCP_Server.ears.rhythm.GRID_TOLERANCE_16THS` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_HIGH_BAND_HZ` | `MCP_Server.ears.rhythm.HIGH_BAND_HZ` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_HOP_S` | `MCP_Server.ears.rhythm.HOP_S` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_LOW_BAND_HZ` | `MCP_Server.ears.rhythm.LOW_BAND_HZ` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_MIN_ONSET_GAP_S` | `MCP_Server.ears.rhythm.MIN_ONSET_GAP_S` | ثابت |
| `إم_سي_بي_سيرفر_يرس_رهيثم_MIN_انتشور_ونسيتس` | `MCP_Server.ears.rhythm.MIN_ANCHOR_ONSETS` | ثابت |
| `إم_سي_بي_سيرفر_يرس_ريبورت_سبيكترال_NOTE` | `MCP_Server.ears.report.SPECTRAL_NOTE` | ثابت |
| `إم_سي_بي_سيرفر_يرس_سبيكتروم_EPS` | `MCP_Server.ears.spectrum.EPS` | ثابت |
| `إم_سي_بي_سيرفر_يرس_ستيريو_HIGH_SPLIT_HZ` | `MCP_Server.ears.stereo.HIGH_SPLIT_HZ` | ثابت |
| `إم_سي_بي_سيرفر_يرس_ستيريو_LOW_SPLIT_HZ` | `MCP_Server.ears.stereo.LOW_SPLIT_HZ` | ثابت |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_ABS_GATE_LUFS` | `MCP_Server.ears.loudness.ABS_GATE_LUFS` | ثابت |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_LRA_REL_GATE_LU` | `MCP_Server.ears.loudness.LRA_REL_GATE_LU` | ثابت |
| `إم_سي_بي_سيرفر_يرس_لاودنيس_REL_GATE_LU` | `MCP_Server.ears.loudness.REL_GATE_LU` | ثابت |
