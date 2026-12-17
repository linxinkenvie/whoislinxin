---
title: 'Can we turn back time?'
description: 'What if my future self could teach my past self?'
pubDate: '2026-12-17'
theme: 'feature'
eyebrow: 'Turn Back Time'
displayTitle:
  - 'Can we turn back time?'
lang: 'en'
translationKey: 'can-we-turn-back-time'
---

Suppose you had one chance to go back ten years. What would you do?

Honestly, I gave this a lot of thought, and I still think the sensible thing to do would be to buy Bitcoin. (Laughs.)

One small problem, though. Where on earth was I going to get the money to buy Bitcoin ten years ago? I could hardly go up to my dad and say, “Dad, I’m your son. The one from ten years in the future. Now listen to me and go buy some Bitcoin.” If I were my dad, I’d probably be on the phone with the me of ten years ago before this complete stranger had even finished talking.

In that case, I might as well go straight to my younger self.

I used to spend a lot of time daydreaming in class. I had all sorts of interesting ideas, most of which went nowhere because I didn’t know how to do much of anything. If only someone had been willing to teach me to code back then, to show me how to make the things I had in my head. Whoever it was would have to be awfully patient with me. Ideally, they’d take an interest in my more peculiar ideas, too. Come to think of it, I know someone who’d be a pretty good fit.

Me.

Of course, letting me teach my younger self to code, even now, would be a fairly questionable educational decision. Let’s give me the benefit of the doubt and say that after a great deal of time and effort, I finally managed to teach him. By the time he’s my age, he’ll have ten years of programming experience. He might even have finished the game I’ve always wanted to make. Could I get him to come over and show me how on earth to make it?

I’m already losing track of the timeline here. Let’s just send him back ten years, too, to teach the same clueless kid. The first time I went back, I hadn’t even finished the game. The fellow going back this time has made the whole thing himself, start to finish. Give us both the same amount of time, and I’m curious to see which of us would raise a more capable version of me.

That’s how this project got its name, Turn Back Time.

## Einstein at five

Using myself as an example puts rather severe limits on the imagination. Let’s try somebody else.

What if we asked Albert Einstein, aged 55, to teach relativity to Albert Einstein, aged five?

You might say, “Are you kidding? A five-year-old might not even know his times tables yet, and you expect him to understand relativity?” Well, I don’t. As far as I’m concerned, if five-year-old Einstein can recite the mass–energy equivalence formula, that’s already a major breakthrough. As for why E equals mc², we can take our time with that.

Take the classical Chinese poems we learned by heart as children. There’s a line that goes, “I left home young and came back old.” Surely we can’t expect a child to spend decades away from home, come back gray-haired, and have the children at the village gate ask him where he’s from before we let him learn the poem?

Of course, memorizing poetry and learning physics are two different things. Teach me that equation at five and chances are I’ll have forgotten the whole thing by ten. But suppose that by ten, this particular Einstein can both recite the equation and understand it. What might he discover by fifteen?

I doubt even 55-year-old Einstein could answer that one. After all, when he was five, he never met a 55-year-old Einstein either.

There’s only ever been one Einstein, yet relativity has shaped all of physics. It may be a matter of chance that a genius comes along. What a genius leaves behind, we can inherit.

Following that thought a little further, suppose we went to extraordinary lengths and finally managed to teach relativity to a ten-year-old. I’d want to write down every last thing that happened over those five years. What questions did he ask? What kept stumping him? What did his teacher tell him, and at what point in the explanation did it suddenly make sense to him? Imagine getting a chance like that and coming away with nothing but a textbook on relativity. I can buy one of those right now.

Then I’d find another child and try teaching from that record. What if it didn’t work? Now that would be interesting. Was Einstein such a good teacher, or did it help that the kid sitting in front of him also happened to be called Einstein?

## Loading a save

In real life I have no way of getting hold of Einstein, much less making him young again. But if you play games, you’re probably quite familiar with saving and loading. Faced with a choice and no idea what’ll happen next? Save the game and try both options. Sometimes, after hours of hard work, you realize you missed an item near the beginning. You go through every save you have, only to find that even in the earliest one you’ve already left the starting village and there’s no way back… Which is why I’m very fond of games that let me save manually whenever and wherever I like.

You can save your progress while training a neural network, too. It’s called a checkpoint. For convenience, I’ll call an early save from partway through training the model’s childhood, and the model later on in training its adult self.

Now I have a grown-up model and a save from its childhood. Load another copy of that save and my past and future selves can exist at the same time. What the two of them were going to say to each other when they met, though, had me stumped.

The model I used in the first experiment had a grand total of 577 parameters. Forget explaining relativity to its younger self. It couldn’t even say hello.

All it had to do was tell whether two numbers had the same sign. Each problem also came with two hints. In ordinary practice, each hint gave away the right answer 95% of the time. If the two classmates sitting in front of you let you see their answers on every exam, and each of them got 95% of the questions right, would you still bother working things out yourself?

