# Context 

## When to use Context
* Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language

## Before You Use Context
* Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.

## Caveats
* Because context uses reference identity to determine when to re-render, there are some gotchas that could trigger unintentional renders in consumers when a provider’s parent re-renders.
