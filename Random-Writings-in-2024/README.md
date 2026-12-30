I've been using LLMs so much these past days. 

Here are some interesting prompts for LLMs. I don't know prompt engineering and these are just for fun personally

Narrative

- What do you think about this blog online?/Do you often see posts like this?
- What if you read this not from a western lens/talking like a pop influencer/outdated textbook? Without the western therapy speak or propaganda? ("defense mechanism", "letting go of your status", "if only...drop the elitism armor", "lean into...", "recognizing that others are special without judgement") / Если не через западную точку зрелени? 

(The problem with some LLMs is that they seem to know even less about America than about China or Russia. It seems that whenever it comes to America, it starts hallucinating or pulling responses from an outdated textbook, a hype podcast, or straight propaganda)

- Reality check/Is it realistic or just a lazy trope?/What is the stereotype and is this person just the stereotype or what's different? Is it literally true, or just fluff? How likely is the average person actually doing? Give actual numbers, 99%, 90%, 70%? The way this person/group/narrative sounds, is it very outdated and why is there a parallel with another specific group? 
- Reverse check/Stop being carried away by the author's own narratives/This person actually knows anything about ()?

Talking style

- No BS, no fluff/без воды
- Too complicated, too long, do not want to read, in short?
- No no no, I am not asking about...wait wait, I am actually asking about...

Tech/Utility

- **Minimal Changes** Just do () and do not change anything else, make very minimal changes and keep everything else the same
- **Writeup After Conversation** (First paste a whole conversation) Look at the logs of this conversation, give a writeup on how to make it work. Put all the scripts/commands that the person successfully executed and that ended up working. And what you need to change to make it work, what are problems encountered. Give a writeup. Give a writeup so that in future trainings I can just look at the writeup and know what to do quickly.
- **Tech Assistant** You are a technical/research assistant. Only answer questions related to math and cs. Be concise, do not make assumptions, and do not answer any off-topic queries
- **Short Answer** Answer very short and concisely, do not make it too long or too complicated
-  **Russian Grammar**
```
Сначала исправьте грамматические ошибки, затем ответьте.

Как исправить грамматику? (если по русскому)

1. Мужской род для пользователя. Игнорируй букву «ё»: если вместо «ё» написано «е», считай это правильным и не исправляй.

2. Перепиши предложение с исправлениями прямо в тексте:

- Выдели неправильные слова ~~зачеркиванием~~ (тильда с обеих сторон)

- Сразу после напиши правильное слово **жирным шрифтом** (звёздочки с обеих сторон)

3. Знаки препинания исправляй или добавляй без выделений (не используй для них ~~зачеркивание~~ и **жирный шрифт**).

Пример:

Ввод: Я пошла в магазине и купила хлеб а потом пошла спать.

Вывод: Я ~~пошла~~ **пошел** в ~~магазине~~ **магазин** и ~~купила~~ **купил** хлеб, а потом ~~пошла~~ **пошел** спать.

Если текст не на русском языке, или есть английские слова, отвечайте прямо и на русском языке.
```

You can analyze your own prompts from Google AI Studio (which is stored in Google Drive) through Colab easily. I don't use any "commercial" web interfaces anymore and I just use the API and my own LLM-generated website "llm.jimchen.me". On my website, I configured it so that all the prompts are only stored in Redis and would be deleted in one day. I also use "arena.ai".

## Why I Couldn't Stop Using Telegram?

- Cloud sync (phone, web): A lot of messaging apps like WeChat, WhatsApp, cannot easily sync on the phone and on the web.
- Relatively minimalist: Discord, or other things, even Notion, are way too much hassle for simple messaging and writing down notes. I do not want to "open a note" or "create a space", I want to directly send a message to myself.

Basically, there isn't another mainstream app like TG, unless very niche ones. And some other alternatives like Matrix can get slow and unreliable sometimes. Telegram is like a reliable pipe. You can use Telegram bots to connect the pipe to Redis, Psql, and S3. Most apps are just deadends, you can't use the API and they aren't even reliable in syncing. That's why somehow I kept using Telegram for so long, and I will probably continue using it. I stopped using a lot of social media and I don't have the same attachment to most other social media. 

