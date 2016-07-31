In an effort to clean up the bot's code, [event and plugin systems was introduced](https://github.com/OpenPoGo/OpenPoGoBot/commit/7589c69c13e02d0078bf0ab57f6d2a0a4b977e90). It has since been expanded to allow pipeline-based processing for events, allowing the bot to transition from its brittle current worker-based system to this new architecture.

This is a brief overview of how this works:
1. The bot sets up the plugin manager.
2. The plugin manager loads all plugins in `/plugins` that have not been excluded from running via the bot configuration.
3. Each plugin imports the global event manager instance and registers its event handlers using `manager.on`. All parameters to event handlers should be appropriately named and should use default arguments where appropriate.
4. When the bot instance has an event occur, it fires `manager.fire_with_context`, passing itself as the `bot` argument.
5. The event manager looks up the event and triggers all associated event handlers, passing them the event name and bot context as named parameters along with any other arguments passed in by the bot.