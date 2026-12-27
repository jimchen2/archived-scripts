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


Obviously I have to communicate in English/Russian if I am to start a family.


### 江南七怪，黃河四鬼的“三腳貓功夫“ 

彼時的這些競賽，什麽四大杯，業數，學而思，四校自招，其實就是江南七怪水準！吹的跟華山論劍一樣。好像你競賽獲獎了，進入什麽好學校了，就能成爲人上人，比武就能勝利了，最起碼也是幫派裏的核心人物了。你確實很聰明，同學們競賽水準遠超美國孩子，歐洲孩子，但是差得遠呢！其實主要就是無意義的內耗。即使你在競賽裏達到前1%或者0.1%，看起來風光無限，沒有一樣東西可以直接換成生活品質，賺錢，移民身份，和出路，而容錯率非常低。選拔只是手段，不是目的，這些光環其實沒什麽用！而且真實世界，不像武俠小說那樣。郭靖只花了2年就成了高手。你往往要奮鬥到30，40歲甚至更久，通過長期的努力，才能賺到很多錢。而像郭靖娶到富家千金的劇本，更是只能幻想一下了！

其實早在上初中的時候，這種不平衡感就有了。我去市北初級中學的時候，本能的反對高壓式教學，學校裏老師們的說教，和各種毫無意義的科目。只是當時我非常的順從，自己並沒有什麽叛逆，讓幹什麽，就幹什麽。我是一個非常聽話，自律，老實的孩子。然後當時有一種幻覺叫做「只要你撐住4年，你就能享樂了」。啊，真是氣死我了！小時候聽到那些毒鷄湯。當時其實我也不知道，只是老老實實的努力拼競賽。不過說實話，其實父母當時也是準備讓我出國讀書的。當我從新英格蘭的美國夏令營回到初中的時候，簡直就是回到了地獄！我還記得八年級在倫敦旅行的時候，我去了6次肯辛頓花園，每次都看著彼得潘，最後也不想回去上學！Holy Crap！美國的好社區比美國的普通人強，美國的普通人比上海人，活得爽得多。上海的普通人，又比內地人強很多。

高中進入國內高中，沒有直接去IB，一半也是我自己沒有主意。可以說是年紀小，被周圍人和疫情影響比較多，自己也一直在動搖。直到大一中期才開始堅定要出國，但當時仍是選擇穩定的折中方案。大一上完了，學習優秀，托福考到了109，GRE考到了verbal 157。表面上看光環很多，但是真的快受不了，合肥也很無聊，加上正好趕上封控，同學也說不到一起去，活得很憋屈。之前就一直在搞數學競賽，加上現在這種苦行僧一樣的日子，什麽時候熬到頭才能享受一下！數學競賽不能吃，學歷不能吃。反而是你沒崩潰，沒有早早走國際路綫，實際上過得很痛苦。已經非常缺乏正向回饋了。當時已經快要沒有動力了。當時就該轉學的，但中科大別的同學普遍出身很一般，包袱很重，這種轉學的想法是根本沒有的。後來大二上就面臨封控成績開始下滑，但還是申請到了伯克利的交換。然後就徹底崩潰了！

早期的光環和挫折，看起來大起大落，時而被命運眷顧，時而自己也會摔得很慘。時而此，時而彼，實際上多是海市蜃樓。我的挫敗感真的很強，只能自己一個人無能狂怒罷了！初中被騙了一次，是對方的錯。現在已經超過10年了！還要一眼看不到頭，在這裏待上好幾年。是個人，正常的直覺也會告訴你出問題了！不僅肉沒吃上，還挨了一輩子打。

畢業寄語，“在科大克服了不斷的挫折，我會繼續努力，希望以後生活中更多社交和樂趣，提高自己的溝通能力！”

### 老實人的荒誕與自我崩潰

老實人經常吃虧，缺乏油滑的算計，喜歡較真。不喜歡胡攪蠻纏，不善於應對。但同時老實人也可能經常受到別人幫助和信任。而自律，較真，性格軸在另一面又是本錢，決定了一個人認定一個目標就非常的固執，可以沉得下心長期堅持。

