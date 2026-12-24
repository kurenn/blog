---
title: The loop was contagious
date: 2026-12-28
summary: Long dictations in Murmur could turn into one sentence repeated dozens of times, because each window of audio was primed with the text of the last one.
---

[Murmur](https://github.com/kurenn/murmur) is my dictation app. You hold a key, talk, and Whisper turns it into text. Someone reported that takes longer than 30 seconds could come back as a single sentence repeated dozens of times.

Whisper works on 30-second windows. When whisper.cpp gets a long recording in one call, it primes each window with the text it has decoded so far. Usually that helps, since the model knows what you were just talking about. But if one window starts repeating itself, the next one reads the repetition as context and carries on with it. One bad window ruins everything after it.

There's a setting called `no_context` that sounds like the answer. It only clears the context at the start of the call, so it does nothing for windows inside the same call.

I stopped sending long takes as one call. Murmur now splits anything over 30 seconds at a pause: it looks at the last 10 seconds of each window and cuts at the quietest 50 ms. Each chunk gets its own call with a clean text context, and the results are joined.

On the clip I used to trigger the loop, played at 3x speed, repeated text went from 86.8% to 8.1% on the `base.en` model and from 44.1% to 0% on multilingual `small`. Decoding long takes got between 4% and 33% slower depending on the model. I'll take that trade.

My first version had its own bug. Murmur can prompt Whisper with a custom dictionary, and I passed that prompt to every chunk. On some test clips that cost 11 to 17% of the words. Now only the first chunk gets it, which means your dictionary has less pull later in a long take.

It isn't a cure either. A loop can still happen inside one chunk: `base.en` still repeats a sentence nine times within a single 27-second piece of that clip. It just can't carry over into the next one.

If you feed a model its own output as context, decide where that context gets thrown away. I had left that decision to a default, and it was "never, until the recording ends".
