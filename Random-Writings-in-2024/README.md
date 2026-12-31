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

老舍写道“他想要给孩子们唱上一段，可是心里直翻腾，开不了口。”老舍写这篇文章的时候，正是国破家亡，风雨飘摇的年代。但是这么多年过去了，时代似乎进步了，为什么我们读到老舍文字的时候仍然会产生共鸣？按理说，这么多年过去了，这种作品早就应该被时代遗忘了，被教科书淘汰了吧。其实不然。虽然时代好像进步了，但在现实生活中，仍然处处充满着这种荒诞感。面对重重户口壁垒，外地学子拼命努力，仍然在上海买不起一套房子的时候，这是实实在在的“开不了口”。一个普通人从中学到大学毕业，一直在勤奋努力，现在终于毕业了，等待他们的却是高强度996，给钱又少的工作。试想，当他们面对大城市国际学校里的少爷公主们，能开的了口吗？

彼时的这些竞赛，补习班，名校，其实也就是江南七怪水准！好像你竞赛获奖了，进入什么好学校了，就能成为人上人，但只是拿到一张入场券而已！而后面的容错率非常低。郭靖二十多岁的时候只花了2年就成了高手。你往往要奋斗到30，40岁甚至更久，通过长期的努力，才能赚到很多钱。而像郭靖娶到咱富家千金的剧本，更是只能幻想一下了！人家都要什么门当户对，你以为那么容易搞定人家？外地学子看见出生在上海本地的孩子们，内心就如同苏联晚期电影《信使》中，出身工人阶级的伊万在莫斯科国立大学教授家里一样。面对人家莫大教授虚伪的冷嘲热讽，我们都是伊万，都是那个考试落榜，准备参军的的快递小哥。

> “为什么不行呢？如果我结婚了会怎样？比如，假设我把您女儿追到手，跟她结了婚——那一切不就都顺理成章了吗？您人脉广，又有钱。您总不希望自己唯一的女儿过得不幸福吧？您肯定会想办法让我进大学，给我找份轻松体面的工作，甚至还能弄套公寓，对吧，阿格涅萨·伊万娜？！”

还是刘姥姥的智慧，咱庄稼人，生来就是苦命的，年轻的时候只能劳动，爱个花儿的，不能风流！看懂了人情练达，你算是看懂了中华文化的很大一部分。看看人家拔一根寒毛，怕是比咱们腰杆子还粗呢！还是您佬这个小福星，老寿星们今儿有福了，吃个食量大如牛！

不忍登高临远，望故乡渺邈，归思难收。十年前在中兴路和中华新路上，背诵八声甘州，看着秋雨思念的是波士顿的美好时光，面对初中的高压竞赛和常规课程，心里充满了苒苒物华休的感觉。而年去岁来，走了这么多，更加感到，何事苦淹留？而这十年，怎禁得每年对着那秋天的暮雨，竟不知故乡在何处，而又在哪里能留下呢？

谁家秋院无风入？何处秋窗无雨声？江南游子，栏杆拍遍，无人会，每每秋风刮起，心中自然有了莼鲈之思，想起了江南水乡，亭台楼阁。想起了四川北路的小吃，俞泾浦的小路，外白渡桥的浪漫，当年徐浦大桥下前滩散步的荒凉，和金桥碧云的林荫路。正如《桂枝香》，念往昔，繁华竞逐。却为了美国梦，不能像张季鹰一样回到江南，也只能在华人教堂和日料店里吃鱼了！我好怀念上海的永和大王，真功夫，老娘舅，还有那些巴比馒头包子的连锁店！

努力工作直到七十多八十多岁不退休，然后在暮年时期大彻大悟，修行佛门，从心所欲的“儒释道”的合一的境界。在暮年的时候，你才会悟出，正如《水龙吟·问春何苦匆匆》，世上功名，老来风味，春归时候。李清照暮年的时候写道，怕见夜间出去，不如向帘儿底下，听人笑语。在元宵节的时候，看着别人热闹，这种看破不说破，怕被人看见自己两鬓花白，只能在帘子外面看着年轻人嬉笑了。当你在僧庐下听雨时，一切的悲欢离合已经过去，陪伴你的，只有点滴到天明的凄惨的冷雨。蒋捷这种意境，是我这个年龄段的，没有经历过人世间的沧桑的年轻人，所体会不到的。苏轼在黄州写道，下了大雨，同行皆狼狈，自己唯独不觉得。归去，也无风雨也无晴。这就是人一生的意义。

还是国立台大的，欧老师红楼梦和文学史，刘老师宋词，看过很多，非常的喜欢！以后也常可以看一看！还是在台湾，才是真正传统文化的精髓，而不是糟糕的糟粕！台湾的国中和学测，也比大陆领先很多！而且台湾的卤肉饭，也是最好吃的！就连台湾新竹的科技，也非常让人赞叹！台湾的美国学校，和桃园的大园国际，都是非常好的学校，看到vlog真的羡慕不已！我的小学里很多台湾人，我也会说台湾腔的普通话，但是在第二个小学，非常可惜，只待了一年！去垦丁的时候，虽然已经记忆模糊，但是真的很美丽！饭也很好吃！台湾也有一个”中科大“，叫“台中科大”，感觉真实非常好的一个地方，vlog氛围也比大陆强很多！看看另一个中科大学生的一天，温柔的同学们，松弛的生活，还是看他们吃的，还是男女比例，唉呀，看着vlog就能明显可以感觉到巨大的差距！

