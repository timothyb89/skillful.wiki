Skillful emits a number of events on the Forge event bus. A complete list of these events along with detailed documentation can be found in [the javadoc](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/package-summary.html), but short summaries are reproduced here.

Server Events
-------------
 * [`SkillfulProgressEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulProgressEvent.html): dispatched before progress is added to a skill. Can be canceled.
 * [`SkillfulLevelUpEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulLevelUpEvent.html): dispatched after a player's skill's level has increased following a progress event.
 * [`SkillfulPerkPurchaseEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulPerkPurchaseEvent.html): dispatched when a perk has been acquired by a player. Can be canceled.
 * [`SkillfulEffectToggleEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulEffectToggledEvent.html): dispatched when an effect is turned on or off. Also dispatched on the client.

Client Events
-------------
 * [`SkillfulEffectToggledEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulEffectToggledEvent.html): dispatched when an effect is turned on or off. Also dispatched on the server.
 * [`SkillfulClientInfoUpdatedEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulClientInfoUpdatedEvent.html): dispatched to inform the client of some change to the player's skill info.
 * [`SkillfulClientPerkActivateErrorEvent`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/event/SkillfulClientPerkActivateErrorEvent.html): dispatched when the server returns an error following a sent perk activation request. This can be used to display the error in chat or another UI (e.g. "cooldown not finished").