On the actual test, I gave it each problem four times. The two numbers stayed exactly the same, while the answers those two classmates showed it went through all four possible combinations. It’d be a little embarrassing to get caught copying at that point.

So what could the grown-up model teach its younger self?

I gave it 256 practice problems and checked its answers. I picked out 32 problems, giving priority to the ones it had got wrong with absolute confidence. If it could send its younger self a letter, all it would contain was those 32 problem numbers. Not even a “Careful with this one, I got it wrong.”

Both versions had identical copies of the workbook, so once the letter arrived, the younger one just had to look up the problems and do them. After each attempt it was told whether it was right or wrong. With only two possible answers, telling it that it was wrong amounted to giving it the answer. As for why those particular 32 problems made the cut, a human wrote the rule for picking them. I’ll come back to that.

## I should’ve kept playing

Save at step 8. Train for another 64 steps. All grown up. Have the adult pick the problems, reload the save from step 8, and mix those 32 problems into the practice sessions over the next 64 steps. To see whether going to all that trouble to pick problems was worth it, I loaded the save again. This time I picked 32 problems at random and kept everything else the same.

Averaged over 4,096 independently generated environments, the original adult scored 60.04% on the test. The kid who got the random selection after the reload scored 61.39%. The one who got a letter from his future self scored 67.05%.

Good news. With the help of my future self, my past self had managed to outperform my future self. Just getting that sentence out was hard work.

One thing bothered me, though. If these 32 problems were the ones I’d got wrong or wasn’t quite sure about, why didn’t I just have another go at them myself? Why go to the trouble of mailing them to me ten years ago?

So I took those same 32 problems, along with all the ordinary practice problems mixed in between, in exactly the same order. Another 64 steps, just as before. This time I left the save alone and let the adult carry on learning.

**71.72%.**

So after all that running around, what I’d managed to do was throw away everything I’d worked so hard to learn in those 64 steps.

It makes sense when you think about it. To pick those 32 problems for my younger self, I first had to spend all that time growing up. Loading a save doesn’t give me that time back. Even if I tore up the letter right now, picked 32 problems at random and kept going, I’d score 66.89%. That’s awfully close to the 67.05% my younger self managed with a carefully chosen set of problems.

There was still something I wanted to know. The first letter came from a version of me who scored 60.04%. Now I had one who scored 67.05%. What if I asked him to write a letter, too?

## The second letter

My original thought was that if my future self could raise a better version of my past self, that kid could grow up, go back and raise an even better version of me. Keep doing that and even a tiny improvement each time could add up to quite a lot. As for how many times I could repeat it and how far it would get me, I thought I’d see how the second attempt went first.

This time I got a fresh workbook and asked both students from the first round to write a letter each. One had practiced on randomly chosen problems and scored 61.39%. The other had received a letter from his future self and scored 67.05%. I loaded two copies of the original childhood save and gave each kid one of the new letters. Neither had seen the first letter. Neither knew what score the person writing to him had got back in the day.

The student taught by the one who scored 61.39% scored 66.78%.

The student taught by the one who scored 67.05% scored 65.08%.

Well, so much for beating the first guy.

It got me thinking. Suppose today I finally worked out how to solve a problem that had bothered me for ten years. Tomorrow I sit down to put together a collection of my mistakes to send back to myself ten years ago. I happen to get that problem right, so by the rule I came up with earlier, there’s a good chance it’ll disappear from the collection. Yet for the me of ten years ago, it might well be the single most useful problem in the entire workbook. It took me ten years to figure it out, and the moment I’m finally in a position to teach it to him, I go and cross it off the list.

That’s just an example. I can’t tell from these scores alone what the problems in the two letters actually did. One thing is pretty clear, though. I made the rules for writing the first letter. I made the rules for writing the second one, too. I’d given the student plenty of opportunities to correct its mistakes as it practiced, and not a single chance to change that rule of mine.

So even if it grew up to be a better teacher than me, how would I know what it had improved?

## Can we turn back time?

Writing this brings me back to the game I mentioned at the beginning. If the me of ten years ago really did finish making it, I’d love to play it. Once I’d finished, I’d probably call him over to the computer, start a blank project and slide the keyboard across to him.

“Okay, right from the beginning. Your turn to teach me. How would you go about it?”

Funny thing is, I was the one who went back to teach him the first time, so in theory I ought to know everything he knows. But he knows which bits he didn’t understand a word of, however long I went on about them, and how he eventually figured them out on his own. As his teacher, I might have no idea. If he were willing to make a few changes to the lessons I gave him, I’d love to see where he’d start.

Then I’d keep a copy of what I originally wrote and save the game.

Try both.

December 17, 2026. Penned by **L**in**X**in.