起点高的人，又有什么烦恼了？烦恼在于，即使父母托举，你根本没法轻松复制父母的成功。父母靠吃苦加上时代红利打出来的一块天地，要是你自己想再打出来一个类似的，谈何容易？古今中外都是这样。如果花着父母的钱去享受，砸掉几百万的家产，然后随便混个工作，也可以大概不滑落下去。人很容易产生强烈的挫败感。最好不求去美国发展，这好像很容易。但你要是再回去竞争，再复制一边甚至超越父母的成功？小镇做题家很困难，张江的孩子自己拼到同等地位，仍然非常困难，而且一路都是和小镇做题家在一起。物质和条件上有一定的托举，但心理上明知道自己有退路，又有很多身边人放弃了求轻松稳定的情况下，心理上往往更难。所以张江孩子和小镇做题家都只能去美国混了。

"My soul remains deeply rooted in the Central Plains of China. It has a profound literature tradition tracing back 2000 years - poems as old as the time of ancient greek that I can still recite today. I hope to carry on the incredible work ethic of humble farmers and ancient scholars!"

"Part of my roots traces back to the rugged mountains of Gansu. It was part of the silk road - a fusion of Chinese and West Asian culture for hundreds of years. The resilience of my grandparents' generation deeply inspired my journey!" 

本科仍然在国内的基础上，再去出国杀出来，仍然非常得难。

加上家里本来也是，退路也没有


人自然就势利眼，一直看着身边人不太看得起，又没看见谁可以热脸贴上去。

好不容易在伯克利拿命拼出了成绩，结果回国回到合肥（在他眼里是个无聊透顶的地方）....
好不容易在合肥又拿命毕业申请了，结果为了拿全奖，保底留美

以前认为金融可能会让人虚无，科技可能更好。现在反而更喜欢东海岸的郊区了，尤其是Connecticut州Fairfield的几个地方。去过之后人又有了很强的动力！即使是湾区也是Lamorinda。不喜欢跟非常焦虑的人在一起。

小时候去国际学校，又去波士顿，又去尔湾的，心气怎么可能下得来？见过好东西的人，实在很难强迫自己喜欢土地方，再去试图迎合，太难了。哪有先这样再去卷高考的啊，真的脑残了。想靠近的都是东海岸精英，或者起码也是上海国际学校阶级的人。瞧不上别人，实力又还没展现出来，形成了死局。


而且我算很能妥协吃苦的了，换个谁，即便是普通上海出生的，去合肥待几年，都大多会不愿意的

能拿到硕士又

感觉就出问题了，当然不可能配合咯。

阿肯色根本不了解就跑过来了，哎，一看又是好几年啊

你把一个人的胃口、眼界和生活标准，从小就吊到波士顿、加州、上海张江这个档次了，

就甭说了，恁就算了吧

## People From Different Backgrounds

A few people's dads work at tech sales or food sales at Texas or Arkansas and they are pretty rich! Some other people are from trailer parks in rural Arkansas. And a lot of people are just normal middle class Americans. If I had gone to WashU or Emory, people would generally be from much wealthier backgrounds! And then there are the south Asian grad students whose parents gave everything to help them succeed in the US and they must do good in school and save every penny. You can easily sense if someone is relaxed and confident from a mile away.

Someone can express a strong personal interest in you, comment on your Instagram, and then flake the very next day. I was usually the one doing this to other people in China before - except other people never did this to me! People remembered my name, and I think everyone likes me! You feel like you either know the rich and popular ones, or you don't know other people well enough. In fact, if someone is silent on social media and also not very visible offline. I'm literally not aware that they exist. I am still single even in a "gender balanced" place, but I'm fully ready for love! In short, I am confident in my charisma, actively making videos on TikTok, and waiting for my exile to end!


### YA Novels

There was a time in 2016-2022 when I was genuinely fascinated and obsessed with the white middle class America. I read hundreds of English books while in China, far more than Chinese books. When I was in 6th or 7th grade, Barnes & Noble or local bookshops were my favorite place. Meanwhile I never quite liked Chinese novels. 

Then when I went to California for an exchange year, and I tried to go to Barnes & Noble in Emeryville, and all the YA books suddenly became very boring. The glow was partly rose-tinted glasses from the start - it's about your escapism and your effort of running towards it. Basically I outgrew YA books and not anywhere in the US is a paradise. But it's also not just a mirage either, the wealth, personal freedom, and prestige are very real, if you are in a good zip code. The good American suburbs are very appealing, and they are much better than China. 

### Chinese Stuff

I am actually using slightly more Chinese and consuming more Chinese media since coming to the US! Whenever I am in the US, I consume more Chinese stuff than I do back home. Classical Chinese literature is truly unmatched and will be part of me forever!

