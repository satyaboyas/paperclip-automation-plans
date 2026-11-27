# Child Issue: #2698 - "attachment" type migration error in Rails 7

## Parent Issue
Original: https://github.com/thoughtbot/paperclip/issues/2698
Created in paperclip-automation-plans: #2

## Issue Summary
Rails 7 migrations fail with `wrong number of arguments (given 3, expected 2)` when using `t.attachment` due to changes in how `t.column` accepts options.

**Key Code Location:** `lib/paperclip/schema.rb`

**Root Cause:** The `column` method signature changed in Rails 7, requiring splat (`*column_options`) instead of passing `column_options` directly.

## Automation Feasibility
**HIGH** - User provided a clear fix:
```diff
-            column("#{attachment_name}_#{column_name}", column_type, column_options)
+            column("#{attachment_name}_#{column_name}", column_type, *column_options)
```

## Estimated Effort
**Low (1-2 days)**

## Draft Implementation Plan
1. Create Rails 7 compatibility test
2. Update `lib/paperclip/schema.rb` with splat fix
3. Verify backwards compatibility with Rails 5.2-6.1
4. Run full test suite
5. Add to CHANGELOG

## Acceptance Criteria
- [ ] Rails 7 migration compatibility test passes
- [ ] Fix applied to schema.rb
- [ ] Backwards compatibility verified (Rails 5.2-6.1)
- [ ] Full test suite passes
- [ ] CHANGELOG updated

## Notes
- This is a DRAFT-ONLY issue
- No notifications will be sent
- Do not assign at this time
- This is a child issue for UC-5 Backlog Grooming Pilot