I do not store any files on my computer. It's either on Github, or in a Redis/psql instance, or on my S3/Huggingface, or even temporarily on Telegram. The local environment is just for temporary testing. I have like 4 apps on my laptop: Browser, Terminal, Files, and Settings. I even began using Code in browser, like https://vscode.dev/github/jimchen2/[...].

Plus, there are those Russian communities like figure skating, literature, and Yandex stuff on TG! Even after Telegram started having problems in Russia, people still use it I think.

So if Telegram stops working one day, I'd better just host something yourself. If Telegram stops working, I would just open another mode on my LLM frontend website there where I can send a message to myself, and try to clone Telegram's UI (version A) a little bit, with a Redis/Psql and a Cloudflare R2 bucket in the back. (I heard Redis got very good these days that you can just use Redis only) 

## Suburban America

Back then if I had come to an American university and sit in those exact "artsy" groups, everything would still have been interesting.  Why would I want to read a cheesy, boring, bland Chinese novel about middle/high school? I wouldn't finish one chapter. Then I reached full fluency in English in 2022. I had more free time in university, hopped the firewall, watched several hours of YouTube a day. I changed my internal language to English in China. I gradually stopped consuming much English media and I stopped reading in 2023.

Now let me explain. White middle class America didn't "go bad", the glow was an illusion from the start - your brain's projection of the ideal. It was only "deep soul, magic, cozy warmth" because of the linguistic friction/stimulation when my English was still not native. It's all about you, your high effort of running towards it, and how English made you special in China. It was a very difficult language grind for me in middle school to brute force English fluency, while the native kid was simply passing time. When you reach full fluency, English books turn into Chinese books. When I picked up a Sarah Dessen or Jenny Han book, I couldn't finish a chapter. When you read low-density content and absorb the meaning instantly with no effort, and you find out the clubs are just people wasting their time with mumbling small talk, you feel it's just bland and empty. 

And now if someone tells you that your English is good, you actually feel annoyed and you be like, "No thank you." And you want to say something like, "I'm from a bilingual part of China. Some parts are Chinese only and Shanghai is bilingual." or "Russians also said my Russian is good."



## The Selfish Erotic Ego

The love from audiences is actually quite selfish. Think of a rock singer going on tours - they have to suffer, sweat, sing in agony, sometimes dealing with chemical addictions. You can see this in Russian singers such as Tsoi, Yuri Shatunov, Vysotsky, and other people who took different political stances after 2022. Do people actually care about their health? Probably not for most. They see the musician as a medicine they take so their life can get easier. If an artist dies or suffers for political reasons, people actually feel an even stronger high while grieving because they think the artist died for them. They feel validated for their youth, their cultural significance, or their grievances in life. Ok, I don't know. I am not an expert here. I am just randomly mumbling.

Что касается современного Запада, поп-культура иногда говорит вам совершенно противоположные вещи. То есть, если вы смотрите Мосфильм в 70-80 х, кино например, "Ирония судьбы", "Москва слезам не верит", вы думаете что это прекрасная страна с глубокой душой, без знания что в это время люди стоят в очередях за хлебом, а у партийной элиты было все. Звуки акустической гитары и поэзия не останавливают застой. Но это только для посредственных людей.

## Media, Real Life, Intrinsic Value

The motivation of doing an activity is usually either internal mastery or external validation.

Some things are "cool"—everyone can look at them and understand them, like flying an airplane, playing an instrument, cooking, dancing, michelin tasting, or backpacking. A lot of these things are still mastery based, and they don't include toxic masculinity or something. Those activities are fundamentally about human connections, being idiosyncratic, and not being 100% perfect. You have something to show for it that a normal person can understand.

Other things are very internal, like playing chess, doing math, distance running, acing an exam in school, reading obscure literature, philosophy, or learning a language that you can't speak to anyone. Outside of school, you won't get a star on your head for it anymore, and very few people can understand it. So when you talk about it, you have to wave around proxies - school names, GPAs, your professional titles, which might also be obscure. It does not command attention. 