老實人的下場，總是很可氣又很荒誕可笑，每個階段總是吃虧。我估計我在阿肯色還是很難脫單了。ins加了一堆，微信加了一堆，認識了一堆人，白人，美籍的華人，剛出國的國內男博士之類，拉美人，還有一大堆教堂的人，每週積極一堆活動。沒找到什麼看對眼的。要麽是讀博的更苦逼的中國人，印度，孟加拉人，基本上都是男的。到現在都沒談過戀愛。全都為了以後能賺錢留在美國了。全都是為了減少現金流出了。好歹也有個人，有個家，男的有奔頭嗎。人在美國，看見周圍這些又不勤奮又不聰明的美國人，真的破防了！在這個巴山楚水淒涼地，可不是嗎！我之前只有過別人看著我破防羡慕我的份，每個階段都是！現在你們也趕緊看著我，羡慕羡慕一下吧！現實中得不到這種感覺，而且確實我不喜歡這種亂七八糟的宗教和喝酒農村文化。唉，真的憑什麼，自己親手把波士頓的錄取書扔掉了。還不是沒錢！吃盡了苦頭，連續困了10年，只能白手起家。因為人，已經被現實磨平了稜角了！天天看著大城市少爺公主們意淫！人低頭了，眼裡的光也算了！一是想經濟獨立一點，二是想保證留在美國。現在看看我，只能上抖音說俄語了！自己搭個“草台班子”，每個評論去收穫不少贊，最好多多收穫一波中亞粉絲，有些還能跟你私信呢，找找存在感和個人魅力呢！現在一直沒談過，虧了就是虧了，可不要到婚後，自我膨脹了想尋找補償，再被外面的誘惑算計了。這種看着“鴛鴦織就欲雙飛”，自己卻“可憐未老頭先白”的感覺是實在的。真是"喚取紅巾翠袖"呢！

看看我，被困這麼多年，在小地方沒事可幹。先是6,7年學英語，這大概又要6,7年學俄語。且不說是不是真愛，確實無聊啊，演和不演沒啥區別。沒用武之地的時候抽象，問題在於周圍確實環境荒蕪，長期不在大城市，缺乏這種。要是到大城市，立刻就開始演了，開始拍馬屁了。不喜歡安靜的，平常不發聲的，沒有個性的。現在只能抽象了。每天不可能做16小時吧？況且我的目標是拿到入場券呢。就算每天干8小時，社交就那麼幾個，根本填不滿。剩下的時間，又不喜歡這些hillbilly，不用來俄語，用來幹啥呢？難道每天打遊戲8小時嗎？

你在美國，不需要在初中，高中裏面透支精力。只不過我一開始的物質條件還算好，自以爲「我和美國中產出身差不多，我和去國際學校的孩子一樣」的幻覺，導致心裏更加不平衡了！總之，和美國的差距還是很大的。Even a normal middle-class American has a much happier life (a house, cars, kids, and suburban life) than people at the top in East Asia. 

還是劉姥姥的智慧，咱莊稼人，生來就是苦命的，年輕的時候只能打拼，不能風流！還是您佬老壽星今兒有福了，吃個食量大如牛！

### 長輩們一代的和解 

一味“受苦受罪”，鼓吹受苦受罪的長輩們一代，現在在手機裡沉迷短劇，都已經年老色衰了，不中用了。（至於說苦難的意義，苦難沒有意義。苦難的意義在於，我還是努力逃了出來！儘管國內集體瘋狂）

正如朱自清寫道，“幹成許多大事，老境卻如此頹唐”，真是令人唏噓！幹成大事，老境頹唐！家中光景，不如往日！情慾之中，發之於外！家中碎屑，觸它(們)之怒！該你欠你，沒我無你！今兒它們來，明兒我再來，面對你的寶姐姐的時候，如此間錯開來著，既不至於太熱鬧，也不至於太冷清！如謝池春·殘寒銷盡，不見又思量，見了還依舊。為問頻相見，何似長相守!我們習慣了宏大敘事。真正把人搞崩潰的，是生活中那些看不到頭的繁雜的，瑣碎的屁事。有少部分人，就是順應國內教育的無腦的，落後的一套，沉浸於自我感動，成爲內捲佼佼者，逐漸的喪失自我，行屍走肉，青春暮氣。一想到那幾年在高中裏和在科大上學的時候，我有多痛苦的時候，那種，我出不去，又無法呼吸，又特別疲憊，考試又一直挫敗的感覺。但又覺得父母是好人，不覺得叛逆是個選項。考的好又怎麽樣啊，只有一個接一個的考試罷了。成為了社會的大蛀蟲。就像英子在城南舊事一樣，看見花兒落了，我也不再是小孩子!一瓢濁酒盡餘歡，今宵別夢寒。

若說沒奇緣，今生偏又遇見它(們)！沒錢的時候，或是真的倒大霉，生大病，遇到這種情況了，能靠得住的，不會拋棄你的，還是看似平庸，局限的父母啊！人生很多時候，不能僅僅用一種理論來解釋，不能僅僅歸因與一個人，一件事。往往不同人站在不同立場，每個劇本都有點道理，但是單獨拿出來說，在現實中都有點片面或虛無。

### 人生的財富 

