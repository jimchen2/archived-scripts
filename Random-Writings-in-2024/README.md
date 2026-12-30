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


如果钱不能让你获得享受，获得自由，获得一些特权（在花掉这些钱的过程中），获得优越感，那赚钱也就毫无意义了，人就没有动力了。钱的目的就是用来享受的，而不是用来囤积的。这一点，和长辈们一代完全不同！钱又不能吃。花开堪折直须折，莫待无花空折枝。

钱才是最重要的。没有属于你自己的钱，就是刀俎下的鱼肉。目标很俗气，美国绿卡，赚钱，个人享受，和好的zip code。

下次回国大概率是好几年后了，要是赚了钱，必须要动用一波“钞能力”，住五星级酒店，高铁再也不坐经济舱了。

Ok, my Chinese is too rusty and my English is much better. I better stop writing in Chinese anymore. 明明是大陸過來的，中文已經說不利索了。這以後大概率家裡也是不會說中文了，肯定也是不會說中文爲主了。反正不喜歡簡化字！討厭的語文老師！垃圾語文老師，王八蛋老師，趕緊別煩我！中文就留著文言文和家人吧。大概率以後要麼說英語，要麼說俄語。唉，其實早就破釜沉舟了，退路都變成俄語了。

不寫不知道，一寫，中文嚇一跳。反正還是把中文輸入法刪掉吧。Without actually trying to write in Chinese, I didn't know how much my Chinese declined. And I struggle to even form a coherent sentence right now in modern Chinese. It's a mix of my early rote memorization of classical Chinese/Chinese textbooks, Internet slang from many years ago, and English sentence structures now. 以後寫中文，讓AI潤色一下吧。Anyway, let's uninstall the Chinese input method now. Even traditional Chinese is not going to save me.


老實人經常吃虧，缺乏油滑的算計，喜歡較真。不喜歡胡攪蠻纏，不善於應對。但同時老實人也可能經常受到別人幫助和信任。老實人經常吃虧，缺乏油滑的算計，喜歡較真。不喜歡胡攪蠻纏，不善於應對。但同時老實人也可能經常受到別人幫助和信任。而自律，較真，性格軸在另一面又是本錢，決定了一個人認定一個目標就非常的固執，可以沉得下心長期堅持。而自律，較真，性格軸在另一面又是本錢，決定了一個人認定一個目標就非常的固執，可以沉得下心長期堅持。

同樣的，試圖用“讀書積累”，來緩解內心的空虛，也是徒勞的。讀書是手段，而不是目的。無窮無盡的讀書作為主要目標，作為衡量自己的標準，並沒有什麼意義了，只會變成掉書袋。

但是從另一面看來，每個人都會對自己沒有做出的選擇，對自己匱乏的事情，產生非常嚴重的需求的！就比如説，我對青春，對享樂啊，對國際學校啊，之類的，這種情感。人缺什麽，就想要什麽。而我對國內，也是確實經歷過怯魅的。不能只往上比較 - 適當的要看到自己想要的東西，其實要放過自己！總之，適當放過自己。反正我肯定是令人羡慕的精英！

人生的財富，在於青少年時期無憂無慮的享樂，在於大學和研究生階段打基礎的學習，和大城市裡繁華的生活，在於壯年時期在社會立足，物質財富，和家庭，在於不惑之年的積累，成熟，和創業。失去了美好的青春，就是失去了一大筆財富，就是「窮」。勸君惜取少年時。你之所以覺得空虛，感覺沒有意義，是根本需求並沒有得到滿足，轉過來的情緒宣洩。青春裡沒有戀愛，沒有到海灘度過暑假，沒有無憂無慮的時間，這種損失，繼續貶低讀書，痛罵學歷沒有意義，不能補回來。你感受到不爽了，宇宙並不會給你“補回來”。而25歲後面的主要事情，就變成了賺錢，組建家庭和生孩子。沒有孩子和溫暖的家庭，也會失去一大筆財富的！

你在美國，不需要在初中，高中裏面透支精力。只不過我一開始的物質條件還算好，自以爲「我和美國中產出身差不多，我和去國際學校的孩子一樣」的幻覺，導致心裏更加不平衡了！總之，和美國的差距還是很大的。Even a normal middle-class American has a much happier life (a house, cars, kids, and suburban life) than people at the top in East Asia. 