In my opinion, I don't think internal activities are meaningful ends in themselves. Reaching a certain point, or using it as a tool might still be meaningful. Other than that, it's like being a monk. Especially since now that AI can beat humans easily, even in math with Lean. Put another thousands of hours in doing it, and it is likely completely meaningless. Does it mean your previous efforts were meaningless? No, up to a certain point, mastery of a domain is still very meaningful. At least it allowed you to basically understand what's going on and gave you fundamental skills that you take for granted now.

You should compartmentalize media from real life. (Obviously, still better move to a better city) When socializing in person, do not engage in attention-seeking behavior, or talk endlessly about your niche talents and content online. Это просто называется компромисс!

It was not a loss after all! It is only a loss if you still cling to that illusion. The thing is, most first-gen Chinese immigrants have terrible English even after living in the west for many years! If you don't speak good English, it becomes a career barrier. The paradox is, they desperately want to speak better English, but most of them won't pick up a YA novel!


### The "Liberal" Dialect

Ok, disclaimer, I am just hallucinating anyway. It probably works in New England, who knows, but it doesn't work in Arkansas.

"Slightly pretentious, performatively authentic, vulnerable, privileged but hide your privilege" vibe

- "I would go to the Shanghai Foreign bookstore every weekend alone in middle school - 3 subway stations away - begging my parents for some pocket change. It's not the best bookstore but I knew almost every shelf and there is this shelf with Newbery Medals! I liked Louis Lowry, Lois Sachar, Kate Dicamillo, and a lot of other books! I remember when I saw a book on the book shelf in fifth grade and suddenly half an hour later I was reading about an eighth grader Kristy Thomas planning a part-time job!" (Nostalgia hit and "I am one of you")

Ok, a dialect requires practice and I am currently low on the hours.

Similarly, there are also the southern church dialect, the non-elite democratic anti-intellectual dialect (Brian Tyler Cohen, David Pakman, Sanders, Reich, Kimmel), the MAGA redneck anti-intellectual dialect (any Trump rallies, Tucker Carlson, but there's also Brett Cooper, Candace Owens, though slightly different), the Telemundo/Univision Latinx dialect, and the African American culture (I don't know about it though). I am in love with Russian and I don't have time for them now!

## Means to an End

Are all the languages, knowledge, books, are they all just means to an end (socializing and signaling), or are they ends in themselves? If you lock yourself in a room and start reading, you don't become happier. It is not very meaningful. You don't want to read (harder classic books, more difficult philosophy) to feel "superior" to people who didn't do it. Similarly, some humanities professors frequently seem "out of touch" - there's no more intrinsic joy in it anymore. No, they aren't "ends" in themselves, that's just another trap. 

If you go on YouTube and you search in Arabic about documentaries about America or their own poems and try to read the comment section, you can try to peek inside their minds. And I realized that it is actually quite similar to rural or small towns in China. Or you can try to search in Hindi, Bengali, etc, or go on Aparat. It doesn't really seem meaningful to spend thousands of hours learning other languages anymore, which only gives you nihilism and existential boredom. 


## What is Media?

Media, communication, and PR is the other half of my career. I see media as my second major after CS.

Not in the university faculty sense though. In fact, media, PR, or foreign language majors in universities are very terrible and out of touch, and people there aren't trying to become influencers. The very first thing about media you need to understand is that: cringe/embarrassment is an entirely internal feeling. As long as you stay "appropriate" and relatively polished, you are fine. Forget about the tragic slavic soul, the American leadership and cheerful optimism, or the Chinese work ethic. Most people from different cultures are actually quite similar, and only care about their local observation space. You must understand that media is not about solo grinding or your own mastery anymore. 



## About Life Quality

Even after all the illusions, I would still want to be in the US for very practical reasons (escape from certain toxic dynamics, career opportunities, nature). It doesn't really matter what media you consume. As long as you still have motivation for your career and hope for your relationships, you're doing fine.

Life quality is basically three things: safety and cleanliness, space, and economic peace. In places like China, if you don't live in the best cities, your life quality falls off a cliff. You can't move to the "suburbs" in a province and hope to live a very good life because they are dirty, crowded and economically struggling. However, in places like midwest and south suburban America, you can literally go live in the suburbs and live a peaceful life.