I had a fever, and I was so weak and so dizzy. I needed to watch something to pass time. And I began watching the Wuxia movies again, and I could not find a better TV show! Chinese Wuxia TVs evoke the misty rain in Jiangnan, the ancient pavilions and lakes, the island with endless peach blossoms, and the distant, cold, vast, dangerous Gobi desert. Watching western movies only makes you more dizzy in a fever - I don't want to watch ugly, greasy men in dirty bars! (aside from like the top classics like GOT, Narnia, and LOTR)

My taste in Chinese TV shows barely changed after 10 years. I don't know any tier 1 Chinese actors now, and it seems that short videos and short dramas are getting popular? I don't know, I don't care. I don't know any anime, web novels, or new video games, etc. I am still in that era of historical dramas and civil war movies on TV, oral storytelling, and the four classics. I am yet to watch the Russian/Soviet ones such as "Gypsies Are Found Near Heaven", "Prince Igor", "Taras Bulba", "Quiet Flows the Don", but they are relatively short movies. Only Chinese TVs with the 30-40 episodes are that addictive and finds you right where you are with the childhood nostalgia and historic vibe.

### Redis and Data Stuff

By the way, you would want to use Redis for text, like, just Redis. Redis these days can be very good standalone databases. Data moves from fast (smaller) to slow (larger): Redis, Traditional DB (like Postgres), then server/Disk/Github, then R2/S3/Glacier. And basically, when you need more high-frequency reads and writes, Redis is usually the better choice.

I used Postgres and MongoDB for a long time myself. And they are quite complicated. We are not designing a bank system! We don't need that much relational BS anyway. By the way, I got terrible scores in those database courses back in USTC. I don't care. You only need to care about the several thousand lines of C code in Redis and use your AI Agents to do anything.

### Feeling Lost In Your Early 20s

When you stop getting a red star on your head for studying something, you are not sure if you want to study it anymore. When you start to deconstruct the literature you read and criticize the institutions, and you don't have a new set of values and a moral compass to replace it, you feel nihilistic. When you look at other people and you realize most people are passively falling into short videos and forums, and this also doesn't seem to be what I want to be doing. During your teenage rebellion years, you were reactionary - thinking about becoming independent and running away from your parents and school. Now you finally graduated, and between different professions, different cities, and different goals, which one should you be working towards? It's not until your early 20s that these questions hit you like a train. 

And also it seems like time is no longer infinite. Back then it seemed that you can change your major, fail a class, go on an exchange program, go somewhere to backpack for several months, and be completely fine. Now, choosing a city and working a first job take another several years. Every choice seems to come with greater responsibilities.

> Надежда — мой компас земной
> А удача — награда за смелость
> А песни довольно одной
> Чтоб только о доме в ней пелось

(Надежда)

> Hope is my compass here on earth,
> And luck is the reward for being bold;
> Yet one song is all I truly need—
> A song that tells of home.

(Hope, Soviet music in the 70s, famously performed by Anna German)

### Music Vibes Again

