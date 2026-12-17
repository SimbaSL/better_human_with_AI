# Pre-launch test checklist

_Run by the `tester` agent (mode: pre-launch) before anything goes public. Each line: pass, fail, or not tested, with evidence. Ship only with **zero fails in "Must pass"**. Lines that don't apply to the milestone are marked n/a with a reason._

## Must pass

**Works**
- [ ] Every page loads with no console errors (Chrome, Safari, Firefox; latest versions)
- [ ] Phone (375 px wide) and desktop (1440 px) layouts match the approved mockup
- [ ] Main flow works end to end for each tool: do the action, see HP, sign out and back in, HP still there
- [ ] Daily limit per area holds (can't farm HP by repeated taps)
- [ ] All links and buttons go somewhere real
- [ ] All tests and lint pass in CI on the release commit

**Content**
- [ ] All copy matches `DECISIONS.md` (hero lines, role names, plan text)
- [ ] No placeholder or lorem ipsum text, no "TODO"
- [ ] Example data is labelled as an example
- [ ] Calories and nutrition always say "estimate" (food tool)
- [ ] No HP for eating less or losing weight anywhere

**Legal and privacy** (from `legal-check`)
- [ ] Images and video are our own generated assets; model terms checked and linked
- [ ] No copyrighted music
- [ ] Cookie or analytics notice present if any tracking is used
- [ ] Privacy policy and terms linked (M2 onwards)
- [ ] Health data: consent recorded, stored as decided, makers see totals only (M1 onwards)

**Security**
- [ ] No secrets, keys or tokens in the repo or the page source
- [ ] HTTPS on the public URL
- [ ] Forms and uploads reject bad input (M1 onwards)
- [ ] No email addresses or personal data committed to the repo

**Accessibility**
- [ ] Text contrast at least WCAG AA (4.5:1 for body text)
- [ ] Role shades also have an icon (colour-blind users)
- [ ] Works with keyboard only; images and video have alt text or captions

## Should pass
- [ ] Page weight under 3 MB on first load; video loads after the text
- [ ] Lighthouse performance score of 80 or more on mobile
- [ ] Goal metrics are being counted (taps on day 1, returns within 7 days)
- [ ] Rollback plan: the previous version can be put back in one step

## Sign-off
- Tester verdict and date:
- Kimi approval to launch (decision card link):