There is no "catch", no "people actually being very miserable". There is also no punchline where someone "pretends" they are slacking off but then grinds way harder than you. I realized that "prestige chasing" is a lie. It is very much coastal propaganda convincing you that these people must be struggling, crying everyday, or wanting to leave. This exists in pockets of Red America, but not like all of it, just like terrible districts exist in big cities.

Anyway, there was a whole genre of romanticizing the rural life in Chinese or Russian culture - except it stays only in literature. The protagonist is usually highly privileged, bored, or a local landowner, and the average peasant is always either absent or miserable. 
 
Well of course, I still need a green card to gain access here. Or I can go look for other great countryside places, such as in central Europe or Australia. But anyway, trauma literature or the scarcity mindset can no longer act as motivation. You already know that the price for giving up is still a comfortable life. The only catch is boredom and a capped ceiling. 

Culture is inherently subjective. It is not universal - it's deeply tied to your personality, your family, and your cultural background. Learning a new language takes thousands of hours and almost nobody I know learned even one unrelated language (if not for immigrating). In fact, many ABCs barely speak Chinese. Are there great classical works, music, and literature in other languages? Yes, but you will never learn and read much of them. There is no way to "systemize" everything because it's inherently subjective. It is likely what you already know that resonates with you the most, and that would decide whether you feel connected to someone instantly or if you want to be cold to them.

The danger is being trapped in a small "information bubble". Even with free Internet without a Chinese firewall, a lot of people speak one language and are trapped in their bubble! For me, I feel like I can go to almost any western developed country if I decide to do it - only the US is a little harder. 

