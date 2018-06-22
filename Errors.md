
### Boot failed, <component> is not registered
> This error occurs in `@gondel/core` at `GondelComponentStarter#constructComponent`

tbd.

### Component not found in DOM
> This error occurs in `@gondel/core` at `GondelDomUtils#getComponentByDomNode`

Could not find any Gondel component in namespace ${namespace} on node ${firstNode}. This usually happens when the DOM content was modified by a third-party tool. Use `isComponentMounted()` to check if the component is mounted.

### Invalid handler name

Invalid handler name '${handler}' use '_${handler}' instead.