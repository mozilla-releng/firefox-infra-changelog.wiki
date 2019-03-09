Use this page as a guideline on what you need to do for a FIC release.

In general, there are a few easy steps to follow:

Part 1 - Handling the issue:
- Make an issue called "[Weekly Release] MM-DD-YYY"
- Add the data from the end of this page, under the "**Template to be used in issues:**" section.
- Verify that the script is running, based on the checklist.

Part 2 - Handling the release:
- Create a release on this page: [Create a new Draft Release](https://github.com/mozilla-releng/firefox-infra-changelog/releases/new)
- Add the data from the end of this page, under the "**Template to be used in release:**" section.
- Save everything **as Draft**.
- Let the next shift know that the Draft is ready for review and to be published.


# Help:
If you are struggling please check the following release and see how the everything should look:
- Issue [[Weekly Release] 03-08-2019](https://github.com/mozilla-releng/firefox-infra-changelog/issues/286)
- Release [[Weekly Release] 03-08-2019](https://github.com/mozilla-releng/firefox-infra-changelog/releases/tag/1.1.0)

# Template to be used in issues:
```
**Date**: DATE-HERE in MM-DD-YYYY format
**Reviewer**: YOUR NAME (GITHUB-USERNAME)

## Known Issues:
- List of issue
- List of issue
- List of issue
- List of issue
- List of issue

## Status:
- [ ] Script is running on normal mode (-c)
- [ ] Script is running on verbose mode (-c -l)
- [ ] Script is running only for Github repositories (-g)
- [ ] Script is running only for Mercurial repositories (-hg)
- [ ] Script is running on manual mode (-m build-puppet)

## Changelog:
- Changelog here [PR Link here]
- Changelog here [PR Link here]
- Changelog here [PR Link here]
- Changelog here [PR Link here]
```

# Template to be used in Release:
```
**Date**: DATE-HERE in MM-DD-YYYY format

**Reviewer**: YOUR NAME (GITHUB-USERNAME)
## Known Issues:
- List of issue
- List of issue
- List of issue
- List of issue
- List of issue

## Changelog:
- Changelog here [PR Link here]
- Changelog here [PR Link here]
- Changelog here [PR Link here]
- Changelog here [PR Link here]
```