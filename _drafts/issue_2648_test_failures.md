# Child Issue: #2648 - Test failures (S3 Storage)

## Parent Issue
Original: https://github.com/thoughtbot/paperclip/issues/2648
Created in paperclip-automation-plans: #3

## Issue Summary
Two S3 storage tests are failing due to mock expectation mismatches in Mocha. The tests expect specific method call sequences that do not match actual code behavior.

**Key Code Location:** `spec/paperclip/storage/s3_spec.rb` (lines 892, 929)

**Root Cause:** Updated AWS SDK mock behavior causes test expectations to be unsatisfied - the `empty?` method is called unexpectedly.

## Automation Feasibility
**MEDIUM-HIGH** - These are test infrastructure issues that can be automated:
- Update mock expectations to match actual behavior
- Use more flexible mocking approaches

## Estimated Effort
**Medium (3-5 days)**

## Draft Implementation Plan
1. Analyze failing S3 tests in `spec/paperclip/storage/s3_spec.rb`
2. Update mock expectations for SlowDown and NoSuchBucket error tests
3. Run full RSpec suite to identify other issues
4. Consider migrating from Mocha to RSpec mocks
5. Document mock update strategy

## Acceptance Criteria
- [ ] S3 SlowDown test passes
- [ ] S3 bucket creation test passes
- [ ] Full test suite passes
- [ ] Mock migration strategy documented (if applicable)

## Notes
- This is a DRAFT-ONLY issue
- No notifications will be sent
- Do not assign at this time
- This is a child issue for UC-5 Backlog Grooming Pilot
