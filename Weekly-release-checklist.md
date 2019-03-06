Use this page as a guideline on what you need to do for a FIC release.
In general, there are a few easy steps to follow:
- Make an issue called "[Weekly Release] MM-DD-YYY"
- Add the data from the end of this page, inside the issue.
- Verify that the script is running.
- Create a draft release on this page: [Create a new Draft Release](https://github.com/mozilla-releng/firefox-infra-changelog/releases/new)
- Save everything as Draft.
- Let the next shift know that the Draft is ready for review and to be published.

At the end of the file, you will have the code, which you can copy paste in a new issue.

# Preview:

**Date**: 03/06/2019

**Reviewer**: Danut Labici ([Akhliskun](https://github.com/Akhliskun))
## Known Issues:
- No known issue with this release.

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