- [Золотые шлягеры СССР. 1970-е](https://www.youtube.com/watch?v=xlO5plYPR-I): 70s Soviet nostalgic music
- [Кинопанорама. Владимир Высоцкий. Монолог (1980)](https://www.youtube.com/watch?v=n8j3gt35Fd8): Vladimir Vysotsky's concert in 1980. In the same year he died of illness. He is a famous Soviet singer-songwriter, poet, and actor.
- [Большой детский хор ЦТ и ВР под управлением Виктора Попова. Сборник песен 🎈](https://www.youtube.com/watch?v=mv21uTHQVZg): Big Children's Choir, one of the most popular children's choirs in USSR.
- [Кубанский казачий хор. Концерт в Омске](https://www.youtube.com/watch?v=oe1qFiqMWL4): Kuban Cossack Choir, they perform Russian and Ukrainian music.
- [Евгений Крылатов. Любимые песни из детства и фильмов](https://www.youtube.com/watch?v=0pbi5v7oNc0): Yevgeny Krylatov is famous for writing children's songs for movies that are very striking and pure.


## Part 4 Basically the Last Part (in English)

### A Basic Overview

There is a big disconnect between how you're feeling day to day and how you're actually doing. Someone can be miserable and sound bleak even if they're in a good long-term position (low cash burn, solid network, relatively certain path to a green card and a good tech job). On the other hand, someone can also be very happy and optimistic even if they are in a bad long-term financial position. (big city, high cash burn, vibrant social life, useless degree, no guaranteed path to a job)

An analogy is like a trendy cafe vs a gritty takeout restaurant, your financial spreadsheet has little to do with how you look like from the outside. Opening a fashionable cafe or museum usually burns money, while an unglamorous small family restaurant where everyone works to their bones can usually stay alive. But people usually do the gritty jobs because they're poor. They don't do it to enjoy their lives. They do it so that their kids don't have to do it later. 

I was used to very black and white thinking. So it's like, when I like something, I would ignore everything else, go all out and push it to the limit. However, life isn't optimizing just one thing - like, sacrificing your personal life for more than a decade actually hurts. You want to find a balance in your life.

Also, if suffering becomes your religion, you end up like my parents. (note, this is not actually earning more money) You don't care about your personal enjoyment (which is "sin"). You become highly precarious and paranoid. And worse off, you become a hypocritic Chinese rent-seeker yourself, while pushing your kid to grind endlessly. Well, I was born into this cult, and I kept having conflicts with it, and I finally got away from it! In fact, the most loyal followers of suffering in China don't end up earning much money. They optimized themselves into obedient prisoners, like my nefarious high school. They become pitiful, lousy, selfish creatures.

If I have money, I want to spend it instead of hoarding everything. The whole point of earning money is to buy back your freedom and happiness. Prioritize "cash flow". If you don't actually spend your money, you will run out of motivation to work hard. 

In top zip codes (like Zhangjiang, or parts of the Bay Area), it is usually better to just rent there. People are speculating that the property prices would go up, and a landlord's cash flow is very low. If you take on a mortgage, combined with the property taxes and maintenance fees, it costs way more than just renting. (And if your parents are providing the down payment with strings attached, that's another completely different story. We don't talk about it now.)

So I was born in this cult - that's how much of my teen went away. One endless grind lead to another without giving me happiness (big city, belonging, love). Now that even when I defected and ran away to the US, I still don't have my own money and have to start from zero. Well, I am still in the same situation.

1. Since I am too proud to admit that I am doing this utilitarian, unglamorous grind, I simply retreat into melancholic Russian aesthetics and confuse everybody else and myself, so that nobody knows what I am doing. 2. I lack a sense of belonging and love. I was always in peripheral places. As mentioned before, if I don't relate to the local culture (provincial China, American south) and it doesn't feel superior, I am very bad at fitting in and flattering people. I would want to try hard to assimilate in a prestigious coastal suburb in Connecticut or the Bay Area. Work harder, we still got a long way to go!
3. I would spend the money if I am to earn money later. 
4. Working in tech and earning money is my own game. Hating suffering is not the same as wanting to relax and give up your ambitions. If I am to play it, I would still try my best (just never becoming like a mid-manager for the sake of it). I still do like winning, I just want the win to actually mean something.

### The Competition Pipeline and Diminishing Returns

The whole competition pipeline is basically an entry ticket to a US tech/quant job. Not that the tech/quant job is bad or something - it is actually very good. It's just that there are other entry tickets to that - like being a US citizen in a public Ivy where your parents did the heavy lifting. Or you can go to a Chinese university through the normal Gaokao track, and then go to grad school in the US. And you would all end up in the same place. And if you fail to deliver or make a profit, the other person gets the promotion. 

All the competitions were just means to an end. They do not grant you money, attention, or power/connections directly. You can't eat artificial "prestige". (To be fair, USTC did give me some connections, but you will have them regardless of your GPA or how hard you work)

> Бентежне століття загоює рани
> Ще до повноліття тут всі ветерани
> Наповнене світлом минуле прощає
> Чомусь тут ніколи не хочеться чаю
> Не хочеться снігу, не хочеться слави
> Нехай дістається церквам з хоругвами
> Ми просто з тобою удвох погуляєм
> На березі річки, якої немає

(Місто весни)

(The song "City of Spring" about Lviv, Ukraine. Everyone here is a veteran before coming of age... No one craves tea here, no desire for snow, no desire for glory... You and I shall simply take a stroll together, on the bank of a river that does not exist.)

(Research right now is also similar to that if you aren't in big tech companies. A professor at a top university, which is extremely difficult and rare, still doesn't earn much money without commercializing their research. The wealthiest researchers cofounded a company. You should just get the entry ticket.)

### No Easy Solution - Need Some Time to Adjust

When your confidence, trust in the system, and sense of security all completely broke, it usually takes a lot of time to recover - long after you finally passed the remaining exams. All the gaslighting before, all the feeling of being trapped, all the previous occasions where it crossed your personal boundaries, all the lost of control, you didn't deserve it. And you start to turn a little bitter. You want to find a scapegoat. Did your parents deceive you? Was it all because of China? Do you blame it on the people around you? And blaming it on people doesn't work anymore. (But obviously there is still no good feelings about China)

During the burnout, you are high on adrenaline and you have a clear sense of purpose. After the burnout, that's when all the exhaustion finally hits you hard. (and in my case, it also came with adulting challenges) 

Besides the daily lab grinding and basic socializing/walking, almost everything else is online now. 

Before we actually try to find an easy solution, perhaps there really isn't any easy way out for now. 

### Some More About Asian Parents

Growing up in such a family came with rigid expectations of academic performance. You are more like your role is a model employee than a joyful, carefree child. They don't bother about your happiness and your wellbeing. And when you are severely depressed, or you finally face a breakdown and start failing, their reaction is basically, "Why didn't you work harder?" You don't feel a sense of security and you are constantly judged harshly against artificial standards, which make the relationship turn transactional. And I am a very good employee! 

When Chinese parents don't spend money on themselves and they don't have personal pursuits, you know you're in deep trouble. They just turn all the pressure on you to feed their ego - humblebragging their kid to all the other parents in their WeChat moments. If there are three phrases to describe that behavior, it's basically endless self-indulgence, zero empathy, and constant preaching. If they are to move to the US, which Chinatown zip code can they continue to play that trick, and have a circle of friends that worship them? 

As for "you are always lazy and disobedient" brainwashing, this is already in the territory of emotional abuse, like sadists in a reeducation camp. In fact, I am actually extremely hardworking, and most of what I achieved so far is the product of self-discipline and relentless grinding.

Anyway, just feel free to spend a little more of their subsidies - you already gave them more than enough to brag about. My parents are like a walking embarrassment right now. (Though of course, they are still your ultimate safety net. The world is cold and indifferent, and there are very few things that come unconditionally. So don't go absolute and cherish what you have) 


### The Blessings of Life: Do not Live in Your Grievances

It's not just you that feels inadequate about your life. There is a widespread identity crisis among ABCs where they don't speak much Chinese and feel disconnected from their roots. As for upper-middle-class Shanghai kids who went to International schools and US universities, there might also be a sentiment that their happy life is too dependent on their parents' wealth. And for a lot of people who are just upper-middle like me and aren't "rich", they couldn't get high-paying jobs later.

Everyone envies someone else's life experiences, but it's still not "everyone is the same", which is nihilistic. Some people stuck in a dead-end job, and those who didn't have choices usually only get pity. So it's kind of cruel for them. Anyway, don't get stuck in isolation or browse forums where people amplify their grievances. Try to always spend some time socializing. While we could have better options, my past experiences were definitely not "completely meaningless" though. And we got out of China just in time.

By the way, stop telling those terrible humblebrag jokes in the US like, "I didn't study calculus back in my university", "I am genuinely struggling with everything and I was always bottom of the class in school", "You seem to be playing everyday and enjoying your life, so you must be very rich and an effortless genius in everything.", "Actually, you don't have to work hard like me, I heard someone's parents bribed someone to get ahead." That doesn't work and it is sometimes offensive. You can troll someone, but please don't weaponize your cynicism and grievances at them.

### The Performative Theatre of Chinese Culture

In China they play a very complicated social game. To thrive in China, you need to have shrewdness, interpersonal maneuvering, saving face for others, and constant calculation of the people around you in the room. People are constantly running complicated Calculus with 99 layers of iterations in their heads. I am a complete idiot in this game. By the way, unlike "EGE" or "SAT", you need this shrewdness for the Chinese subject in Gaokao. (Which I scored lower than 90 out of 150)

I like Katya Shevchenko's letter from the Soviet teen romance movie "Вам и не снилось".

> Третий раз отвечаю тебе. Учусь плохо, мне ставят тройки из жалости. Директриса читала нам мораль — «Вам и не снилось горе» и буравила меня глазами.
> Танечка говорит, что жизнь больше любви. А глаза у самой тоскливые, как у больной собаки.
> Мне снилось, что между Москвой и Ленинградом лопнула кора земли

(I’m doing poorly in school; the teachers give me passing grades out of pity... Tanechka says that life is greater than love. Yet her own eyes are full of a deep, aching sadness—like those of a sick dog. I dreamed that the earth's crust had split open between Moscow and Leningrad.)

### A Combination of the Environment, Your Fit to the Environment, and Your Personal Talent

Success is like a multiplication of 3 factors, the environment, your fit to the environment, and your talent/hardwork. There's also luck on top of that. 

First, we talk about the environmental factors. The best option for a young person today is the US (Bay Area, NYC, and a few other places). Outside of the US, there are really only 2 other top places, London and Singapore. (though I don't know about Singapore because my Chinese isn't fluent now) Almost nowhere else - Shanghai, Berlin, Amsterdam, the Nordics, Dubai, Toronto - has the same opportunities and ceiling. Someone who works in the Silicon Valley is not necessarily any smarter than the programmers in Shanghai or Moscow. In fact, they might work less on average and get paid more in dollars. So keep your ego in check if you are in the US - you aren't necessarily smarter. You're just better in English and more strategic and you moved to the right place. A change of environment beats grinding out the local competition every time. And Market Street in San Francisco is literally the dream place for everyone in AI!

Having shiny buildings doesn't really mean you will get paid. When you walk around Hefei, you see new parks being built everyday and new subway lines. You see shiny tech parks - Iflytek, Changxin, solar panel manufacturers, and huge integrated circuit companies. And I went to Innopolis and it also didn't look very bad. In fact, the city might look better than the US. Tech parks are everywhere, but companies have headquarters. The best in China is perhaps the tech companies in Zhangjiang, and even then you'd face more competition and get paid much less. It all comes down to the US tech monopolies and the business margins.

Different systems value very different things. If you are too direct, can't read the ambiguity, or you are rebellious and hate artificial authorities, you will be seen as a weirdo in China and heavily penalized. However, take those exact same traits, apply them in the US, and back them with undeniable technical competence, and suddenly you are seen as an "eccentric genius" or a "non conformist visionary". If your communication style is too vague and ambiguous, or you are the "let the work speak for itself" type, probably the US will penalize you. Different people naturally fit into different environments. As long as I stay in the comfort zone of English, a lot of my fatal weaknesses will be covered, while my individuality can show itself. 

### About Attention

Media is about advertisement, propaganda, and narratives. Media is about resonating with other people and capturing their grievances. (Ok, just some useless textbook bluff) Media is global and everywhere and you should be in it. 

As for this blog, it's mostly just for myself.

When I was in China, BookTok could be a very good niche to tap into back then. Except I didn't have a smartphone and I didn't bypass the firewall until 2022 when I was already in college. And I quickly lost interest in English YA books after that. You have to actually care about something to start a channel about it.

I could've posted about Shanghai, but I am not in Shanghai right now. I was too burned out back in Shanghai. And I want to make it in long-form YouTube videos, but long-form YouTube is harder to break into and I don't scroll English TikTok now. 

The Chinese Internet moved way too fast and I also don't care about it now. I had a WeChat blog with around 100-200 followers, a lot of them my classmates and their parents, but I posted mostly in English. (that's a dead-end because nobody actually read my English blogs back then. English fluency was just social currency in social circles in Shanghai. And you're not even supposed to be too westernized or something - you are supposed to pretend to post in English and play along smoothly in the superficial domestic status game. But I took it literally and meant exactly what I was writing, ok, so here we are.)

So right now I am still learning Russian and trying to grow my Russian TikTok vlogging/lifestyle/cooking channel. I am mainly impressing teenagers in Russia and Central Asia now. 

I haven't planned starting an English channel yet. Gaming channels and kids' cartoons get a lot of views but I'm not into either of them. I haven't thought of an angle yet - I'm currently only into Russian. Basically I am not a professional influencer, and I don't want to do it like a full-time job with daily tasks. You are just doing what comes to you lately and occasionally search for some angle on social media.

When you are constantly exiled to random places, feeling invisible and unable to relate to other people (add to that the fact that I cut off my home culture and how my parents are not spending their money for my enjoyment), the constant anxiety literally make you crave for attention and visibility. 

The US rewards attention seeking behaviors and spinning up narratives. It's also  highly forgiving of your mistakes. Support us model minorities who are struggling to navigate the profoundly hostile systemic challenges! This is very unfair and honestly, heartbreaking to see how cruel and biased this country can be! This is a country of immigrants, innovators, and leaders, not a place for bigots, racists, and fascists! I just want to speak out, to find my voice and tell the humble story about myself and the things I am deeply passionate about! I believe every single person has a unique experience and they deserve to be heard!

### About Languages

Learning just one language is brutally hard for me. It's not like someone can speak multiple languages fluently at C1-C2 levels. Anyone who claims otherwise is lying. Or they speak 10 languages at A1. Or like they speak a group of similar dialects, like how I speak standard Mandarin, the Henan dialect, and the softer Taiwan dialect. I can also speak a little Ukrainian and recite Taras Shevchenko now. 


Anyway, learning English took me like 7 years from 2016-2022. And after I became fluent in English, my Chinese immediately began to decay.

I had been learning Russian more or less since 2023 (and I was learning Russian from English), but after 3 years I still couldn't get the grammar right without a grammar correction tool. 

If I can be fluent in both English and Russian (and rusty in my native Chinese), that's already demanding enough for me. I don't want a fourth language anymore. And just like with math, I thought at first I was a genius in languages. Turned out I am just a normally smart guy who is good at grinding relentlessly. I thought Russian was the first niche language to learn (and I wanted to learn German and Spanish after that). Turned out Russian is the last niche language to learn and my Chinese is already severely atrophying. Speaking three languages is basically the maximum for me. This is a very reasonable human limitation, not your personal weakness. (unless you are retired with nothing else to do)

And I used to think watching videos with subtitles/dubbing or reading translations means you are lacking effort and getting a dumbed-down version of something. Well now, no need for perfectionism or snobbism. You can absolutely appreciate things in the languages you don't understand.

So for example, maybe you cannot appreciate the towering genius of Tagore in Bengali or the deep philosophy of Rumi in the original Persian, very unfortunately! (Even though I really like "The Last Poem" song from one of my favorite Soviet Romeo and Juliet movie, which is originally written by Tagore) You can't collect all the different interesting souls on this planet, whether it's in Tatarstan, the Caucasus, or the Middle East.

### Conclusion

Here are some potential things to do in the next few years. You can have some hobbies in Arkansas that you might give up if you go to big cities and become busier.

- Learn to fly an airplane (around 10k here, I wanted to fly since flightseeing in Alaska) and buy a digital piano (around 0.5 years)
- Continue to learn Russian and grow the Russian TikTok channel (2 years)
- Look into the source code of ML and Systems Github projects (1.5 years)
- Maybe an Internship (0.5 years)

As for the long-term plan: Just focus on recovering and writing papers for the first 2 years. Then try to look for an internship and apply to EB1/EB2. (As for connections: Tap into the USTC alum for referrals and internship opportunities)

- First choice: Bay Area AI. AS/MLE/AI roles in Bay Area big tech. Puts you physically close to SoMa. (Get to Market Street as quickly as possible)
- Second choice: Quant (NYC/Chicago). Beats general SWE or non-Bay-Area tech, high cash flow and no corporate politics.
- The fallback: Any FAANG/Top-Tier SWE. Still pays very well and locks in your visa. You can transfer internally later, or you get an "ex-Meta/Google" stamp.
- Last resort: Any tech company just to keep your visa alive. If your US visa really goes into jeopardy, go to London or Canada. Ok, we don't need to talk about it now. 

My favorite character is Stacey and Claudia


I don't like parts of the Bay Area. It's

And I don't like the flashy vibes like Arkansas

Anxious and

Look at those rich, carefree teenagers! It really made us provincial strivers very jealous!

You don't need to manipulate other people, but know your leverage and protect your interest. Never let anyone take the moral high ground. 

In books such as "Dream of the Red Chamber" - every sentence, every gesture, or where people sit - everything has 10 layers of meanings. I mean, literally, every single, nitty-gritty detail out there. 

### 江南七怪，黃河四鬼的“三腳貓功夫“ 

其實早在上初中的時候，這種不平衡感就有了。我去市北初級中學的時候，本能的反對高壓式教學，學校裏老師們的說教，和各種毫無意義的科目。只是當時我非常的順從，自己並沒有什麽叛逆，讓幹什麽，就幹什麽。我是一個非常聽話，自律，老實的孩子。然後當時有一種幻覺叫做「只要你撐住4年，你就能享樂了」。啊，真是氣死我了！小時候聽到那些毒鷄湯。當時其實我也不知道，只是老老實實的努力拼競賽。不過說實話，其實父母當時也是準備讓我出國讀書的。當我從新英格蘭的美國夏令營回到初中的時候，簡直就是回到了地獄！我還記得八年級在倫敦旅行的時候，我去了6次肯辛頓花園，每次都看著彼得潘，最後也不想回去上學！Holy Crap！美國的好社區比美國的普通人強，美國的普通人比上海人，活得爽得多。上海的普通人，又比內地人強很多。

高中進入國內高中，沒有直接去IB，一半也是我自己沒有主意。可以說是年紀小，被周圍人和疫情影響比較多，自己也一直在動搖。直到大一中期才開始堅定要出國，但當時仍是選擇穩定的折中方案。大一上完了，學習優秀，托福考到了109，GRE考到了verbal 157。表面上看光環很多，但是真的快受不了，合肥也很無聊，加上正好趕上封控，同學也說不到一起去，活得很憋屈。之前就一直在搞數學競賽，加上現在這種苦行僧一樣的日子，什麽時候熬到頭才能享受一下！數學競賽不能吃，學歷不能吃。反而是你沒崩潰，沒有早早走國際路綫，實際上過得很痛苦。已經非常缺乏正向回饋了。當時已經快要沒有動力了。當時就該轉學的，但中科大別的同學普遍出身很一般，包袱很重，這種轉學的想法是根本沒有的。後來大二上就面臨封控成績開始下滑，但還是申請到了伯克利的交換。然後就徹底崩潰了！

早期的光環和挫折，看起來大起大落，時而被命運眷顧，時而自己也會摔得很慘。時而此，時而彼，實際上多是海市蜃樓。初中被騙了一次，是對方的錯。現在已經超過10年了！還要一眼看不到頭，在這裏待上好幾年。是個人，正常的直覺也會告訴你出問題了！不僅肉沒吃上，還挨了一輩子打。

老實人的下場，總是很可氣又很荒誕可笑，每個階段總是吃虧。我估計我在阿肯色還是很難脫單了。ins加了一堆，微信加了一堆，認識了一堆人，白人，美籍的華人，剛出國的國內男博士之類，拉美人，還有一大堆教堂的人，每週積極一堆活動。沒找到什麼看對眼的。要麽是讀博的更苦逼的中國人，印度，孟加拉人，基本上都是男的。到現在都沒談過戀愛。全都為了以後能賺錢留在美國了。全都是為了減少現金流出了。好歹也有個人，有個家，男的有奔頭嗎。人在美國，看見周圍這些又不勤奮又不聰明的美國人，真的破防了！在這個巴山楚水淒涼地，可不是嗎！我之前只有過別人看著我破防羡慕我的份，每個階段都是！現在你們也趕緊看著我，羡慕羡慕一下吧！現實中得不到這種感覺，而且確實我不喜歡這種亂七八糟的宗教和喝酒農村文化。唉，真的憑什麼，自己親手把波士頓的錄取書扔掉了。還不是沒錢！吃盡了苦頭，連續困了10年，只能白手起家。因為人，已經被現實磨平了稜角了！天天看著大城市少爺公主們意淫！人低頭了，眼裡的光也算了！一是想經濟獨立一點，二是想保證留在美國。現在看看我，只能上抖音說俄語了！自己搭個“草台班子”，每個評論去收穫不少贊，最好多多收穫一波中亞粉絲，有些還能跟你私信呢，找找存在感和個人魅力呢！其他方面我覺得靈活，反正大城市那麼多人，你只需要找一個過日子。就是不找小鎮做題家或者這種人！太討厭了！以後要麼說英語，要麼說俄語，反正得是英語流利的！唉，擔心都是多餘的，只是我現在確實不想融入這種集體罷了。我連表演的興趣都沒有。到了大城市，反正人那麼多，到時候再說吧。現在一直沒談過，虧了就是虧了，那可不要到婚後，自我膨脹了想尋找補償，再被外面的誘惑算計了。這種看着“鴛鴦織就欲雙飛”，自己卻“可憐未老頭先白”的感覺是實在的。真是"喚取紅巾翠袖"呢！

看看我，被困這麼多年，在小地方沒事可幹。先是6,7年學英語，這大概又要6,7年學俄語。且不說是不是真愛，確實無聊啊，演和不演沒啥區別。沒用武之地的時候抽象，問題在於周圍確實環境荒蕪，長期不在大城市，缺乏這種。要是到大城市，立刻就開始演了，開始拍馬屁了。不喜歡安靜的，平常不發聲的，沒有個性的。現在只能抽象了。每天不可能做16小時吧？況且我的目標是拿到入場券呢。就算每天干8小時，社交就那麼幾個，根本填不滿。剩下的時間，又不喜歡這些hillbilly，不用來俄語，用來幹啥呢？難道每天打遊戲8小時嗎？

一味“受苦受罪”，鼓吹受苦受罪的長輩們一代，現在在手機裡沉迷短劇，都已經年老色衰了，不中用了。（至於說苦難的意義，苦難沒有意義。苦難的意義在於，我還是努力逃了出來！儘管國內集體瘋狂）

正如朱自清寫道，“幹成許多大事，老境卻如此頹唐”，真是令人唏噓！幹成大事，老境頹唐！家中光景，不如往日！情慾之中，發之於外！家中碎屑，觸它(們)之怒！該你欠你，沒我無你！今兒它們來，明兒我再來，面對你的寶姐姐的時候，如此間錯開來著，既不至於太熱鬧，也不至於太冷清！如謝池春·殘寒銷盡，不見又思量，見了還依舊。為問頻相見，何似長相守!我們習慣了宏大敘事。真正把人搞崩潰的，是生活中那些看不到頭的繁雜的，瑣碎的屁事。有少部分人，就是順應國內教育的無腦的，落後的一套，沉浸於自我感動，成爲內捲佼佼者，逐漸的喪失自我，行屍走肉，青春暮氣。一想到那幾年在高中裏和在科大上學的時候，我有多痛苦的時候，那種，我出不去，又無法呼吸，又特別疲憊，考試又一直挫敗的感覺。但又覺得父母是好人，不覺得叛逆是個選項。考的好又怎麽樣啊，只有一個接一個的考試罷了。成為了社會的大蛀蟲。就像英子在城南舊事一樣，看見花兒落了，我也不再是小孩子!一瓢濁酒盡餘歡，今宵別夢寒。

若說沒奇緣，今生偏又遇見它(們)！沒錢的時候，或是真的倒大霉，生大病，遇到這種情況了，能靠得住的，不會拋棄你的，還是看似平庸，局限的父母啊！人生很多時候，不能僅僅用一種理論來解釋，不能僅僅歸因於一個人，一件事。往往不同人站在不同立場，每個劇本都有點道理，但是單獨拿出來說，在現實中都有點片面或虛無。

一個人缺什麽，而且感到痛苦了，它們(gender neutral, they/them)就對什麽有執念。我不缺錢，不缺智商底氣，不缺見識，闖蕩能力和語言能力，不缺執行力和自驅力。我缺乏安全感，歸屬感，和親密關係。有些別的東西我也缺，但並不計較，例如語文能力，比如對面子，對光環的執念，已經沒有了。

別人，也可以這樣看一看。它們(gender neutral)缺什麽？一方面，是真的在意的 - 其實就是說一個人在意而且缺乏的東西。是缺錢？那就會對錢特別敏感，不敢花。是覺得自己缺智商底氣？可能平時沒什麽底氣，平時喜歡裝之類的。是眼界不足，來到大城市的人？可能也有一些顧慮吧。是缺英語？是缺安全感？總之，精準把控一個人。或某些表現，如説，白左，不缺錢，不缺安全感，但是很可能因爲缺了某樣東西，心裏空的荒。反正缺少的這種自己非常在意的東西，往往是人小時候的印記啊。往往可以影響一輩子。

### 不同評價標準的不同 

清醒靈活，信息靈通。還有就是處理好人際關係。這比努力重要得多。後面的路還很長（暫時即使不特別努力，也要保住基本盤）。

美國的評價體系，明顯對我更加友善。國內的評價體系裏，我可是完蛋的。不光光是美國資源多，中國資源少這個問題。俄國的評價體系我還不知道。很多缺點，中文就會放大！在英語裡面，反而保護了我的缺點！不是我“不懂規矩”。其實，我非常守規矩的一個孩子。問題是，中文的潛規矩，根本就算不上規矩！總之，這種我還是來不了。不同評價標準，非常的不同！
