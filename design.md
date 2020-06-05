# design

```ts
/**
 * Type of design components
 * (similar to `X.createElement`, except that
 * element tag is predefined and a default
 * class name will be injected if `class` property
 * doesn't exist in `props`; note that if you are
 * specifying custom class names in `props`, you'll
 * need to include the default one to make styles work.)
 */type DesignComponent = (props?: object | null, ...children: unknown[]) => any;

/**
 * Design a type of components
 * @param tag The element tag
 * @param className Default class name(s)
 * @returns A component factory
 */const design: (tag: string, className: string | string[]) => DesignComponent;
```
