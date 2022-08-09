### Intro

In Punchy we use dynamic state system to represent our fighter state machine. It uses a couple of Bevy's more dynamic features such as `Reflect` to allow us to have any number of different states for the fighter, which we do not need know at compile time. This may sound like it's only useful for scripting, and though it does make scripted attacks _way_ easier to implement later, it is still absolutely useful and utilized in the current state system completely irrespective of any scripting effort.

Here we walk through through it, how it works, and why it helps.

### Explanation

When we want to express the intent to transition to a new state we do something like this:

```rust
if action_state.just_pressed(PlayerAction::Attack) {
    transition_intents.push_back(StateTransition::new(
        Attacking::default(),
        Attacking::PRIORITY,
        false,
    ));
}
```

We express the desired to add an `Attacking` component to the fighter, and we push it into the `VecDeque`.

Later in the same function we do this:

```rust
transition_intents.push_back(StateTransition::new(
    Throwing,
    Throwing::PRIORITY,
    true,
));
```

Here we express the desire to add a _different_ component to the fighter, but we are pushing the intent to the _same_ `VecDeque`!

This means we have to "erase" the component type so that we can store multiple different component types in the same `VecDeque`. This is conceptually similar to needing to do a `Vec<Box<dyn Any>>` if you want to store multiple different types in the same vector.

This type erasure is manged by the `StateTransition::new` function. It boxes the value and erases it's type while also querying the Bevy type registry to get the info needed to add the component to an entity later. And all that gets stored in the `StateTransition`, along with the `priority` and `is_additive` options.

Finally, when we are looping through state transition intents and deciding which one to transition to we do this:

```rust
if intent.priority > current_state_priority {
    // Apply the state
    intent.apply::<CurrentState>(entity, commands);
}
```

We are saying that we want to take the component stored in the `StateTransition` `intent` and add it to the fighter, even though we don't know what component that is, because it's been type erased.

After my latest commit, to get rid of the confusing commands stuff, `StateTransition::apply` looks like this:

```rust
pub fn apply<CurrentState: Component>(self, entity: Entity, commands: &mut Commands) -> bool {
    if !self.is_additive {
        commands.entity(entity).remove::<CurrentState>();
    }

    commands.add(move |world: &mut World| {
        // Insert the component stored in this state transition onto the entity
        self.reflect_component
            .insert(world, entity, self.data.as_reflect());
    });

    self.is_additive
}
```

The `reflect_component` has the type information needed to insert a new instance of the type-erased component onto the entity with the `insert` function. And we must pass it the `world`, the `entity` to add the component to, and our `Box<dyn Reflect>` which contains our actual component data.

### Conclusion

That completes the workflow and allows us to store a bunch of transitions to any kind of new state in a single queue. And using components instead of an enum allows us to use the awesome Bevy component filtering syntax in our queries.

All that has "nothing" to do with scripting. But it does make it trivial for a script to decide to emit a state transition intent for a new, unknown state, that is handled by the script. As long as the priority is higher than the existing state, the state will transition in the Rust system, and at that point the script state handler takes over and can control the player however it wants at that point. Voilà! You have a new attack/status effect/whatever without modifying core.

And this pattern, again, is helpful even if we only ever wrote Rust.

- - -

Discussion: [#211](https://github.com/fishfolks/punchy/pull/211) \
PR: [#203](https://github.com/fishfolks/punchy/pull/203)