人生的財富，在於青少年時期無憂無慮的享樂，在於大學和研究生階段打基礎的學習，和大城市裡繁華的生活，在於壯年時期在社會立足，物質財富，和家庭，在於不惑之年的積累，成熟，和創業。失去了美好的青春，就是失去了一大筆財富，就是「窮」。勸君惜取少年時。你之所以覺得空虛，感覺沒有意義，是根本需求並沒有得到滿足，轉過來的情緒宣洩。青春裡沒有戀愛，沒有到海灘度過暑假，沒有無憂無慮的時間，這種損失，繼續貶低讀書，痛罵學歷沒有意義，不能補回來。你感受到不爽了，宇宙並不會給你“補回來”。而25歲後面的主要事情，就變成了賺錢，組建家庭和生孩子。沒有孩子和溫暖的家庭，也會失去一大筆財富的！

但是從另一面看來，每個人都會對自己沒有做出的選擇，對自己匱乏的事情，產生非常嚴重的需求的！就比如説，我對青春，對享樂啊，對國際學校啊，之類的，這種情感。人缺什麽，就想要什麽。而我對國內，也是確實經歷過怯魅的。不能只往上比較 - 適當的要看到自己想要的東西，其實要放過自己！總之，適當放過自己。反正我肯定是令人羡慕的精英！

同樣的，試圖用“讀書積累”，來緩解內心的空虛，也是徒勞的。讀書是手段，而不是目的。無窮無盡的讀書作為主要目標，作為衡量自己的標準，並沒有什麼意義了，只會變成掉書袋。

一個人缺什麽，而且感到痛苦了，它們(gender neutral, they/them)就對什麽有執念。我不缺錢，不缺智商底氣，不缺見識，闖蕩能力和語言能力，不缺執行力和自驅力。我缺乏安全感，歸屬感，和親密關係。有些別的東西我也缺，但並不計較，例如語文能力，比如對面子，對光環的執念，已經沒有了。

別人，也可以這樣看一看。它們(gender neutral)缺什麽？一方面，是真的在意的 - 其實就是說一個人在意而且缺乏的東西。是缺錢？那就會對錢特別敏感，不敢花。是覺得自己缺智商底氣？可能平時沒什麽底氣，平時喜歡裝之類的。是眼界不足，來到大城市的人？可能也有一些顧慮吧。是缺英語？是缺安全感？總之，精準把控一個人。或某些表現，如説，白左，不缺錢，不缺安全感，但是很可能因爲缺了某樣東西，心裏空的荒。反正缺少的這種自己非常在意的東西，往往是人小時候的印記啊。往往可以影響一輩子。

努力工作直到七十多八十多歲不退休，然後在暮年時期大徹大悟，修行佛門，從心所欲的“儒釋道”的合一的境界。

在暮年的時候，你才會悟出，正如《水龍吟·問春何苦匆匆》，世上功名，老來風味，春歸時候。李清照暮年的時候寫道，怕見夜間出去，不如向簾兒底下，聽人笑語。在元宵節的時候，看著別人熱鬧，這種欲說還休，怕被人看見自己兩鬢花白，只能在簾子外面看著年輕人嬉笑了。當你在僧廬下聽雨時，一切的悲歡離合已經過去，陪伴你的，只有點滴到天明的凄慘的冷雨。蔣捷這種意境，是我這個年齡段的，沒有經歷過人世間的滄桑的年輕人，所體會不到的。下了大雨，同行皆狼狽，自己唯獨不覺得。歸去，也無風雨也無晴。這就是人一生的意義。

### 心眼兒和人情世故 

I have no 心眼兒. 看懂了人情練達, 你算是看懂了中華文化的很大一部分 And basically my Chinese 閱讀理解 (the ability to understand and empathize) was always terrible. 有些人心眼特別多，精明算計，佔小便宜。溜須拍馬，奸詐油滑，宮廷內鬥。會耍心眼的小盆友，早就在之前換取了自己的利益了！You don't need to manipulate other people, but know your leverage and protect your interest. Never let anyone take the moral high ground. 

In books such as "Dream of the Red Chamber" - every sentence, every gesture, or where people sit - everything has 10 layers of meanings. I mean, literally, every single, nitty-gritty detail out there. 

A relationship cannot be completely separated from the difference in power and leverage. A relationship isn't fixed or unconditional - it can't withstand prolonged neglect or deception, and it can change over time.

### 錢的意義

如果錢不能讓你獲得享受，獲得自由，獲得一些特權（在花掉這些錢的過程中），獲得優越感，那賺錢也就毫無意義了，人就沒有動力了。錢的目的就是用來享受的，而不是用來囤積的。這一點，和長輩們一代完全不同！錢又不能吃。花開堪折直須折，莫待無花空折枝。

錢才是最重要的。沒有屬於你自己的錢，就是刀俎下的魚肉。目標很俗氣，美國綠卡，賺錢，個人享受，和好的zip code。