早期的光環和挫折，看起來大起大落，時而被命運眷顧，時而自己也會摔得很慘。時而此，時而彼，實際上多是海市蜃樓。初中被騙了一次，是對方的錯。現在已經超過10年了！還要一眼看不到頭，在這裏待上好幾年。是個人，正常的直覺也會告訴你出問題了！不僅肉沒吃上，還挨了一輩子打。

美國的評價體系，明顯對我更加友善。國內的評價體系裏，我可是完蛋的。不光光是美國資源多，中國資源少這個問題。俄國的評價體系我還不知道。很多缺點，中文就會放大！在英語裡面，反而保護了我的缺點！不是我“不懂規矩”。其實，我非常守規矩的一個孩子。問題是，中文的潛規矩，根本就算不上規矩！總之，這種我還是來不了。不同評價標準，非常的不同！

It's not just you that feels inadequate about your life. There is a widespread identity crisis among ABCs where they don't speak much Chinese and feel disconnected from their roots. As for upper-middle-class Shanghai kids who went to International schools and US universities, there might also be a sentiment that their happy life is too dependent on their parents' wealth. And for a lot of people who are just upper-middle like me and aren't "rich", they couldn't get high-paying jobs later.

Everyone envies someone else's life experiences, but it's still not "everyone is the same", which is nihilistic. Some people stuck in a dead-end job, and those who didn't have choices usually only get pity. So it's kind of cruel for them. Anyway, don't get stuck in isolation or browse forums where people amplify their grievances. Try to always spend some time socializing. While we could have better options, my past experiences were definitely not "completely meaningless" though. And we got out of China just in time.

By the way, stop telling those terrible humblebrag jokes in the US like, "I didn't study calculus back in my university", "I am genuinely struggling with everything and I was always bottom of the class in school", "You seem to be playing everyday and enjoying your life, so you must be very rich and an effortless genius in everything.", "Actually, you don't have to work hard like me, I heard someone's parents bribed someone to get ahead." That doesn't work and it is sometimes offensive. You can troll someone, but please don't weaponize your cynicism and grievances at them.

As for "you are always lazy and disobedient" brainwashing, this is already in the territory of emotional abuse, like sadists in a reeducation camp. In fact, I am actually extremely hardworking, and most of what I achieved so far is the product of self-discipline and relentless grinding.

