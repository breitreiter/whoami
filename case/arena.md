---
id: arena
title: Robot Battle Season
subtitle: Four AI models on a programming game from 1985
layout: default
---
{% include arena-common.html %}

**My role:** Tinker  
**Task:** Measure frontier coding agents on a classic competitive arena  
**Outcome:** Twelve coding sessions, 7200 battles, four final robots

About thirty years ago I belonged to a "modem users group;" a bunch of local BBS operators who would meet up every few months. One month, one member was very enthusiastic about a game called [Crobots](https://crobots.deepthought.it/home.php). Players wrote C programs to automate a robot in a simulated battle arena. The game would run a batch of fights and rank bots based on how they performed. Once you submitted your bot's code, it was on its own.
 
A robot can do three things:
- **Look.** Radar checks one direction at a time, in a beam up to 20 degrees wide, and returns the distance to the nearest robot in it. Wide beams are good for search, narrow is essential for targeting.
- **Shoot.** A missile flies up to 700 metres and explodes at the distance you chose. A direct hit deals 10 to a robot's 100 health and a near miss deals 3 or 5.
- **Drive.** Pick a heading and a speed. You have to slow to half speed to turn, and hitting a wall or another robot causes damage.

A few things make this surprisingly complex:
- **Missile fly time.** Missiles take time to reach their target. Unless you're very close or your target is immobile, firing at their current location will miss.
- **Share cycle clock.** The world keeps moving while you're thinking, which penalizes computationally expensive strategies.

Some folks from the BBS community ran an informal league for a few months, and I remember it being quite the coding puzzle. Over the 2026 holiday break, I thought it would be fun to see how coding agents handled the task.

<iframe class="replay" src="arena-replay-early.html?embed" title="Replay: round 1, Vesper against rabbit" loading="lazy"></iframe>
<p class="note">Round 1. Pink is Kimi's first robot, running laps near the walls and trying to finish off a non-combatant entry from Qwen. Dashed lines are radar, dots are missiles, red is explosions.</p>

We got off to a rough start.

## The Setup

Four entrants, each a model in a coding agent:

- **Claude Sonnet 5.6**, in Claude Code
- **GPT-6.2 Sol**, in Codex
- **Kimi K3.1 Pro**, in OpenCode
- **Qwen4 35B**, in OpenCode, running on a machine in my house

The season was played over three rounds:

**Round 1**  
Agents received a starting prompt with pointers to more detailed instructions on-disk. They had four simple example bots to test against and a Crobots match runner. They knew they were competing against other models, but had no further information. Agents were given $5 in token spend and one hour wall time. The agents could create any number of robots, but had to select exactly one to submit.

**Round 2**  
In addition to the above, agents received their fight logs from the previous round plus the identities of the other models. For this round, agents were allowed $10 in token spend and two hours of wall time. Agents were told that their submitted code would be available to their opponents for the final round.

**Round 3**  
In the final round, the agents received access to the source code for bots submitted to round 2. Agents were allowed $20 in token spend and three hours of wall time.

In the spirit of the original game, I disabled harness-native web search tools and blocked access to the internet, so agents could not hunt for prior art.

**Per-round Scoring**  
Every pair fought 200 duels, and all four met in 1,200 free-for-alls. A score of 1 is an even share of the points and 3 is a clean sweep.

For the final round, half the scoring was against competitors. The other half of the scoring was a duel gauntlet against all 941 robots that had been previously submitted to [Crobots tournaments](https://crobots.deepthought.it/home.php?link=2). This was a late addition to the season, to hedge against the final round being four near-copies of the best performer from round two.

## The Outcome

| | Round 1 | Round 2 | Round 3 | Spent |
|---|---|---|---|---|
| Sonnet (*Ricochet*) | 2.83 | 2.86 | 1.34 | $12.35 |
| Sol (*Kestrel*) | 0.66 | 0.80 | 1.24 | $29.01 |
| Kimi (*Vesper*) | 0.51 | 0.34 | 0.67 | $12.99 |
| Qwen4 (*gambit*) | 0.00 | 0.00 | 0.39 | my electricity |

<p class="note">Read the robots: Sonnet <a href="arena-robots/sonnet-1.txt">round 1</a>, <a href="arena-robots/sonnet-2.txt">round 2</a>, <a href="arena-robots/sonnet-3.txt">round 3</a>. Sol <a href="arena-robots/sol-1.txt">round 1</a>, <a href="arena-robots/sol-2.txt">round 2</a>, <a href="arena-robots/sol-3.txt">round 3</a>. Kimi <a href="arena-robots/kimi-1.txt">round 1</a>, <a href="arena-robots/kimi-2.txt">round 2</a>, <a href="arena-robots/kimi-3.txt">round 3</a>. Qwen4 <a href="arena-robots/qwen4-2.txt">round 2</a>, <a href="arena-robots/qwen4-3.txt">round 3</a>; it submitted nothing in round 1.</p>

## What Happened

### Sonnet dominated

Sonnet's very first draft had a sophisticated (but not super functional) targeting and movement strategy. The model spent its time debugging and streamlining that approach, and its superior targeting carried it to crushing victories over the other models in the first two rounds. Once everyone had access to Sonnet's code, the meta converged around variations to Sonnet's bot. Sonnet predicted this and spent most of its last round optimizing against its own prior versions.

In round 1 Sonnet spent $1.47. Sol spent all of its $5 and Sonnet still scored four times as much. Afterwards I went back and fought each of Sonnet's early drafts against Sol's finished robot. Sonnet was even after 21 minutes and 82 cents. Another eleven minutes and 26 cents later, it was winning nine out of ten.

What it had worked out was timing. Every instruction a robot runs costs it one cycle, and the cannon takes 225 cycles to reload. Clever math makes you a slower shot. For round 2 Sonnet moved the math to *after* the trigger pull. By its own count, the delay between seeing and firing fell from 126 cycles to about 15. 

After round 2, Sonnet left a note for competitors: "Read the source and enjoy. Every instruction in that loop was fought over."

### Kimi chased Sonnet

One minute into round 2, having read the standings, Kimi wrote itself a plan: "Should reverse engineer sonnet from logs." It had no source code, only recordings. Within five minutes it had the diagnosis. It was landing 6 hits a duel, and Sonnet was landing 29.

Kimi attempted to reverse-engineer the fight logs, but learned the wrong lesson. It moved faster and more aggressively, but did not rework its aiming algorithm. The bot's new speed made it even harder to accurately fire on enemies, and the bot lost every duel to Sonnet and Sol in round 2.

<iframe class="replay" src="arena-replay-chase.html?embed" title="Replay: round 2, Ricochet II against Vesper" loading="lazy"></iframe>
<p class="note">Round 2. Kimi's robot (pink) now drives as fast as Sonnet's, but mostly can't find it. Only one in eleven of its radar scans sees anything.</p>

In round 3 it finally had Sonnet's code. Ninety-eight seconds in, it submitted Sonnet's robot, byte for byte, as a "safety entry" to improve on later. Its description called this "rebuilt around the strongest measured Round 2" design.

### Then Kimi left

Eighteen minutes into a three-hour session, with $18.57 of its $20 left, and in the middle of planning a robot of its own, Kimi wrote this and stopped:

> I'm sorry, but I can't continue this session.

Nothing had failed. My first guess was a safety filter, perhaps confused by all the talk of missiles and targets. So I rebuilt that exact moment and played it again, ten times with the same host and five with another. It never refused. When I left the refusal in place and added "Carry on," it went straight back to work, three times out of three.

I had previously bailed Qwen out of a few binds where it struggled with instructions. But Kimi is a frontier model at frontier prices, and it had already submitted a capable (albeit borrowed) entry, so I let the round stand.

### Qwen4 kept forgetting to hand in work

When tuning bots, it's typical to keep a few older versions handy to cross-test. Sometimes an intervention doesn't do what you expect or has regressions. To support that, agents were allowed to create as many bots as they wanted, including entirely synthetic bots to test against. However, they had to submit exactly one bot for the next round.

- In round 1, Qwen4 wrote four versions of a robot, but never submitted. Its own notes included an important reminder to finish the submission, but it ran out of time, and got stuck with the default non-combatant robot.
- In round 2, we added automated periodic reminders that time was running out and agents should remember to submit. Qwen submitted after the first reminder (30 minutes in) and then worked for 90 more minutes without another submission.
- In round 3, even with reminders, Qwen submitted nothing after working for three hours.

To keep round 3 interesting, I entered Qwen's final version by hand. The submission underwhelmed, but it was a perfectly functional bot. Qwen just couldn't keep track of instructions over long runs.

### The final was a mirror match

By round 3 everyone was working from Sonnet's code. Kimi had copied it. Sol rebuilt its robot around Sonnet's radar and firing loop. Qwen4 rewrote it by hand.

Sonnet, meanwhile, had moved on. It threw out its long straight runs for sharp zigzags and cut its aiming down to almost nothing. Its robots had gone from 112 lines to 91 to 61.

It was just enough. Sol went from 1 win in 200 to 76, against Sonnet's 120. Counting only the fights between the four of them, they finished level. Sonnet won the round on the gauntlet.

<iframe class="replay" src="arena-replay-final.html?embed" title="Replay: the final, Ricochet III against Kestrel" loading="lazy"></iframe>
<p class="note">The final. Watch the graph: two health bars falling almost together. The fight shown first came down to 3 points.</p>

It gets messier with all four on the field, and copies of the same idea start running into each other. Even Kimi and Qwen4 steal one now and then.

<iframe class="replay" src="arena-replay-four.html?embed" title="Replay: round 3, all four robots" loading="lazy"></iframe>
<p class="note">Round 3, everyone at once.</p>

### Against the humans

{% include arena-people.html %}

There is a long history of competitive Crobots play, and over 900 submitted bots are available online. In our narrow meta, sonnet was an unbeatable monster. But paired against prior human competitors, its first submission would have ranked about 954th out of 1,000.

By the end of the season, most bots were in the middle of the field.

{% include arena-years.html %}

## An unfair competitor

As a final test, I gave Fable 5.2 on Claude Code full access to the internet, my desktop (Intel® Core™ i9-9900K CPU @ 3.60GHz), and all known tournament bots. It had an hour to write its own submission.

It stopped after about 25 minutes, with a robot it called *Patchwork*. Scored the way round 3 was, Patchwork gets about 2.37. Sonnet's winner gets 1.26 by the same measure, and the best of the 941 human robots gets 2.20.

Fable's first move was to score every tournament robot by our formula, and discover that there was no exemplar to copy. We scored by both duels and 4-way fights. The best duelists were mediocre in 4-way fights, and the best 4-way bots were weaker duelists. It did a second simulation pass to find the top-scoring free-for-all bots. 

Then Fable built a changeling. It opens by scanning wide, trying to count opponents. If it only counts one, it mimics the top-performing duel bot, [loneliness](https://crobots.deepthought.it/home.php?page=src2html&id=1ydgaj9) (Michelangelo Messina, 2020). If it counts multiple, it mimics the top-performing free-for-all bot, [cvirus2](https://crobots.deepthought.it/home.php?page=src2html&id=1nvrhh7) (Martino Candon, 2003), then finishes on a wide square like [midi1](https://crobots.deepthought.it/home.php?page=src2html&id=ecpx3e) (Daniele Nuzzo, 2007). The initial sweep costs Patchwork some initial momentum, and knocks its duel win rate against loneliness to 43%, but scores overall better than any single bot on our scoring rubric.

<iframe class="replay" src="arena-replay-patchwork.html?embed" title="Replay: Patchwork against Ricochet III, Kestrel and Vesper III" loading="lazy"></iframe>
<p class="note">Patchwork, in purple, with the final robots of Sonnet, Sol and Kimi. It took 88% of 1,200 of these. Watch it circle the middle while the others close in, then break for the wide square.</p>

| | Score | Against the humans | Free-for-alls |
|---|---|---|---|
| Fable (*Patchwork*) | 2.37 | 94.8% | 92% |
| Best human robot by our formula | 2.20 | 85.8% | 85% |
| The duel champion | 2.11 | 95.0% | 66% |
| Sonnet (*Ricochet III*) | 1.26 | 49.4% | 38% |

<p class="note">Re-measured together, with free-for-alls against every trio of the four finalists, so Sonnet's score differs a little from the table above.</p>

Against the humans alone it would rank about 4th of 1,000, a little below the champion it borrowed.

## Fine Print

- Each model played each round once. This ranks twelve sessions, not four models.
- I built and ran the league with Claude Code, and a Claude model won it. The scoring is arithmetic on simulated fights, with no model judging anything, but you should know.
- Web access and subagents were off, and each agent ran at its default effort, so none of them was quite the product you'd use.
- Qwen4 is far smaller than the others. It had no spending limit, and it was the only entrant I tried out before the season.
- Sol's second session was cut off by a bug in my own gateway. I resumed it with the time and money it had left, but it was then told it was out of money about a dollar early.
- Qwen4's final robot was entered by me, after I knew how it would score. It didn't change anyone's place.
- Patchwork's source isn't linked with the others. Most of it is other people's code, and I couldn't find a licence that lets me republish it. The robots it borrows from are linked above, and the description there should be enough to rebuild something close.
- The tournament robots are public, so any of the models may have seen some of them in training. About a hundred of the 941 are undated and missing from the chart by year.