下次回國大概率是好幾年後了，要是賺了錢，必須要動用一波“鈔能力”，住五星級酒店，高鐵再也不坐經濟艙了。

### 不同評價標準的不同 

清醒靈活，信息靈通。還有就是處理好人際關係。這比努力重要得多。後面的路還很長（暫時即使不特別努力，也要保住基本盤）。

美國的評價體系，明顯對我更加友善。國內的評價體系裏，我可是完蛋的。不光光是美國資源多，中國資源少這個問題。俄國的評價體系我還不知道。很多缺點，中文就會放大！在英語裡面，反而保護了我的缺點！不是我“不懂規矩”。其實，我非常守規矩的一個孩子。問題是，中文的潛規矩，根本就算不上規矩！總之，這種我還是來不了。不同評價標準，非常的不同！

### 鄉愁

余光中先生説過，“鄉愁是一灣淺淺的海峽。”

不忍登高臨遠，望故鄉渺邈，歸思難收。十年前在中興路和中華新路上，背誦八聲甘州，看著秋雨思念的是波士頓的美好時光，面對初中的高壓競賽和常規課程，心裏充滿了苒苒物華休的感覺。而年去歲來，走了這麽多，更加感到，何事苦淹留？而這十年，怎禁得每年對著那秋天的暮雨，竟不知故鄉在何處，而又在哪裏能留下呢？

誰家秋院無風入？何處秋窗無雨聲？

江南遊子，欄桿拍遍，每每秋風颳起，心中自然有了蓴鱸之思，想起了江南水鄉，亭臺樓閣。想起了四川北路的小吃，俞涇浦的小路，外白渡橋的浪漫，當年徐浦大橋下前灘散步的荒涼，和金橋碧雲的林蔭路。正如《桂枝香》，念往昔，繁華競逐。卻爲了美國夢，不能像張季鷹一樣衣錦還鄉。只能在華人教堂和tokyo house裏面吃魚了！我好懷念上海的永和大王，真功夫，老娘舅，還有那些巴比饅頭包子的連鎖店！儘管六朝舊事已經遠去，等到“少小離家老大回”，從美國回去的時候，還是幾乎不會説上海話，恐怕一口河南話的鄉音還是忘不了吧！

### 中文的退化，可惡的簡化字，和國學

Ok, my Chinese is too rusty and my English is much better. I better stop writing in Chinese anymore. 明明是大陸過來的，中文已經說不利索了。這以後大概率家裡也是不會說中文了，肯定也是不會說中文爲主了。反正不喜歡簡化字！討厭的語文老師！垃圾語文老師，王八蛋老師，趕緊別煩我！中文就留著文言文和家人吧。大概率以後要麼說英語，要麼說俄語。唉，其實早就破釜沉舟了，退路都變成俄語了。

不寫不知道，一寫，中文嚇一跳。反正還是把中文輸入法刪掉吧。Without actually trying to write in Chinese, I didn't know how much my Chinese declined. And I struggle to even form a coherent sentence right now in modern Chinese. It's a mix of my early rote memorization of classical Chinese/Chinese textbooks, Internet slang from many years ago, and English sentence structures now. 以後寫中文，讓AI潤色一下吧。Anyway, let's uninstall the Chinese input method now. Even traditional Chinese is not going to save me.

但我還是我熱愛國學！還是國立臺大的，歐老師紅樓夢和文學史，劉老師宋詞，看過很多,非常的喜歡！以後也常可以看一看！還是在台灣，才是真正傳統文化的精髓，而不是糟糕的糟粕！台灣的國中和學測，也比大陸領先很多！而且台灣的滷肉飯，也是最好吃的！就連台灣新竹的科技，也非常讓人讚嘆！台灣的美國學校，和桃園的大園國際，都是非常好的學校，看到vlog真的羨慕不已！我的小學裏很多台灣人，我也會說台灣腔的普通話，但是在第二個小學，非常可惜，只待了一年！去墾丁的時候，雖然已經記憶模糊，但是真的很美麗！飯也很好吃！台灣也有一個”中科大“，叫“台中科大”，感覺真實非常好的一個地方，vlog氛圍也比大陸強很多！看看另一個中科大學生的一天，溫柔的同學們，鬆弛的生活，還是看它們(they/them)吃的，還是男女比例，唉呀，看着vlog就能明顯可以感覺到巨大的差距！而且說到底，中文還是一個comfort zone啊，但僅僅限於好的文化。很多事情，只能中文說，還是要寫一些中文的。其實中文不能說特別好，但遠遠沒有到徹底忘記的程度，只是故意討厭，就不修改了吧，尤其討厭簡化字和糟粕的教育體系。