Anyway, just feel free to spend a little more of their subsidies - you already gave them more than enough to brag about. My parents are like a walking embarrassment right now. (Though of course, they are still your ultimate safety net. The world is cold and indifferent, and there are very few things that come unconditionally. So don't go absolute and cherish what you have) 

Besides the daily lab grinding and basic socializing/walking, almost everything else is online now. 

Before we actually try to find an easy solution, perhaps there really isn't any easy way out for now. 

When your confidence, trust in the system, and sense of security all completely broke, it usually takes a lot of time to recover - long after you finally passed the remaining exams. All the gaslighting before, all the feeling of being trapped, all the previous occasions where it crossed your personal boundaries, all the lost of control, you didn't deserve it. And you start to turn a little bitter. You want to find a scapegoat. Did your parents deceive you? Was it all because of China? Do you blame it on the people around you? And blaming it on people doesn't work anymore. (But obviously there is still no good feelings about China)

During the burnout, you are high on adrenaline and you have a clear sense of purpose. After the burnout, that's when all the exhaustion finally hits you hard. (and in my case, it also came with adulting challenges) 

There was a time in 2016-2022 when I was genuinely fascinated and obsessed with the white middle class America. I read hundreds of English books while in China, far more than Chinese books. When I was in 6th or 7th grade, Barnes & Noble or local bookshops were my favorite place. Meanwhile I never quite liked Chinese novels.Then when I went to California for an exchange year, and I tried to go to Barnes & Noble in Emeryville, and all the YA books suddenly became very boring. The glow was partly rose-tinted glasses from the start - it's about your escapism and your effort of running towards it. Basically I outgrew YA books and not anywhere in the US is a paradise. But it's also not just a mirage either, the wealth, personal freedom, and prestige are very real, if you are in a good zip code. The good American suburbs are very appealing, and they are much better than China. 


Media is about advertisement, propaganda, and narratives. Media is about resonating with other people and capturing their grievances. (Ok, just some useless textbook bluff) Media is global and everywhere and you should be in it. 

As for this blog, it's mostly just for myself.

When I was in China, BookTok could be a very good niche to tap into back then. Except I didn't have a smartphone and I didn't bypass the firewall until 2022 when I was already in college. And I quickly lost interest in English YA books after that. You have to actually care about something to start a channel about it.

I could've posted about Shanghai, but I am not in Shanghai right now. I was too burned out back in Shanghai. And I want to make it in long-form YouTube videos, but long-form YouTube is harder to break into and I don't scroll English TikTok now. 

The Chinese Internet moved way too fast and I also don't care about it now. I had a WeChat blog with around 100-200 followers, a lot of them my classmates and their parents, but I posted mostly in English. (that's a dead-end because nobody actually read my English blogs back then. English fluency was just social currency in social circles in Shanghai. And you're not even supposed to be too westernized or something - you are supposed to pretend to post in English and play along smoothly in the superficial domestic status game. But I took it literally and meant exactly what I was writing, ok, so here we are.)

I haven't planned starting an English channel yet. Gaming channels and kids' cartoons get a lot of views but I'm not into either of them. I haven't thought of an angle yet - I'm currently only into Russian. Basically I am not a professional influencer, and I don't want to do it like a full-time job with daily tasks. You are just doing what comes to you lately and occasionally search for some angle on social media.

When you are constantly exiled to random places, feeling invisible and unable to relate to other people (add to that the fact that I cut off my home culture and how my parents are not spending their money for my enjoyment), the constant anxiety literally make you crave for attention and visibility. 

In books such as "Dream of the Red Chamber" - every sentence, every gesture, or where people sit - everything has 10 layers of meanings. I mean, literally, every single, nitty-gritty detail out there. You don't need to manipulate other people, but know your leverage and protect your interest. Never let anyone take the moral high ground. 


我之前只有过别人看着我破防羡慕我的份，每个阶段都是！现在你们也赶紧看着我，羡慕羡慕一下吧！现实中得不到​​这种感觉。老實人的下場，總是很可氣又很荒誕可笑，每個階段總是吃虧。其实早在上初中的时候，这种不平衡感就有了。我去市北初级中学的时候，本能的反对高压式教学，学校里老师们的说教，和各种毫无意义的科目。只是当时我非常的顺从，自己并没有什么叛逆，让干什么，就干什么。我是一个非常听话，自律，老实的孩子。然后当时有一种幻觉叫做「只要你撑住4年，你就能享乐了」。啊，真是气死我了！小时候听到那些毒鸡汤。当时其实我也不知道，只是老老实实的努力拼竞赛。美国的好社区比美国的普通人强，美国的普通人比上海人，活得爽得多。上海的普通人，又比内地人强很多。
高中进入国内高中，没有直接去IB，一半也是我自己没有主意。可以说是年纪小，被周围人和疫情影响比较多，自己也一直在动摇。已经非常缺乏正向回馈了。当时已经快要没有动力了。

以后要么说英语，要么说俄语，反正得是英语流利的！唉，担心都是多余的，只是我现在确实不想融入这种集体罢了。我连表演的兴趣都没有。现在一直没谈过，亏了就是亏了，那可不要到婚后，自我膨胀了想寻找补偿，再被外面的诱惑算计了。感觉就出问题了，当然不可能配合咯。
但当时仍是选择稳定的折中方案。表面上看光环很多，但是真的快受不了，合肥也很无聊，加上正好赶上封控，同学也说不到一起去，活得很憋屈。之前就一直在搞数学竞赛，加上现在这种苦行僧一样的日子，什么时候熬到头才能享受一下！数学竞赛不能吃，学历不能吃。反而是你没崩溃，没有早早走国际路线，实际上过得很痛苦。当时就该转学的，但中科大别的同学普遍出身很一般，包袱很重，这种转学的想法是根本没有的。后来大二上就面临封控成绩开始下滑，但还是申请到了伯克利的交换。然后就彻底崩溃了！然后人才坚定的要出国，逃出去。


"My soul remains deeply rooted in the Central Plains of China. It has a profound literature tradition tracing back 2000 years - poems as old as the time of ancient greek that I can still recite today. I hope to carry on the incredible work ethic of humble farmers and ancient scholars! Part of my roots traces back to the rugged mountains of Gansu. It was part of the silk road - a fusion of Chinese and West Asian culture for hundreds of years. The sheer resilience of my grandparents' generation deeply inspired my journey!" 

看看我，被困這麼多年，在小地方沒事可幹。先是6,7年學英語，這大概又要6,7年學俄語。且不說是不是真愛，確實無聊啊，演和不演沒啥區別。就甭说了，恁就算了吧。正常的直覺也會告訴你出問題了
人生很多時候，不能僅僅用一種理論來解釋，不能僅僅歸因於一個人，一件事。往往不同人站在不同立場，每個劇本都有點道理，但是單獨拿出來說，在現實中都有點片面或虛無。一個人缺什麽，而且感到痛苦了，它們就對什麽有執念。我不缺錢，不缺智商底氣，不缺見識，闖蕩能力和語言能力，不缺執行力和自驅力。我缺乏精神上的安全感，歸屬感，和親密關係。有些別的東西我也缺，但並不計較，例如語文能力，比如對面子，對光環的執念，已經沒有了。

別人，也可以這樣看一看。它們(gender neutral)缺什麽？一方面，是真的在意的 - 其實就是說一個人在意而且缺乏的東西。是缺錢？那就會對錢特別敏感，不敢花。是覺得自己缺智商底氣？可能平時沒什麽底氣，平時喜歡裝之類的。是眼界不足，來到大城市的人？可能也有一些顧慮吧。是缺英語？是缺安全感？總之，精準把控一個人。或某些表現，如説，白左，不缺錢，不缺安全感，但是很可能因爲缺了某樣東西，心裏空的荒。反正缺少的這種自己非常在意的東西，往往是人小時候的印記啊。往往可以影響一輩子。

清醒靈活，信息靈通。還有就是處理好人際關係。這比努力重要得多。後面的路還很長（暫時即使不特別努力，也要保住基本盤）。到现在都没谈过恋爱。全都为了以后能赚钱留在美国了。全都是为了减少现金流出了。好歹也有个人，有个家，男的有奔头吗。人在美国，看见周围这些又不勤奋又不聪明的美国人，真的破防了！



Once I graduate, suddenly I began to have a more objective view of my university. Even when I was refusing to do the coursework, USTC did not expel me, demand the micromanagement and suffocating pressure. Despite being lonely, I was still learning Russian, spending half a day on western social media, constantly walking and cycling around Hefei, photographing the sunset, exploring tech, and writing existential blogs. Having the free time to be cynical and romantic, and write tens of thousands of words sprawling journals in a foreign language ranting about how much the environment sucks is a privilege, and I must thank my university for letting me afford this "luxury good".

Also, I've only known China through the lens of my terrible high school and USTC, where I experienced burnout and I was always single. In fact, Shanghai is not that monolithic and the reasons for leaving are deeply personal. Maybe there are certain environments that aren't that toxic for me. During my childhood I did not feel this much hatred or have this strong urge to escape.

### How I Failed in Socializing at Cal

Recalling some socializing experiences in Cal. I was 17 by then.

I quickly joined the Discord student hub, I posted on Reddit about being excited to be there, and I joined the Chinese student WeChat group.

However, I walked straight into 2 massive problems. When I first went to Cal, I still had to do take finals in China remotely (thanks to the covid policies back home postponing finals till February). Also, I was in concurrent enrollment, which means you are placed in the lowest priority for course selection, and EECS makes it worse. You can only be sure of what classes you are taking at around the third week.

I went to a business club or something, the first time people met in a large building. And when I went in there it was insanely loud and everyone was talking to everyone, like, 200 people in that building. So I left.

Then I went to a running club. Even the cal running club was very fast and I couldn't keep up, they do 65-70 second laps for several laps.

Then I went to OCF, OCF is more chill and probably the only tech club without any barriers, and people are actually passionate, but there isn't anything to talk to if you don't have a tech problem they can help you with.

Then there's a stat club, I went for a coffee chat with a member. They say they teach full-stack. They need 2 rounds of interviews. I was like, ok, bye.

There's a hiking club. I went there but it was some guys walking on a rope between trees in the first meeting. I exchanged Instagram with someone, but I don't think people care. So I left.

Then I went somewhere at night in north Berkeley, and it was another kind of meetup or something. It was so dark there. Finally I arrived and found some people but the foods were gone and they were leaving.

I went to the YA and creative writing decal. It's really cool, but I couldn't sign up for the class for 3 weeks and ultimately left. And before I failed I heavily prioritized CS. I should have stayed longer to hang around though.

I had a partner for the AI course, he came to my apartment and we worked on the first project together, but I ended up dropping the course.

Then the remote finals hit (actually I did ok in the finals compared to the failures later), my energy crashed, and I genuinely got lost in a big school. And I was also under heavy pressure to grind CS. And obviously I didn't want to hang out with Chinese students on WeChat. And I never had the energy during the year.

In the second semester I only went to the ML club introduction, and, as expected, they rejected me. I enrolled in 4 courses well beyond my capacity. And I was walking around a lot, taking the Bart to a station like Fremont, Emeryville, Lamorinda, then walking for 1-2 hours around, and taking the bart back. Or I ran down the city to the shore and Albany a lot, since it's downhill, and just running there and back. I had a lot of lonely coffee or cookies in Moffitt, not the place to strike up any conversation with strangers. You go in and everywhere there's a person with a laptop.

I even went to the Berkeley high school several times. I was the same age 17-18 back then. Once they were playing a basketball game and people were cheering, and I sat there among students. Once or twice they played soccer. I went there once in the morning and I stayed half a day mostly wandering around the campus and in the library. But I didn't talk to anyone though.

I lived in shared bedroom house with 5 housemates at the start. One roommate, female, with her boyfriend most of the time, just "polite hi". Another roommate, male, stuck in his room gaming and I don't know if he ever goes out. Another roommate, female, from UK, working in Lawrence labs, always with her mom and very closed. Another roommate, male, seen once like in half a year. Then at the second semester I lived in a studio at north Berkeley.

I spent a lot of time at Moffitt and in the "main stacks" bunker.

But ultimately I was already taking 3 to 4 upper div math/cs courses with almost no foundation every semester. My goal last time was not social integration - it was explicitly to study as much CS courses as possible and to prepare for research. I did feel the consequences of neglecting mental health and socializing. I am grateful for the exchange oppurtunity, and looking back, I am very proud of my academic achievements in Berkeley.

### Clubs

I want to be chill, and I want the people in the clubs to be relatable.

- Creative Writing: https://hogsync.uark.edu/cwc/home/ (No Instagram)
- Main Hill Media: https://www.instagram.com/mainhillmedia/
- UATV: https://www.instagram.com/uatvnews/

A lot of interesting student associations, but please no CSSA

- Eurasian Club: https://www.instagram.com/uark_russian/
- Mexican-American Student Association: https://www.instagram.com/uark_mxsa/
- Central American Student Alliance: https://www.instagram.com/uarkcasa/

There is a "The Movement Company" on Instagram, but it seems very professional and not chill, the other dance clubs seem chill.

- Swing Dance: https://www.instagram.com/uarkswing/
- Ballroom Dance Club: https://www.instagram.com/uofaballroom/
- Hilltop Country Dance Club: https://www.instagram.com/hilltop.twosteppers/

Some other clubs. I want communcation and ease of social integration.

- Book Club: https://www.instagram.com/razorbookclub/
- Bridge at Arkansas: https://www.instagram.com/bridgearkansas/
- Mental Health Awareness Organization: https://www.instagram.com/_mhao_uark/
- Film Appreciation Forum: https://www.instagram.com/uarkfaf/

Time has finally come for me to go to the US, but the disillusionment probably won't end there either. In the absolute worst sceanrio, I can go to Canada, get a citizenship, and go back to the US again.


When you stop getting a red star on your head for studying something, you are not sure if you want to study it anymore. When you start to deconstruct the literature you read and criticize the institutions, and you don't have a new set of values and a moral compass to replace it, you feel nihilistic. When you look at other people and you realize most people are passively falling into short videos and forums, and this also doesn't seem to be what I want to be doing. During your teenage rebellion years, you were reactionary - thinking about becoming independent and running away from your parents and school. Now you finally graduated, and between different professions, different cities, and different goals, which one should you be working towards? It's not until your early 20s that these questions hit you like a train. 

And also it seems like time is no longer infinite. Back then it seemed that you can change your major, fail a class, go on an exchange program, go somewhere to backpack for several months, and be completely fine. Now, choosing a city and working a first job take another several years. Every choice seems to come with greater responsibilities.

The whole competition pipeline is basically an entry ticket to a US tech/quant job. Not that the tech/quant job is bad or something - it is actually very good. It's just that there are other entry tickets to that - like being a US citizen in a public Ivy where your parents did the heavy lifting. Or you can go to a Chinese university through the normal Gaokao track, and then go to grad school in the US. And you would all end up in the same place. And if you fail to deliver or make a profit, the other person gets the promotion. 

All the competitions were just means to an end. They do not grant you money, attention, or power/connections directly. You can't eat artificial "prestige". (To be fair, USTC did give me some connections, but you will have them regardless of your GPA or how hard you work)

(Research right now is also similar to that if you aren't in big tech companies. A professor at a top university, which is extremely difficult and rare, still doesn't earn much money without commercializing their research. The wealthiest researchers cofounded a company. You should just get the entry ticket.)


In China they play a very complicated social game. To thrive in China, you need to have shrewdness, interpersonal maneuvering, saving face for others, and constant calculation of the people around you in the room. People are constantly running complicated Calculus with 99 layers of iterations in their heads. I am a complete idiot in this game. By the way, unlike "EGE" or "SAT", you need this shrewdness for the Chinese subject in Gaokao. (Which I scored lower than 90 out of 150)

So I was born in this cult - that's how much of my teen went away. One endless grind lead to another without giving me happiness (big city, belonging, love). Now that even when I defected and ran away to the US, I still don't have my own money and have to start from zero. Well, I am still in the same situation.

1. Since I am too proud to admit that I am doing this utilitarian, unglamorous grind, I simply retreat into melancholic Russian aesthetics and confuse everybody else and myself, so that nobody knows what I am doing. 2. I lack a sense of belonging and love. I was always in peripheral places. As mentioned before, if I don't relate to the local culture (provincial China, American south) and it doesn't feel superior, I am very bad at fitting in and flattering people. I would want to try hard to assimilate in a prestigious coastal suburb in Connecticut or the Bay Area. Work harder, we still got a long way to go!
3. I would spend the money if I am to earn money later. 
4. Working in tech and earning money is my own game. Hating suffering is not the same as wanting to relax and give up your ambitions. If I am to play it, I would still try my best (just never becoming like a mid-manager for the sake of it). I still do like winning, I just want the win to actually mean something.

If I have money, I want to spend it instead of hoarding everything. The whole point of earning money is to buy back your freedom and happiness. 

I was used to very black and white thinking. So it's like, when I like something, I would ignore everything else, go all out and push it to the limit. However, life isn't optimizing just one thing - like, sacrificing your personal life for more than a decade actually hurts. You want to find a balance in your life.

Also, if suffering becomes your religion, you end up like my parents. (note, this is not actually earning more money) You don't care about your personal enjoyment (which is "sin"). You become highly precarious and paranoid. And worse off, you become a hypocritic Chinese rent-seeker yourself, while pushing your kid to grind endlessly. Well, I was born into this cult, and I kept having conflicts with it, and I finally got away from it! In fact, the most loyal followers of suffering in China don't end up earning much money. They optimized themselves into obedient prisoners, like my nefarious high school. They become pitiful, lousy, selfish creatures.

Anyway, learning English took me like 7 years from 2016-2022. And after I became fluent in English, my Chinese immediately began to decay.

I had been learning Russian more or less since 2023 (and I was learning Russian from English), but after 3 years I still couldn't get the grammar right without a grammar correction tool. 

And I used to think watching videos with subtitles/dubbing or reading translations means you are lacking effort and getting a dumbed-down version of something. Well now, no need for perfectionism or snobbism. You can absolutely appreciate things in the languages you don't understand.

So for example, maybe you cannot appreciate the towering genius of Tagore in Bengali or the deep philosophy of Rumi in the original Persian, very unfortunately! (Even though I really like "The Last Poem" song from one of my favorite Soviet Romeo and Juliet movie, which is originally written by Tagore) You can't collect all the different interesting souls on this planet, whether it's in Tatarstan, the Caucasus, or the Middle East.
