# Child Issue: #2708 - ContentTypeDetector false positive from Mime

## Parent Issue
Original: https://github.com/thoughtbot/paperclip/issues/2708
Created in paperclip-automation-plans: #1

## Issue Summary
The ContentTypeDetector incorrectly prioritizes `type_from_mime_magic` over `type_from_file_command`, causing false positives when detecting binary file types (e.g., gltf .bin files detected as image/jpeg).

**Key Code Location:** `lib/paperclip/content_type_detector.rb`

**Root Cause:** The `detect` method uses `type_from_file_contents` which is `type_from_mime_magic || type_from_file_command`, always returning the first value. Then `calculated_type_matches` uses this result, even when the mime magic detection is wrong but `type_from_file_command` is correct.

## Automation Feasibility
**HIGH** - The user has provided a complete fix:
```ruby
module Paperclip
  class ContentTypeDetector
    def calculated_type_matches
      possible_types.select do |content_type|
        [type_from_mime_magic, type_from_file_command].include?(content_type)
      end
    end
  end
end
```

## Estimated Effort
**Medium (3-5 days)**

## Draft Implementation Plan
1. Create test case demonstrating the bug with gltf binary files
2. Implement the fix in `lib/paperclip/content_type_detector.rb`
3. Run existing tests to ensure no regressions
4. Add edge case tests for various binary file types
5. Update CHANGELOG with fix description

## Acceptance Criteria
- [ ] Test case for gltf binary file detection passes
- [ ] Fix implemented in ContentTypeDetector
- [ ] All existing tests pass
- [ ] Edge case tests added for other binary types
- [ ] CHANGELOG updated

## Notes
- This is a DRAFT-ONLY issue
- No notifications will be sent
- Do not assign at this time
- This is a child issue for UC-5 Backlog Grooming Pilot
