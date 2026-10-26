# Nasar Flow brand rules

Source of truth is flow.nasar.sg and the app icon.

## Palette (light mode)
- Ink #17150F, ink-soft #6B6656, page white #FFFFFF, warm card #F6EFDD
- Gold fill #8E6E1A (solid) with gradient stops #E4C878 / #B8932A / #8E6E1A
- Terracotta #A23B2E (recording state, Arabic badge)

## Hard rule: gold contrast
#B8932A on white is only 2.9:1 (WCAG text needs 4.5:1). Never use it as text.
- Gold used as TEXT/tint must be dark enough on light surfaces and BRIGHTER on dark surfaces (iOS: `Brand.goldDeep`, adaptive).
- Gold used as a FILL behind white content stays fixed and dark (iOS: `Brand.goldSolid`).
Always compute contrast; don't eyeball it.

## Type
DM Serif Display for hero moments only (wordmark, onboarding titles); system font everywhere else.

## Layout principle
White page, gold as an accent (record button, active states, badges), not a page-wide wash. Real dark mode, not an inversion.
