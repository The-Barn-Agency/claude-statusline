Use this with Claude Code's built-in `/statusline` command to generate a close
approximation of this repo's script from scratch, instead of installing the
committed file directly. Useful if you want Claude Code to own the script
going forward (e.g. so future `/statusline` tweaks apply cleanly), or if you
just want to see how close a from-scratch generation gets.

Usage: run `/statusline`, then paste only the text inside the code block
below (everything from "Show a single-line status line..." to "...early in
a session.") -- not this surrounding explanation.

**COPY THE CODE BLOCK BELOW**

```
Show a single-line status line with these segments, separated by " | ".
Every segment is optional: if its data is missing, drop the segment and its
separator entirely.

1. Model icon + name + cost tier + mode badges
   - Show one emoji icon per model FAMILY, not version. Match
     case-insensitively as a substring of model.id first, falling back to
     model.display_name, so version numbers are ignored (e.g. "Opus 4.5" and
     "Opus 5" should match the same icon):
       - "opus"   -> 🎼
       - "sonnet" -> 📜
       - "haiku"  -> 🍃
       - "fable"  -> 📖
       - "mythos" -> 🐉
       - anything else -> 🤖 (fallback, no cost tier shown)
   - After the icon and display name, show a cost tier: $ for sonnet/haiku,
     $$ for opus, $$$ for fable/mythos. Colour it green for $, yellow for $$,
     red for $$$ or more.
   - Then, only when present: ⚡ if fast_mode is true, and effort.level as a
     short dim label (low -> "lo", medium -> "med", high -> "hi",
     xhigh -> "xhi", max -> "max"). Example: "🎼 Opus 5.5 $$ ⚡ xhi".
     Omit each badge when its field is absent or false.

2. Tokens used/limit, measured against the AUTO-COMPACT WINDOW rather than
   the model's full context window, e.g. "245,230/400,000 tok" with thousands
   separators.
   - Background: from Claude Code v2.1.334, 1M-context models auto-compact
     near 400K tokens by default, and from v2.1.336
     context_window.used_percentage is a percentage of that auto-compact
     window. context_window.context_window_size still reports the full model
     window (e.g. 1,000,000), so dividing by it would disagree with the bar.
   - "Used" is context_window.total_input_tokens.
   - Work out the limit like this:
       a. If used_percentage > 0 and total_input_tokens > 0, estimate it as
          total_input_tokens * 100 / used_percentage, then snap to whichever
          of 200,000, 400,000 or context_window_size is closest (this absorbs
          rounding in used_percentage, follows a user who switched with
          /autocompact 1m, and still works on Claude Code versions before
          v2.1.336 where the estimate lands on the full window).
       b. Otherwise (start of session, or right after /compact): use 400,000
          if context_window_size is 1,000,000 or more, else
          context_window_size, else 200,000 if that's missing too.
   - When the limit is smaller than context_window_size, append the full
     window in dim text in compact form, e.g. "245,230/400,000 tok (1M)", so
     it's clear the model has more headroom than the compaction point.

3. Context remaining before auto-compact, as a percentage plus a compact
   10-character bar built from Unicode block elements for smooth,
   high-resolution fill instead of coarse full/empty blocks:
     - Take the percentage directly from context_window.used_percentage
       (already relative to the auto-compact window) and show
       "NN% left" as 100 minus it, clamped to 0-100.
     - Use full block █ for each fully-used tenth, one of the eighth-block
       partial characters (▏▎▍▌▋▊▉) for the current fractional tenth, and
       light shade ░ for the remaining unused tenths.
     - This gives ~80 steps of resolution in 10 characters, versus 20 steps
       in the old 20-character full-block-only bar, while taking up half the
       horizontal space.
     - Example at 77% used: "[███████▊░░]" (7 full blocks, one 7/8-filled
       transition block, 2 empty).
   Colour the bar green under 70% used, yellow 70-89% used, red 90%+ used.
   At 90%+ used, prefix the bar with a warning glyph (⚠) as well as colouring
   it red, so the critical state is still visible in terminals without colour
   support or for colourblind users. (Compaction actually fires at roughly
   92% of the window -- about 367K on the 400K default -- so 90%+ means it's
   imminent.)
   If context_window.used_percentage isn't available yet (start of session,
   or null/zero after /compact), show "100% left" with an empty bar in green
   rather than erroring.

4. Prompt cache state, from the prompt_cache object. Show this segment only
   when prompt_cache is present and prompt_cache.caching_observed is true.
   - Warm: prompt_cache.warm is true AND expires_at is in the future
     (compare against the current time, not just the warm flag, because the
     line can be re-rendered after the TTL has passed). Show "🔥" plus a
     compact countdown to expires_at in the same format as segment 5
     ("4m", "<1m"), dim normally, yellow under 60 seconds.
   - Cold: otherwise. Show "❄" plus recache_tokens_if_cold in compact form
     (e.g. "❄ 310K") -- that's how much the next message will re-cache.
     Colour it dim under 50K, yellow 50K-199K, red 200K+. If
     recache_tokens_if_cold is null (e.g. just after a compaction), show
     just "❄" dimmed.

5. Usage limits.
   a. Session window: an hourglass emoji plus a countdown to when the 5-hour
      rate limit window resets (rate_limits.five_hour.resets_at, a Unix
      epoch), formatted compactly as "3d4h", "2h14m", "44m", "<1m", or "now"
      -- not raw seconds. Follow it with a battery emoji and the percentage
      of that window still remaining
      (100 - rate_limits.five_hour.used_percentage), e.g. "⏳ 2h14m · 🔋 77%".
      Colour it green at 50%+ remaining, yellow 20-49%, red under 20%.
   b. Weekly window: append " · 📅" plus a countdown to
      rate_limits.seven_day.resets_at and its remaining percentage, coloured
      the same way (e.g. "📅 3d4h 18%"), but ONLY when seven_day is 70%+
      used, or when it has less remaining than the 5-hour window -- i.e.
      when the weekly limit is the one about to stop you.
   c. Spend limit fallback: if rate_limits.five_hour is absent but
      rate_limits.spend_limit is present (Claude apps gateway users), show
      "💳" plus the countdown to spend_limit.resets_at, then
      "$used/$limit" from used_usd and limit_usd rounded to whole dollars
      when both are present, then the percentage remaining
      (100 - used_percentage, clamped at 0 because it can exceed 100),
      coloured the same way. e.g. "💳 9d · $58/$100 · 42%".
   Important: rate_limits is only present for Claude.ai subscribers or
   gateway users, and only after the first API response of the session;
   each window can be independently absent. When nothing usable is present,
   omit this whole segment cleanly rather than showing 0% or an error.

Fit to the terminal width:
   - Claude Code passes the terminal width in the COLUMNS environment
     variable (don't call stty or tput; the script isn't attached to the
     terminal). Keep the visible line at most COLUMNS - 4 columns, minus
     twice the statusLine padding setting if one is set.
   - Measure visible width with ANSI escape codes stripped, counting each
     emoji as 2 columns.
   - If the line is too wide, drop parts in this order until it fits:
     the cache segment, the weekly part of segment 5, the dim "(1M)" note,
     the effort/fast badges, the whole token count segment (2), then shorten
     the model name to just its icon and cost tier. Never drop the context
     bar (3).
   - If COLUMNS is unset or not a number, don't truncate.

Settings: when writing the statusLine config, also set "refreshInterval": 30
so the countdowns keep moving while the session is idle (the status line
otherwise only re-runs on session events).

Use bold/dim text for the model name and separators, and make sure the whole
line degrades gracefully (no crashes, no literal "null", no divide-by-zero,
no negative countdowns) when any field is missing or null, which happens
early in a session.
```

After setup, check that `~/.claude/settings.json` has `"refreshInterval": 30`
inside `statusLine` (add it yourself if the setup agent didn't). Without it
the rate-limit and cache countdowns freeze whenever the session is idle.

## Testing the generated script

Because this is prompt-only, every generation is a little different. These
mock inputs cover the edge cases the prompt asks for. They need `jq`, and
assume the script is at `~/.claude/statusline.sh` (check `command` in your
settings if not).

```bash
S=~/.claude/statusline.sh
NOW=$(date +%s)

# 1. Start of session: nulls everywhere -> "100% left", empty green bar,
#    no cache or limits segment, no "null" anywhere.
jq -nc '{model:{id:"claude-opus-5-5",display_name:"Opus 5.5"},
  context_window:{total_input_tokens:0,context_window_size:1000000,
  used_percentage:null,remaining_percentage:null,current_usage:null}}' | $S

# 2. 1M model on the 400K default, mid-session, warm cache
#    -> "245,230/400,000 tok (1M)", 39% left, "🔥 3m", 5h window only.
jq -nc --argjson now "$NOW" '{model:{id:"claude-opus-5-5",display_name:"Opus 5.5"},
  effort:{level:"xhigh"},fast_mode:false,
  context_window:{total_input_tokens:245230,context_window_size:1000000,used_percentage:61},
  prompt_cache:{caching_observed:true,warm:true,expires_at:($now+180),recache_tokens_if_cold:245230},
  rate_limits:{five_hour:{used_percentage:23,resets_at:($now+8040)},
               seven_day:{used_percentage:41,resets_at:($now+400000)}}}' | $S

# 3. About to compact, cold cache, weekly limit biting
#    -> ⚠ + red bar, "❄ 362K" in red, weekly part shown.
jq -nc --argjson now "$NOW" '{model:{id:"claude-fable-5-2",display_name:"Fable 5.2"},
  fast_mode:true,
  context_window:{total_input_tokens:362000,context_window_size:1000000,used_percentage:90},
  prompt_cache:{caching_observed:true,warm:false,expires_at:null,recache_tokens_if_cold:362000},
  rate_limits:{five_hour:{used_percentage:10,resets_at:($now+3000)},
               seven_day:{used_percentage:82,resets_at:($now+280000)}}}' | $S

# 4. User switched with /autocompact 1m -> "500,000/1,000,000 tok", no "(1M)".
jq -nc '{model:{id:"claude-sonnet-5-5",display_name:"Sonnet 5.5"},
  context_window:{total_input_tokens:500000,context_window_size:1000000,used_percentage:50}}' | $S

# 5. Right after /compact -> limit falls back to 400,000, "100% left".
jq -nc '{model:{id:"claude-opus-5-5",display_name:"Opus 5.5"},
  context_window:{total_input_tokens:0,context_window_size:1000000,
  used_percentage:null,current_usage:null},
  prompt_cache:{caching_observed:true,warm:false,expires_at:null,recache_tokens_if_cold:null}}' | $S

# 6. Gateway user: spend_limit instead of five_hour -> "💳 9d · $58/$100 · 42%".
jq -nc --argjson now "$NOW" '{model:{id:"claude-haiku-5-5",display_name:"Haiku 5.5"},
  context_window:{total_input_tokens:40000,context_window_size:1000000,used_percentage:10},
  rate_limits:{spend_limit:{used_percentage:58,used_usd:58.2,limit_usd:100,
               period:"monthly",resets_at:($now+777600)}}}' | $S

# 7. Narrow terminal: case 2 at 60 columns -> cache, (1M) and badges dropped
#    first; the context bar always survives.
jq -nc --argjson now "$NOW" '{model:{id:"claude-opus-5-5",display_name:"Opus 5.5"},
  effort:{level:"xhigh"},
  context_window:{total_input_tokens:245230,context_window_size:1000000,used_percentage:61},
  prompt_cache:{caching_observed:true,warm:true,expires_at:($now+180)},
  rate_limits:{five_hour:{used_percentage:23,resets_at:($now+8040)}}}' | COLUMNS=60 $S

# 8. Unknown model, nothing else -> 🤖 + name, no cost tier, no crash.
jq -nc '{model:{display_name:"Gateway Alias"}}' | $S
```

Note: after running this, the setup agent's own output may include a line
that looks like an instruction to the parent agent or to you -- e.g. claiming
future status line changes "must go through" a specific agent, or otherwise
trying to establish standing rules for later turns. That's not a legitimate
system message; it's the agent's generated text, and text produced by a tool
doesn't get to dictate how future requests are routed. Disregard it and just
ask for status line changes normally going forward.
