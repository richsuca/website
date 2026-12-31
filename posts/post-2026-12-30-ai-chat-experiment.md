<!--
title: AI Chat Experiment
name: ai-chat-experiment
date: 2026-12-30 21:51:00
-->

A friend of mine offered to make us a wooden mahjong tile pusher, so he asked for the tile dimensions. I used my calliper to measure them and took photos.

I wasn't happy with one of the photos, so I retook it. That gave me four photos of the three sides.

<p>
<a href="/images/calipers/IMG_2185.jpeg"><img src="/images/calipers/IMG_2185.jpeg" alt="Calliper reading for side A" width="300"></a>
<a href="/images/calipers/IMG_2184.jpeg"><img src="/images/calipers/IMG_2184.jpeg" alt="Calliper reading for side B, first photo" width="300"></a>
<a href="/images/calipers/IMG_2183.jpeg"><img src="/images/calipers/IMG_2183.jpeg" alt="Calliper reading for side B, second photo" width="300"></a>
<a href="/images/calipers/IMG_2182.jpeg"><img src="/images/calipers/IMG_2182.jpeg" alt="Calliper reading for side C" width="300"></a>
</p>

Since my calliper measures in inches and I had to provide measurements in millimetres, I took the readings in inches and converted them into millimetres.

My readings in inches:

1. Side A: 1.32
2. Side B: 1.01
3. Side B: 1.01
4. Side C: 0.74

Converted to millimetres:

1. Side A: 33.5
2. Side B: 25.7
3. Side B: 25.7
4. Side C: 18.8

Then I decided to do an experiment to see how the AI chats would handle this task.

I attached all four photos of the calliper readings and gave each one the same prompt: _Tell me measurements in mm_.

For the comparisons, I will use the measurements in inches as that's what I normally think in.

### Claude (Sonnet 5.6)

It got them spot on, including the two identical readings:

1. Side A: 1.32
2. Side B: 1.01
3. Side B: 1.01
4. Side C: 0.74

It also accurately noted: "The dial reads in 0.01" steps (about 0.25 mm), so treat these as ±0.3 mm. Photos 2 and 3 are very close to 1" (25.4 mm), with the needle about one tick past zero."

Score: 4/4

### Gemini (model unknown)

Most readings weren't accurate:

1. Side A: 1.33 (+0.01)
2. Side B: 1.03 (+0.02)
3. Side B: 1.01 
4. Side C: 0.75 (+0.01)

Score: 1/4

### Kagi Assistant (DeepSeek Flash)

The readings weren't accurate:

1. Side A: 1.31 (-0.01)
2. Side B: 1.00 (-0.01)
3. Side B: 1.00 (-0.01)
4. Side C: 0.72 (-0.02)

Score: 0/4 (while it was off in all four, I would take it over Gemini as it was more consistent)

### Conclusion

Having used Claude Code at work and in my personal experiments, I already knew it was better for coding but hadn't used the Claude chat for general purposes until recently. 

It is clear to me now that it is also better for general use (this task is just one example of many). I am aware Anthropic as a company has [done][addyosmani] [things][mark_k] recently that concern me, but I still find their product the best.

[addyosmani]: https://x.com/addyosmani/status/2137782466043654191
[mark_k]: https://x.com/mark_k/status/2134189805395120497
