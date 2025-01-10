---
title: FAQ
group: Kit
---
# Importing JSON Resources

Depending on your development stack, importing JSON files may require specific configurations.

## TypeScript Users:
```typescript
import resourceJSON from 'resource.json';
```
Ensure `resolveJsonModule` is enabled in your `tsconfig.json` and the `baseUrl` is configured:
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "resolveJsonModule": true
  }
}
```

## JavaScript Users:

If you're using a bundler (e.g., Bun, Webpack, or Rollup), JSON imports may be supported via the following syntax.

```javascript
import resourceJSON from 'resource.json';
```

Otherwise use the experimental `assert { type: 'json' }` syntax:

```javascript
import resourceJSON from 'resource.json' assert { type: 'json' };
```
---  

# What plugins are included?

## Plugins That are Currently Available
- Network

## Planned Plugins
 - Basic Camera
 - Basic Lighting
 - Gamepad
 - Icon Points
 - Keybinds
 - Event Listener
 - Loader
 - Mobile
 - Pathfinder
 - Recycler
 - Sound
 - State manager
 - Tween
 - Waypoints
 - Utilities

## Want to make your own plugin?

Check out the [Plugin Template](https://github.com/EvitcaStudio/Kit/wiki/FAQ/#how-to-create-custom-plugins) for a quick start.

## Contribution

The official list of kit plugins is static and intended to be generalized for the general public. It is not tailored to a specific game. If you believe this list is missing a plugin that meets the specified criteria, please raise an [issue](https://github.com/EvitcaStudio/Kit/issues) on GitHub and we'll look into adding it.



Just a friendly reminder that just because a plugin you may be looking for doesn't exist here doesn't mean it doesn't exist elsewhere. This is just the official plugins list. Feel free to create and use your own plugins! We’re all for it and even encourage you to share them with the community. But always be sure you know what you're adding and that its safe to use.

--- 

# How to create custom plugins

## Creating a custom plugin

All plugins must have a `name` property as well as define the `onRegistered` event.
A plugin will fail to register if no `name` is found. 
When the `onRegistered` event is fired the plugin is ready to emit events to Kit.
Calling `this.emit` from the plugin will emit a custom event with custom data to pass along to the Kit framework.
Developers using your plugin can listen for your event and do work based on the event and data received.

```ts
import { KitPlugin } from '@evitcastudio/kit';

export class CustomPlugin extends KitPlugin {
    name = 'CustomPlugin';
    onRegistered(): void {
        this.emit({
            event: 'onRegistered',
            data: { foo: 'bar' }
        });
    }
}
```

Don't worry about instantiating your plugin, Kit will handle that for you upon registering.

## Events
You pass along data in the form of an event. An event consists of two properties: `event` for the name of the event, as well as `data` which is shaped as `Record<string, any>`. 

```js
import type { EmitterEvent } from '@evitastudio/kit';

const event: EmitterEvent = {
    event: 'EventName',
    data: {
        foo: 'bar'
    }
}

this.emit(event);
```

## Wrapup

As you can see, making a plugin for the Kit framework is easy. 
You simply wait for the `onRegistered` event and emit any events afterwards. Users of your plugin will have access to the created instance of your class, so be sure to document your plugin.

---  