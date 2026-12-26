# CHANGELOG

All notable changes to this project will be documented in this file.

> **Tags**
>
> - Features
> - Bug Fixes
> - Performance Improvements
> - Dependency Updates
> - Breaking Changes
> - Enhancements
> - Documentation
> - Internal

## v3.0.3 (2026-12-26)

#### Bug Fixes

- fix types not resolving under `moduleResolution` `node16`/`nodenext` by adding file extensions to relative imports ([8d61c1a](https://github.com/sibiraj-s/svelte-tiptap/commit/8d61c1a)), closes [#128](https://github.com/sibiraj-s/svelte-tiptap/issues/128)

#### Internal

- use npm staged publishing ([9e86c83](https://github.com/sibiraj-s/svelte-tiptap/commit/9e86c83))
- remove unused `typescript-transform-extensions` ([8d61c1a](https://github.com/sibiraj-s/svelte-tiptap/commit/8d61c1a))
- bump dependencies

## v3.0.2 (2026-10-02)

#### Bug Fixes

- don't crash if NodeViewWrapper is unmounted immediately ([d21ae3e](https://github.com/sibiraj-s/svelte-tiptap/commit/d21ae3e))
- don't share the `context` map across node views in SvelteNodeViewRenderer ([dd21754](https://github.com/sibiraj-s/svelte-tiptap/commit/dd21754))

#### Documentation

- document passing external data to node views with `context` ([dd21754](https://github.com/sibiraj-s/svelte-tiptap/commit/dd21754))

#### Internal

- migrate demo and tooling to SvelteKit 3 ([b46a0d8](https://github.com/sibiraj-s/svelte-tiptap/commit/b46a0d8))
- add regression tests for teardown, bubble menu node views and ownership warnings ([b417667](https://github.com/sibiraj-s/svelte-tiptap/commit/b417667), [a763178](https://github.com/sibiraj-s/svelte-tiptap/commit/a763178), [eada3f7](https://github.com/sibiraj-s/svelte-tiptap/commit/eada3f7))
- bump dependencies

## v3.0.1 (2025-10-28)

#### Bug Fixes

- fix TypeError during destruction of BubbleMenu and FloatingMenu components ([ecf5de3](https://github.com/sibiraj-s/svelte-tiptap/commit/ecf5de3))

## v3.0.0 (2025-08-16)

#### Breaking Changes

- require tiptap v3 ([85cbe34](https://github.com/sibiraj-s/svelte-tiptap/commit/85cbe34))
- rename tippyOptions to options in bubble-menu and floating-menu ([85cbe34](https://github.com/sibiraj-s/svelte-tiptap/commit/85cbe34))

## v2.2.0 (2025-07-17)

#### Features

- support `context` in SvelteNodeViewRenderer ([79cfaea](https://github.com/sibiraj-s/svelte-tiptap/commit/79cfaea))

#### Bug Fixes

- check if editor exists before un-registering plugin ([c0b58d8](https://github.com/sibiraj-s/svelte-tiptap/commit/c0b58d8))
- prefer `SvelteMap` instead of regular javascript `Map` for NodeViewRenderer ([a2df54e](https://github.com/sibiraj-s/svelte-tiptap/commit/a2df54e))

## v2.1.0 (2024-12-01)

#### Features

- support forwarding `class` prop to editor container ([902ed66](https://github.com/sibiraj-s/svelte-tiptap/commit/902ed66))

## v2.0.3 (2024-11-05)

#### Bug Fixes

- fix types mismatch with tiptap ([3cc6cfb](https://github.com/sibiraj-s/svelte-tiptap/commit/3cc6cfb))

## v2.0.2 (2024-10-30)

#### Bug Fixes

- update README ([d5aebdd](https://github.com/sibiraj-s/svelte-tiptap/commit/d5aebdd))

## v2.0.1 (2024-10-30)

#### Bug Fixes

- update README ([aee74fe](https://github.com/sibiraj-s/svelte-tiptap/commit/aee74fe))

## v2.0.0 (2024-10-30)

#### Breaking Changes

- requires svelte 5 ([6490536](https://github.com/sibiraj-s/svelte-tiptap/commit/6490536))

#### Bug Fixes

- check element exists before mount ([a203650](https://github.com/sibiraj-s/svelte-tiptap/commit/a203650))

## v1.1.3 (2024-05-11)

#### Bug Fixes

- fixed NodeViewRenderer compatibility with typescript target > 2021 ([426a002](https://github.com/sibiraj-s/svelte-tiptap/commit/426a002), [af9fa49](https://github.com/sibiraj-s/svelte-tiptap/commit/af9fa49))

## v1.1.2 (2023-07-24)

#### Bug Fixes

- update nodeview selected prop with text selection ([fe9eefb](https://github.com/sibiraj-s/svelte-tiptap/commit/fe9eefb))

## v1.1.1 (2023-07-12)

#### Bug Fixes

- fix invalid prop, rename `delay` to `updateDelay` ([646f655](https://github.com/sibiraj-s/svelte-tiptap/commit/646f655))
- update SvelteComponent types ([94d54ce](https://github.com/sibiraj-s/svelte-tiptap/commit/94d54ce))

## v1.1.0 (2023-07-02)

#### Features

- allow contents to be rendered inside EditorContent via slot ([e954389](https://github.com/sibiraj-s/svelte-tiptap/commit/e954389))

## v1.0.0 (2023-07-02)

#### Breaking Changes

- requires svelte 4 ([09730bf](https://github.com/sibiraj-s/svelte-tiptap/commit/09730bf))
- requires tiptap v2 stable ([09730bf](https://github.com/sibiraj-s/svelte-tiptap/commit/09730bf))

#### Enhancements

- cleanup SvelteNodeViewRenderer implementation ([844d07a](https://github.com/sibiraj-s/svelte-tiptap/commit/844d07a))

#### Features

- Expose BubbleMenu delay ([2185c94](https://github.com/sibiraj-s/svelte-tiptap/commit/2185c94))

#### Internal

- add npm package provenance ([4065bde](https://github.com/sibiraj-s/svelte-tiptap/commit/4065bde))

## v0.7.0 (2022-12-15)

#### Dependency Updates

- update svelte-kit to v1 stable ([0c204ff](https://github.com/sibiraj-s/svelte-tiptap/commit/0c204ff))
- update tiptap dependencies ([2700dae](https://github.com/sibiraj-s/svelte-tiptap/commit/2700dae))
- update prosemirror dependencies ([52811f2](https://github.com/sibiraj-s/svelte-tiptap/commit/52811f2))
- update svelte to v3.55.0 ([9124b03](https://github.com/sibiraj-s/svelte-tiptap/commit/9124b03))

## v0.6.0 (2022-06-27)

#### Dependency Updates

- update tiptap dependencies ([de57588](https://github.com/sibiraj-s/svelte-tiptap/commit/de57588))

## v0.5.2 (2022-05-30)

#### Bug Fixes

- downgrade package target to ES2021 ([9459818](https://github.com/sibiraj-s/svelte-tiptap/commit/9459818))

## v0.5.1 (2022-05-30)

#### Dependency Updates

- update svelte-kit to v1.0.0-next.345 ([aedbc9d](https://github.com/sibiraj-s/svelte-tiptap/commit/aedbc9d))

## v0.5.0 (2022-05-25)

#### Features

- support dynamic elements in NodeViewWrapper ([df009fe](https://github.com/sibiraj-s/svelte-tiptap/commit/df009fe))
- support custom tag types for NodeViewRenderer ([d54dfe7](https://github.com/sibiraj-s/svelte-tiptap/commit/d54dfe7))

#### Bug Fixes

- fix rendering inline elements ([219de17](https://github.com/sibiraj-s/svelte-tiptap/commit/219de17))

#### Enhancements

- throw if NodeViewWrapper is not used for NodeViews ([decbecf](https://github.com/sibiraj-s/svelte-tiptap/commit/decbecf))

#### Breaking Changes

- require svelte v3.48.0 or greater ([8edfa0c](https://github.com/sibiraj-s/svelte-tiptap/commit/8edfa0c))

## v0.4.7 (2021-12-31)

#### Bug Fixes

- add workaround to fix errors while unmounting floating-menu and bubble-menu ([45feb0c](https://github.com/sibiraj-s/svelte-tiptap/commit/45feb0c))

#### Dependency Updates

- update tiptap peerDependencies ([19db754](https://github.com/sibiraj-s/svelte-tiptap/commit/19db754))
- update devDependencies ([dccf621](https://github.com/sibiraj-s/svelte-tiptap/commit/dccf621), [413e034](https://github.com/sibiraj-s/svelte-tiptap/commit/413e034), [3232324](https://github.com/sibiraj-s/svelte-tiptap/commit/3232324))

### Internal

- update demo site ([a506f91](https://github.com/sibiraj-s/svelte-tiptap/commit/a506f91))

## v0.4.6 (2021-12-31)

#### Dependency Updates

- update tiptap dependencies ([65d461f](https://github.com/sibiraj-s/svelte-tiptap/commit/65d461f))
- update devDependencies ([65d461f](https://github.com/sibiraj-s/svelte-tiptap/commit/65d461f))

## v0.4.5 (2021-12-17)

#### Dependency Updates

- update tiptap dependencies ([53000b1](https://github.com/sibiraj-s/svelte-tiptap/commit/53000b1))
- update devDependencies ([53000b1](https://github.com/sibiraj-s/svelte-tiptap/commit/53000b1))
- update devDependencies ([540d597](https://github.com/sibiraj-s/svelte-tiptap/commit/540d597))

## v0.4.4 (2021-09-28)

#### Dependency Updates

- update tiptap dependencies ([e23e024](https://github.com/sibiraj-s/svelte-tiptap/commit/e23e024))

#### Internal

- enable typescript strict mode ([c023eeb](https://github.com/sibiraj-s/svelte-tiptap/commit/c023eeb))
- setup e2e testing with cypress ([0f138b4](https://github.com/sibiraj-s/svelte-tiptap/commit/0f138b4))

## v0.4.3 (2021-08-13)

#### Dependency Updates

- update tiptap dependencies ([8f68062](https://github.com/sibiraj-s/svelte-tiptap/commit/8f68062))

## v0.4.2 (2021-08-13)

#### Dependency Updates

- update tiptap dependencies ([977d9a5](https://github.com/sibiraj-s/svelte-tiptap/commit/977d9a5))

## v0.4.1 (2021-08-06)

#### Bug Fixes

- publish all build files to npm ([31002f8](https://github.com/sibiraj-s/svelte-tiptap/commit/31002f8))

## v0.4.0 (2021-08-06)

#### Features

- generate type definitions ([8a7e84b](https://github.com/sibiraj-s/svelte-tiptap/commit/8a7e84b))

#### Internal

- migrate to svelte-kit ([8a7e84b](https://github.com/sibiraj-s/svelte-tiptap/commit/8a7e84b))

## v0.3.0 (2021-07-31)

#### Features

- update tiptap dependencies ([f7c3143](https://github.com/sibiraj-s/svelte-tiptap/commit/f7c3143))

## v0.2.0 (2021-07-17)

#### Features

- add `createEditor` method ([f590d5c](https://github.com/sibiraj-s/svelte-tiptap/commit/f590d5c))

## v0.1.1 (2021-07-14)

#### Documentation

- update README ([eec8dc2](https://github.com/sibiraj-s/svelte-tiptap/commit/eec8dc2))

## v0.1.0 (2021-07-14)

Initial Release: Svelte components for Tiptap v2
