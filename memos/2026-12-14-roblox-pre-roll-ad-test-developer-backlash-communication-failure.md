tags:: [[$RBLX]], [[Roblox]], [[advertising]], [[pre-roll-ads]], [[video-ads]], [[developer-relations]], [[UGC]], [[Roblox-Plus]], [[X-post]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-14
file-updated-at:: 2026-12-15

- ## Roblox's pre-roll ad test: one day's notice set off a developer panic that a better announcement would have avoided
	- **Source**: [X post](https://x.com/EvanZir/status/2132653030977814614) by Roblox developer Evanbear1 (@EvanZir), December 14, 2026, about 13K views at the time of capture. It is an update quoting Evanbear1's own post from about 11 hours earlier, plus replies. The investor supplied the text.
	- **What happened**: Roblox announced on the DevForum that pre-roll video ads would start the next day, with no opt-out and a new API released the same day. Evanbear1's first post read it as a full rollout that required developers to patch their games within 24 hours. A senior Roblox employee on the feature then reached out privately to explain it was a **small test**, with about **60 days** for developers to adapt.
	- **The PR failure (Evanbear1's words)**: "I do wish it had all been in the announcement though, because most of today's panic came from not knowing any of it."
	- Related:
		- [[2026-11-12-stratechery-baszucki-roblox-aggregating-play-market]]: Baszucki on bringing back short, skippable pre-roll during 5–7-second game loads, after an earlier 30–45-second test was pulled.
		- [[RBLX-2026-Q3]]: Roblox plans skippable pre-roll to grow first-party ad inventory.
		- [[2026-11-13-roblox-developer-economics-college-play-and-platform-friction]]: earlier developer friction with the platform.
		- [[Roblox-RBLX-thesis]]: ads as the second revenue leg.
- ## The First Post: How Developers Read the Announcement
	- **"Roblox's pre-roll ads are so much worse than I imagined."**
	- **Timing**: rolling out "TOMORROW, no opt-out."
	- **The technical problem**: the game loads *behind* the ad. Games with an intro cutscene, or that drop players straight into an active match, would play out while the player is still watching the ad.
	- **Roblox's fix**: a new DevForum API that holds a game's code until the ad finishes. Games that don't add it by the next day would still run during the ad.
	- **The demand**: postpone, or make the ads off by default. "One day's notice is completely unacceptable."
- ## The Update: What Roblox Said Privately
	- | Point | What Evanbear1 was told |
	  | --- | --- |
	  | **Scope** | A **small test**, not the full rollout: a small set of users on a subset of games, mainly to test the technology and gather data on the player experience |
	  | **Pre-checks** | Every game in the test was checked beforehand by Roblox's **AI agents and human reviewers** to make sure the ad doesn't break gameplay. The goal: no game breaks for any player |
	  | **Load time** | The ad loads while the game loads, so for most games players shouldn't wait any longer than they already do |
	  | **Games at risk** | Games that load very fast (**under about 5 seconds**), which could be ready while the ad is still playing. For them, Roblox is adding Studio playtesting, updated auto-spawn and a status API |
	  | **Time to patch** | About **60 days**. For most developers, nothing to do before January. Roblox said it would rather developers focus on their Christmas updates |
	- **Correction**: "you do not need to rush out a patch tonight."
- ## Where Evanbear1 Still Stands
	- **Who it's for**: "Ads on Roblox haven't been the most successful thing overall, so some of us are skeptical about who this is really for."
	- **What makes Roblox special**: jumping in and out of games quickly with no ads in the way, "unlike most mobile games." Evanbear1 hopes Roblox watches long-term player engagement closely as the ads expand.
	- **Wait and see**: Evanbear1 will judge the test on what actually happens.
- ## Replies (selected)
	- **Roblox responds to loud voices**: "Roblox is always so quick to respond to you." Evanbear1: "The louder you are I guess."
	- **No developer opt-out**: unskippable-by-developer ads undercut a key appeal of Roblox, free games with no ads, and would be especially bad for narrative games.
	- **Hopping between games**: being shown ads to try new games will be "super annoying" for players who can't or won't pay for **Roblox Plus**. (The reply implies Plus removes the ads. The thread doesn't confirm it.)
	- **Low-end devices**: video ads could crash devices with little RAM, given Roblox's memory leaks. A static image would be fine.
	- **Format**: put ads in a corner rather than full screen. Use the slot to promote other Roblox games instead.
	- **Kids' patience**: "Kids will have patience to see ads?"
	- **Revenue share**: one developer doesn't want the ads in their game even with a "70% share" of revenue. A later post says this is developers' share of pre-roll ad revenue (see the pro-ad take below).
- ## The Pro-Ad Take: "Literally Roblox developers' wet dream" (added 2026-12-15)
	- **Source**: X post by Belt (@demonbelthd), December 15, 2026, about 31K views, quoting Evanbear1's original post, plus the replies (user-provided text).
	- **Belt's case for the ads**:
		- **Developers get paid**: developers receive **70% of the revenue** from the pre-roll ads. Belt says that's because 30% is Roblox's standard cut, and expects it to stay.
		- **Paid per click**: games are paid per visit, so **good thumbnails matter even more**.
		- **Helps low-monetization games**: games with little in-game monetization can now earn from traffic, which funds their development.
		- **No extra wait**: the game loads behind the ad, so a player is "either staring at a black screen for 5s or watching an ad for 5s."
		- **Ad quality**: each ad gets a manual review by a human.
		- **Churn won't happen**: "Nobody is going to quit Roblox just because they added ads." Opponents are "Anti AI, Free schlep, #BringOldRobloxBack."
		- **His one concession**, after pushback: developers should at least be able to **opt out**, though he thinks opting out would be unwise because they'd lose revenue.
	- **Replies**:
		- | Side | Argument |
		  | --- | --- |
		  | **For** | "Nobody quit the PS5. Nobody quit GTA. Nobody will quit Roblox." Even if a player leaves quickly, they still watch the ad, so **visit counts matter again**, and hopefully human-made thumbnails win. Roblox is "doing what is best for their platforms in the years to come" |
		  | **Against** | No developer opt-out could be a "MASSIVE mistake": players may lose interest before entering a game a developer spent months polishing. Loading goes from ~3 to over 5 seconds. Players "leave instantly" on seeing an ad, for example when joining a PvP match in Blox Fruits. Ads irrelevant to players ("lawn mowers"); show other Roblox games instead. Fear of TikTok-style monetization drawing more government scrutiny |
		  | **Practical** | Cutscenes and loading screens break, and developers wanted more time. Developers of drop-in minigame games ask whether they can skip their own loading screens for players who saw an ad |
	- **What this adds**:
		- **The revenue share**: it settles the earlier thread's "70% share": developers get **70% of pre-roll ad revenue**, per Belt, though this isn't confirmed by Roblox in the thread.
		- **Developers are split**: some see new income from traffic that rewards discovery (visits and thumbnails), while others see a risk to first impressions and engagement.

- ## Read-Through for \$RBLX (my framing)
	- **The product looks reasonable; the communication failed**: per Roblox's own account, the test is small, pre-checked, adds little or no wait for most games and gives about 60 days to adapt. None of that was in the announcement. One day's notice with "no opt-out" read as a forced rollout, and the explanation came only privately, to one vocal developer.
	- **A recurring pattern**: this is the second time pre-roll has drawn pushback. The earlier 30–45-second test was pulled. Roblox now has to manage developer trust as well as the ad format.
	- **Why it matters for the thesis**: ads are the second revenue leg, and pre-roll is first-party inventory that Roblox controls directly, unlike rewarded video, which developers opt into. Inventory Roblox can sell without each developer's consent scales much faster.
	- **The risk**: friction at game load hits game-hopping, the behavior that Roblox's discovery and the "aggregator of play" strategy depend on. If ads lengthen loads or slow hopping, engagement could fall, which is what Evanbear1 asks Roblox to watch.
	- **Roblox Plus**: if Plus removes pre-roll, as one reply implies, ads also become a reason to subscribe. That is the familiar YouTube Premium playbook (*my inference*).
	- **What to watch**: whether Roblox publishes test results, whether game sessions per user or D1 retention dip in test games, whether a developer opt-out or revenue share appears, and how the ad load compares with typical game-load times.
	- **Caveats**: one developer's account of a private conversation, plus anonymous replies. Roblox's DevForum announcement isn't quoted directly.