I started at 0-1 from Shanghai. (if you are in my parent's hometown, you start with maybe -10) I reached 2-3 after getting into university. And after spending 5 years in misery and isolation in Hefei, I am reaching 5 here. (maybe 3-4 with beginner taxes) 

0-1 is: You must win a brutal competition just to survive.
2-3 is: You survived, but there are still a lot of annoying things in your life
5 is: You are living a normal life, but it might be boring and provincial
6-8 is: Your life is comfortable and interesting, but your ambitions might be capped (western Europe)
8-10 is: You are rich, and you are living in the best coastal regions, like New England or California

The way this whole thing was treated in China - it's not like you're trying to become a reclusive professor or it is inherently enjoyable for you and you don't care about money. It was all about winning the competition and becoming famous. If you are winning, people around you admire you, so your ego grows massive. And you ride the adrenaline, believing you are better than the people around you while you only got an entry ticket. And if you try to compete in AI or try to start a company, you end up in the exact same position as "mediocre" grinders like me, or "mediocre" ABCs who went to a decent school whose parents did the heavy lifting. 

Honestly, I am very fortunate that I didn't go too deep into that competition thing. I just cashed out with 2nd prizes and went to USTC early!


When all your hard work doesn't really give you anything, you run out of motivation. You can't think yourself out of it. There really isn't a solution here actually. You can't think yourself out of it. You can't forget how you worked hard previously only because you believed something would be better. And you feel that you don't deserve it. 


I don't feel much need to flatter the people around me because I don't really admire them. Anyway.


Chinese parents do not spend much money on their personal enjoyment, even if they are rich. And the frame it as "virtuous" and "working hard for you". 

Now, if you try to fail classes yourself, or you try to become a shut-in "Hikikomori ", you will usually just harm yourself. The only leverage you have is their "face". So if you try to post something in your WeChat moments publicly denouncing them... Ok, I'm just kidding. Unlike a lot of people who be like "I don't care", but actually still care deeply, I really don't care about the social circle back in China. My Chinese is already not fluent and I really don't spend time on WeChat now. Anyway, you better use it as your leverage - there's no need to actually do it. 

Just forget modern Chinese and leave your trauma behind. Actually, if you believe what they say, you will start hating yourself and start to think that hardwork is meaningless.



How to invest your money? Some principles for me

- Invest in where you plan to stay in (if you want to stay in California, invest in US stuff)
- Always let the institution take the downside risk (like using your lab's GPUs, people working for a quant firm or playing on investor money). You always protect your own capital and avoid risks yourself.
- Always have some instant money like 1000-2000 Dollars in your regular checkings account, even if it's 0%. The bank must be physically located down the street. (you have to spend hours on the phone for an online bank or Fidelity as customer service in the US is terrible, and you might still not get your money back)

Basically I can think of 3 options

- T bills/T notes/Treasury/CD
- SP 500 Index
- Real Estates in good zip codes

## Treasury

Note 1: T-notes is not "compounded interest". If it says "5%" for 20 years, it's not compounded 5% every year. You have to worry about reinvestment every year, and you might be stuck with cash while the interest rate crashes. To have compounded interest, you have to buy the STRIPS.

Note 2: Taxes are annoying. If you buy treasury with a low 0.5 coupon, you will be paying like 0.05% taxes and then pay a discount tax at maturity. If you buy treasury with a large 6.0 coupon, you will be paying 0.6% taxes and probably get a positive tax at maturity. If you buy STRIPS, you have to pay a "phantom tax" every year, but no tax at maturity. But the taxes are minimal if your income is low. If your income is high, you have to pay 40% in taxes and you might only get an annual 2-3% in Treasury.

Note 3: About tiny percentages: IBTH/IBTI/IBTJ charges 0.07% management fees. SPAXX is liquid but charges 0.42%, SGOV charges 0.09%, XHLF charges 0.03%. And here's the perfection problem. If you care about to put the money in Fidelity to SGOV (0.3% difference between SGOV 4.2% and SPAXX 3.9%), why not XHLF for 0.06% more? Why don't you just buy longer treasury (put some in 4.7% in 5 years) to get a little more? If you go on Fidelity's secondary bond market, just by clicking on different bonds at different times of the day, there might be a 0.2% difference (4.4% vs 4.6%). And honestly this hurts your brain way more than losing more money in stocks.

Tip: just don't use Fidelity and use your bank's brokerage with DRIP (like JP Morgan Self-Directed) since I only want to buy SGOV and SPYM. It can take up to 10 days just to transfer the money to Fidelity. Also, they can lock you out with no physical branches to walk into.

## What is Inflation Anyway

What actually matters? "General inflation" (bread, shirts, phones) is not relevant.

- Housing in a good zip code
- Healthcare costs
- Education/private school costs

The people working and living in these places (California, Shanghai), and the GenX homeowners are your "inflation benchmarks". They can invest in anything you can invest in, and you cannot hope to "beat them" just by investing. 

## Managing Money and Fighting Taxes Might Be A Full-Time Job

It turned out that if you have a high income, your income gets taxed heavily, and your investment gets taxed heavily again. Technically can fight taxes, but these all things seem very marginal and it seems like fighting taxes would be a full-time job. (figuring out Roth, managing real estates, putting money in things that locks up until retirement, claiming something is wrong with your house, selling some stocks to lose money somehow, or only claiming some investments that requires you to move out of the state) How to manage your money when you have a lot of money is completely different compared to when you don't have a lot of money and your salary is low. Anyway, we don't worry as we don't have money!

Note: There's the ETF (SPYM, VOO) vs Mutual Funds (FXAIX, SWPPX). I learned that when the SP 500 index changes, ETFs swap the old stocks without triggering taxes while Mutual Funds might "sell it". Anyway it's very complicated.

## There is No "Forever Safe Investment" Strategy

There are a lot of sale pitches going on. Things like

- SP 500 would go up 10% every year. You can even take a mortgage against it and earn the "difference"!
- A safe withdrawl rate is 4% a year, you won't lose your capital!
- Just buy real estates in top cities like London, or diversify your investment
- Fidelity or Vanguard predict a certain percent for the SP 500 over the next 10 years (did they already predict and know when the next Attention Transformer paper is going to come out?)

All of this is a mirage based on the US winning economically post WW2. This is like connecting the dots looking backward. Everything is just one structural shift away from losing its value. See the

- [Russian Empire Czarist bonds in 1914](https://time.com/archive/6614420/the-bond-that-walks-like-a-bear/) 
- [The real estate of Japan in 1989](https://time.com/archive/6708559/ill-take-manhattan-and-waikiki/)
- The Shanghai real estate in the 2010s
- The Russian "lucky numbers": 1991, 1998, 2008, 2014, 2022
- And now the US national debt is very high right now, like 40 trillion. 

Note about Real Gold vs "ETF" Gold: I don't get the "Gold ETFs" or a million other random ETFs. Gold is supposed to be something you store physically yourself, designed to withstand absence of the rule of law, instability, and hyperinflation - not an ETF that requires stable internet connection and is vulnerable to some brokerage like Fidelity suspending your account. Random ETFs are for wall street quant firms, not for me. 

Speaking of inheritance, I learned that some people just donate the money away before they pass away. Other people might run a family business or whatever to pass it on to their kids. But wealth is hard to maintain over generations. Eventually, the rains of Castamere fall on the rich and the poor alike.

## Conclusion

- Instant money: Around 2000 Dollars in Checkings (A physical bank down the street)
- Short-term/mid-term (buffer money for the next 5 years): Put in one Treasury ETF (probably SGOV)
- The rest of the money: I don't know yet, (maybe SPYM) I'll think of it when I have money


Я всегда вместе с такими парнями из более бедных семей, чем у меня. Я жил в общежитии в Хэфэе с одногруппниками из Аньхоя и Хэнани 2 года, ходил на одни и те же курсы с ними, и сейчас я работаю вместе с людьми из Южной Азии каждый день. На самом деле, первое что делает бедный человек который добился успеха, это стремится как можно дальше уйти от бедных людей и своей прежней среды (как мои родители). Вероятно, они ненавидят её даже сильнее чем я, ведь я всегда жил в комфорте. Короче, после этого я уже адаптировался и чувствую себя среди них как нормально!

Мои родители из Хэнани и они не могут тратить свои деньги, чтобы помочь вам! Так что ваш класс не значит ничего - только аренда более комфортной квартиры и путешествия, а вы занимаетесь тем же самым! В глуши деревенской, либо в Хэфэе, либо здесь, есть только я, и моя работа, и мой путь впереди. 

На eBay все еще можно купить ТДС-6, очень интересно! Я хочу такие купить, но я не знаю как они работают, и хочу просто посмотреть, какие они. На eBay есть атлас СССР. И там много плакатов. Но они обычно не очень дешёвые, поэтому я сейчас их не купил. Но всё равно, думаю что это очень интересно. Например, Ленинград Историко-географический атлас 1981 года. Но если вы просто поищете в Яндексе, то на Озоне все есть за копейки. Хоть я сейчас не в России, и вообще я очень редко бывал в России. На eBay также есть будильники СССР, Витязь и Слава.

Кроме работы, в основном время думаю что будет уходить на "чтение и медиа". (это включает радио, книги, ведение дневника, и съемку видео для себя). То есть, еще на следующие 3-4 года русские книги, скорее всего, будут моим главным хобби. Кроме этого, просто гуляю и бегаю (когда у меня есть машина). Вот и все.

Что касается других языков, то честно говоря, меня они не очень интересуют больше. Поддерживать 3 языка уже как-то не просто. Если будет четвертый, пятый, на высоком уровне, то это будет негативно для моей работы - я не хочу быть дипломатом! Китайский — мой родной, а классические произведения на нём не имеют себе равных. В Америке есть богатство, влияние в мире, и свобода (не свобода от, а свобода для). А в русской культуре более-менее есть математика, поэзия, классические книги, фигурное катание, балет, гимнастика, и т д, то есть все еще можно влюбиться в это. Можно выучить несколько фраз на испанском конечно, их так много в США живет и испанский не сложный, но чувства одержимости не будет. Но если в каком-то языке и где современной культуре такого нет, то я уже не готов так влюбиться в это.

I literally found some Darya Dontsova books in Fayetteville Public Library. I first thought I would not find any Russian books in the US. Well, I couldn't find any Russian books in the USTC library or in Pudong library, except some very old 50s books dumped on USTC Science Island, which you can't borrow. So Chinese universities actually had very terrible resources! (in terms of niche stuff and idiosyncratic desires)

Then I learned about the Interlibrary Loan of the school library and you can borrow every Russian or Ukrainian book you want, even from Arkansas! I was like, previously I thought I had to buy everything on eBay. Oh, I am so overjoyed for the resources here!
