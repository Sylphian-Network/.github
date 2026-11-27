# Contributing to Sylphian-Network

Thank you for wanting to help. These add-ons are built for my own site, so I review every change by hand. The rules below keep pull requests small enough for me to do that properly.

## Bug fixes

1. One fix per pull request. If you found three bugs, open three pull requests.
2. Keep the diff small. Change only what the fix needs: no reformatting, renaming or tidying of code nearby.
3. Fill in the pull request template: why the change is needed, steps to reproduce the problem, and steps that show it is fixed.

## New features

Open an issue first and describe what you want to add and why. Do not write code until we have agreed on it in the issue.

A feature pull request without an agreed issue will be closed without review.

## Do not touch

I handle these myself when I release:

- Version numbers: `version_id` and `version_string` in `addon.json`.

If your pull request changes any of these, I will ask you to remove those changes.

## Testing

Only mention testing that I can see or repeat myself. Steps I can follow on a real install count. Tests count if they are included in the pull request and I can run them. Tests or setups that exist only on your machine do not count, so leave them out of the description.

If your change touches install or upgrade steps, test the upgrade from the latest released version of the add-on and say which version that was.

## Pull requests that do not follow these rules

I may close them without a full review. You are welcome to resubmit following the rules above.
