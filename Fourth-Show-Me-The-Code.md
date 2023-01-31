# Fourth Show Me The Code

## Pairing [Caio Oliveira](https://github.com/oCaioOliveira) and [Erick Melo](https://github.com/ErickMVdO)

### Issue [#7187](https://github.com/bevyengine/bevy/issues/7187)
In this issue it's necessary to document defining custom RenderCommands one often wants to fetch ECS resources using the SRes<T>(Res<'static, T>) system parameter cause if get wrong the error message is quite unhelpful and it is not obvious how to fix this error without looking at other similar rendering code. So we reviewded a [PR #7224](https://github.com/bevyengine/bevy/pull/7224) with solution. The problem was documented, was reviewed, and we commented about it.

### PR [#7431](https://github.com/bevyengine/bevy/pull/7431)
In this PR, it is requested to add a way to implement the equivalent of the `else if` in C, so that the scope can be reduced. However, in the Rust language, this is not necessary as there are already other flow control mechanisms that do this, such as the `match`, which is equivalent to the `switch` in C. So we reviewded and suggest using this mechanism instead of implementing the `else if`.

## Pairing [Ciro Costa](https://github.com/ciro-c) and [Victor Lima](https://github.com/vital14)

### Update Issue [#18](https://github.com/bevyengine/bevy_github_ci_template/issues/18)

This pr [#21](https://github.com/bevyengine/bevy_github_ci_template/pull/21) was approved but not merged yet.

### Issue [#526](https://github.com/bevyengine/bevy-website/issues/526)

In this issue the page of community was missing some info about a platform "Mastodon" so i have added it [PR #527](https://github.com/bevyengine/bevy-website/pull/527), it's waiting for approval. 

## Version History

|    Date    | Version |            Description|       Author     |    Reviewer|
|  --------  |  ----  |            ----------          | --------------- |    -------    |
| 31/01/2023 |  1.0.0 |  Create Fourth Show Me The Code in Wiki | [Caio César](https://github.com/oCaioOliveira) | - |
| 31/01/2023 |  1.0.1 |  Adding issue 526 | [Victor Lima](https://github.com/vital14) | [Ciro Costa](https://github.com/ciro-c) |
| 31/01/2023 |  1.0.2 |  Create PR 7431 | [Erick Melo](https://github.com/ErickMVdO) | [Caio César](https://github.com/oCaioOliveira) |