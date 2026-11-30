<!-- markdownlint-disable MD041 -->

A **blueprint** is a starting point you clone. A **topology** is your own private
copy of one. Everything on this page is about moving between those two.

The **Library** is where your saved topologies live, and where blueprints your
team has published show up. Open it from the toolbar. On a fresh instance both
halves are empty, and it tells you so:

![The Library dialog with two sections. Your topologies reads: your private saved topologies, publish one to offer it as a blueprint others can clone, delete removes it and all its revisions; then nothing saved yet, use Load blueprint in the toolbar to start from a shipped blueprint, or build one and Save it. Blueprints reads: published starters to clone, a clone is a private copy you own, the blueprint itself stays read only; then no blueprints yet, shipped starting points are under Load blueprint in the toolbar.](images/canvas-library.png)

Shipped starting points are **not** in the Library. They are under **Load
blueprint** in the toolbar and in the palette. The Library fills up only as you
and your team save and publish your own.

## Start from a shipped blueprint

Press **Load blueprint**, or pick one from the top of the palette.

- **Defense blueprints** (the GOAD family) open **locked**. Dragging, connecting,
  deleting, resizing and editing are all disabled so you cannot damage the
  baseline while you read it. Press **Unlock to edit** when you want to change it.
- **Offense blueprints** open editable, because they are meant to be grown from
  rather than studied.

Loading never touches the shipped file. You get an unsaved draft. Press **Save**
and it becomes a private topology of your own, while the blueprint stays exactly
as shipped for the next person.

## Save your own

**Save** stores the topology privately in your account, under **Your topologies**
in the Library. You own it and it stays editable. Saving again adds a version,
and the version number shows beside the name.

**Duplicate** makes another private copy with no link back to the original.

## Publish one for your team

From **Your topologies** in the Library, press **Publish**. The topology moves
into the Library's **Blueprints** list, where anyone can clone it. It is not
copied and it stays yours to edit. A clone takes the version that was current
when you published; publishing again releases your latest.

**Unpublish** moves it back. It has no effect on anyone who already cloned it,
because a clone is independent from the moment it is made.

## Clone someone else's

Press **Use this** on any blueprint in the Library. You always get a new private
copy that you own. That is true of your own published blueprints too: cloning
never edits the shared blueprint, only your copy of it.

    Save (private)  ->  Publish (shared starting point)  ->  Clone (their own private copy)

## Before you publish, know what "your team" means

redStackPRO has no login, no operator identity and no org boundary of its own.
The running instance trusts whoever reaches it and is single-tenant. On SQLite,
or on the single-instance Postgres profile, "your team" is everyone who can reach
that instance: they see published blueprints and can clone them. There is no
per-operator isolation separating one person's Library from another's.

If publishing needs to be scoped to particular people, do not rely on
redStackPRO for that boundary. Put the instance somewhere only those people can
reach.

See [[Concepts]] for how blueprints and topologies sit in the rest of the model,
and [[Getting Started]] for loading your first one.
