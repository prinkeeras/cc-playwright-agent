# Bash Commands

- Always check what commands are available in ./package.json file before running.
- Use `bun` instead of `npm`.
- Use `bunx` instead of `npx`.
- Never use the git commit command after a task is finished.

# Code Style

- Prefer returning error object instead of throwing errors to avoid the use of try/catch blocks.
- All functions should have clear and concise comment explaining what the do and what parameters it takes as well as what they are used for.
- No need to use React.memo(), useMemo() or useCallback() as react compiler is enabled and it will take care of those types of optimizations.
- Never call electron IPC directly from React Components, they should always go through a hook.

# Planning phase

- When explicity asked to plan or output a plan, put all plans in the ./specs folder at the root of the project. The naming convention should be something like 010-<feature-name>-<version>.md. Analyze all the name of existing plans and increment the prefix number of the highest plan by 10 for the new plan.


# Animations Guidelines
 
## Keep your animations fast
 
- Default to use `ease-out` for most animations.
- Animations should never be longer than 1s (unless it's illustrative), most of them should be around 0.2s to 0.3s.
 
## Easing rules
 
- Don't use built-in CSS easings unless it's `ease` or `linear`.
- Use the following easings for their described use case:
  - **`ease-in`**: (Starts slow, speeds up) Should generally be avoided as it makes the UI feel slow.
    - `ease-in-quad`: `cubic-bezier(.55, .085, .68, .53)`
    - `ease-in-cubic`: `cubic-bezier(.550, .055, .675, .19)`
    - `ease-in-quart`: `cubic-bezier(.895, .03, .685, .22)`
    - `ease-in-quint`: `cubic-bezier(.755, .05, .855, .06)`
    - `ease-in-expo`: `cubic-bezier(.95, .05, .795, .035)`
    - `ease-in-circ`: `cubic-bezier(.6, .04, .98, .335)`
 
  - **`ease-out`**: (Starts fast, slows down) Best for elements entering the screen or user-initiated interactions.
    - `ease-out-quad`: `cubic-bezier(.25, .46, .45, .94)`
    - `ease-out-cubic`: `cubic-bezier(.215, .61, .355, 1)`
    - `ease-out-quart`: `cubic-bezier(.165, .84, .44, 1)`
    - `ease-out-quint`: `cubic-bezier(.23, 1, .32, 1)`
    - `ease-out-expo`: `cubic-bezier(.19, 1, .22, 1)`
    - `ease-out-circ`: `cubic-bezier(.075, .82, .165, 1)`
 
  - **`ease-in-out`**: (Smooth acceleration and deceleration) Perfect for elements moving within the screen.
    - `ease-in-out-quad`: `cubic-bezier(.455, .03, .515, .955)`
    - `ease-in-out-cubic`: `cubic-bezier(.645, .045, .355, 1)`
    - `ease-in-out-quart`: `cubic-bezier(.77, 0, .175, 1)`
    - `ease-in-out-quint`: `cubic-bezier(.86, 0, .07, 1)`
    - `ease-in-out-expo`: `cubic-bezier(1, 0, 0, 1)`
    - `ease-in-out-circ`: `cubic-bezier(.785, .135, .15, .86)`
 
 
## Hover transitions
 
- Use the built-in CSS `ease` with a duration of `200ms` for simple hover transitions like `color`, `background-color`,`opacity`.
- Fall back to easing rules for more complex hover transitions.
- Disable hover transitions on touch devices with the `@media (hover: hover) and (pointer: fine)` media query.
 
## Accessibility
 
- If `transform` is used in the animation, disable it in the `prefers-reduced-motion` media query.
 
## Origin-aware animations
 
- Elements should animate from the trigger. If you open a dropdown or a popover it should animate from the button. Change `transform-origin` according to the trigger position.
 
## Performance
 
- Stick to opacity and transforms when possible. Example: Animate using `transform` instead of `top`, `left`, etc. when trying to move an element.
- Do not animate drag gestures using CSS variables.
- Do not animate blur values higher than 20px.
- Use `will-change` to optimize your animation, but use it only for: `transform`, `opacity`, `clipPath`, `filter`.
- When using Motion/Framer Motion use `transform` instead of `x` or `y` if you need animations to be hardware accelerated.
 
## Spring animations
 
- Default to spring animations when using Framer Motion.
- Avoid using bouncy spring animations unless you are working with drag gestures.


# Next.js

## Hydration Error
If you get this kind of error: "Hydration failed because the server rendered HTML didn't match the client" and it's to do with classNames. Wrap the className with the `cn` function from `@/lib/utils`.

# Performance Optimization Patterns

## Task Store Subscriptions

- **NEVER** subscribe to the entire tasks Map using `taskManagement.use.tasks()` in components that render lists or need counts
- **ALWAYS** use granular selector hooks for specific data:
  - `useActiveTaskCount()` - for counting active tasks
  - `useRunningTaskCount()` - for counting running tasks
  - `useArchivedTasksExist()` - for checking if archived tasks exist
  - `useTaskIds()` - for getting filtered task IDs
  - `useGroupedTasks()` - optimized for structural changes only

## Creating Store-Level Selectors

When creating new hooks that need to access multiple tasks:
1. Use `useSyncExternalStore` directly with `useTaskManagementStore.subscribe`
2. Implement reference caching to prevent unnecessary re-renders
3. Follow the pattern from `use-active-task-count.ts` or `use-task-cost.ts`
4. Note: `useTaskSelector` is only for single-task subscriptions, not store-wide queries

# Project Sepecifics
- Always check what react hooks already exists before adding new ones.

## UI Guidelines

**IMPORTANT**: These guidelines only apply when making any visual modifications or implementing new UI features as well as email templates.

### UI / Email Templates Testing with Subagent

When making any UI changes, you should:

1. **Make Initial Changes**: Implement the requested UI modifications in the code.

2. **Invoke the UI Tester Agent**: Use the Task tool to launch the `ui-tester` subagent with:
   - The URL to test (e.g., "http://localhost:3000/settings")
   - Description of what was changed (e.g., "new button in header")
   - Requirements to verify (e.g., "button should be blue with white text")

3. **Review the Report**: The subagent will provide a detailed testing report including:
   - Responsive design testing at mobile, tablet, and desktop breakpoints
   - Interaction testing with screenshots
   - List of issues found
   - Recommendations for fixes

4. **Iterate**: If issues are found, make the necessary code changes and re-invoke the subagent.

5. **Continue Until Complete**: Repeat steps 2-4 until all issues are resolved.

### Example Usage

```
# After making UI changes to a component
1. Make changes to button component
2. Invoke ui-tester subagent: "Test the new button at http://localhost:3000 - button should be blue with white text and responsive"
3. Review testing report
4. Fix any issues found
5. Re-test until complete
```

### Testing Checklist

The UI tester subagent will verify:
- ✓ Visual appearance matches requirements
- ✓ Spacing and alignment are correct
- ✓ Typography is consistent with design system
- ✓ Colors match the design tokens
- ✓ Interactive elements respond to user actions
- ✓ Animations are smooth and follow guidelines (0.2s-0.3s, ease-out)
- ✓ Responsive design works at mobile, tablet, and desktop sizes
- ✓ Hover states are disabled on touch devices
- ✓ Reduced motion is respected for accessibility
- ✓ No hydration errors occur

### Key Principles

- **Never assume** your changes are correct without visual verification
- **Always use the ui-tester subagent** for UI changes to ensure thorough testing
- **Iterate based on feedback** - make changes based on the subagent's report
- **Test all breakpoints** - ensure responsive design works correctly
