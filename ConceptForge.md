## Issues with large-content in games
Years ago the content was small enough we could hand tune every detail.
Over the years the scale of games grew drastically.
We'd like to keep control over all of the details.
Yet, in practice we can't handle the scale.
We keep using the same pipelines set up in a different century.
We end up accumulating content, barely ever changing how do we make them.

Especially in AAA games it's not rare to see the scale previously unimaginable.
For example in Assasin's creed games the player state machine can have 15 levels deep.
That's at least several thousands of states. Tens of thousands parameters.

In theory you can fine tune all of them. You want a full control.
In practice the scale makes it impossible.

A seemingly simple request might require a massive amount of work for understanding the graph.
The original intention in the graph is stored implicitly and requires guessing:
* why this part is there
* what's assumed to hold 
* and what might break when changed

Teams eventually avoid making substantial making fundamental changes all together.
The control we craved becomes only theoretical.
We keep accumulating content, barely ever changing it.

## Why it happens?

Requirements tend to change drastically over time.
When it happens technical debt accumulates.
At some point it restricts what can we do.
Rework becomes necessary to keep moving forward.

A content representation can be divided into different categories:
* **What** the content is: concrete data an engine is using.
    - A mesh stored as a triangle soup.
    - An animation stored as a single Pose.
    - A level stored as a collection of object positions & other properties.
* **How** the content was constructed. Sometimes called "a non destructive workflow".
    - A meshes stored as a graph ( e.g. Houdini or Blenders geometry nodes).
    - An animation stored as a graph producing a pose.
    - A level stored as a set of procedurall rules.
* **Why** it was even made. The purpose/intention author had while creating.

You can observe that amount of rework differs between those categories.
> Author intention < Why < How < What < Runtime

Whenever intention changes all susequent layers have to be reconsidered as well.
That's why it's crucial what do we store in our data.
The mismatch results in rigid workflows, where it's cheaper to throw the work away.