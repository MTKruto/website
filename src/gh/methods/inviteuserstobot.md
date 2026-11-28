---
title: inviteUsersToBot
parent: /methods
metas:
  description: Invite multiple users to a bot. User-only.
---

Invite multiple users to a bot.<span class="select-none"> <span class="inline-flex w-fit items-center" style="fontSize:12;whiteSpace:nowrap;wordBreak:keep-all;"><span class="w-fit bg-dbt select-none text-fgt" style="padding:2px 8px;borderRadius:12;">USER-ONLY</span></span> </span>

### Parameters 

<div class="flex flex-col gap-3"><div><div class="font-mono" id="p_botId" data-anchor><span class="font-bold">botId</span><span class="opacity-50">:</span> <a href="/gh/types/id"  >ID</a></div><div class="pl-3"><div class="no-margin">

The identifier of the bot.

</div></div></div><div><div class="font-mono" id="p_userIds" data-anchor><span class="font-bold">userIds</span><span class="opacity-50">:</span> <a href="/gh/types/id"  >ID</a><span class="opacity-50">[]</span></div><div class="pl-3"><div class="no-margin">

The identifiers of the users to invite.

</div></div></div></div>

### Result 

<div class="font-mono"><span>void</span></div>

### Syntax

```ts
await client.inviteUsersToBot(botId, userIds);
```



