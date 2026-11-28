# The World Today, Saturday 28 November 2026 (v2)

[![make.fun badge](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128)
[![make.fun rank](https://make.fun/badge/news-image-20261128/sendycrypto67-lgtm/news-image-20261128-v2/rank.svg)](https://make.fun/bounty/news-image-20261128)
[![make.fun reward](https://make.fun/badge/news-image-20261128/sendycrypto67-lgtm/news-image-20261128-v2/reward.svg)](https://make.fun/bounty/news-image-20261128)

Sum up 28 November's world news in one image. Version 2 entry for the make.fun competition `news-image-20261128`. V1 of this broadsheet is submitted separately and sits at #176 of 2179 placed entries with a 98.0% judge win rate; this v2 is a genuinely new edition built to beat it, with a bright Macy's 100th parade hero, 8 new pictured cards and 40 briefs.

Repo: [sendycrypto67-lgtm/news-image-20261128-v2](https://github.com/sendycrypto67-lgtm/news-image-20261128-v2)

Referral: https://make.fun/r/y8skhesk

## The image

A multi-story broadsheet, 50 stories from 36 regions, all verified against reports from Reuters, BBC, AP and Sportradar on 28 and 29 November 2026:

- Hero panel: the 100th Macy's Thanksgiving Day parade in New York, bright daylight, three giant balloons, marching band and a "100" float.
- Lead story: Myanmar military jets strike a village school in Magway Region. At least 30 killed, including an infant and schoolchildren. A wedding venue was hit too.
- Albania: student-led anti-government march turns violent on Independence Day in Tirana.
- Spain: Carlos Alcaraz seals a 2-0 Davis Cup semi-final win over Great Britain. Spain face Italy in the final on Sunday.
- England: Brentford thrash Manchester United 4-0 at Old Trafford, Mauricio Pochettino's first Premier League game in charge.
- Greece: coast guard rescues 41 migrants off Gavdos, 2 dead, about 1,000 more brought ashore from boats off Crete.
- France: 44,500 march across the country over living costs and rights, 12,500 in Paris, 7 police hurt in Biarritz.
- Iran: the rial falls to a record low near 3 million per US dollar as sanctions and a blockade bite.
- Qatar: George Russell takes pole for the Qatar Grand Prix, Mercedes lock out the front row ahead of Kimi Antonelli.
- Uganda: an experimental Ebola vaccine trial begins.
- Also today (40 briefs, every one dated 27 or 28 Nov right on the brief): Russia says 400 drones were aimed at Moscow, Indiana's United Fidelity Bank seized Friday 27 Nov at a cost of $1.83bn, Taiwan votes with 33 jets sent, Spain votes Sunday with the PP leading, two MSF staff killed in Gaza late Friday 27 Nov, Houthis claim a Riyadh airport attack and an Aramco refinery target, Netanyahu's unity bid to Eisenkot, eight nations press the Palestinian Authority to vote, UN rapporteur Albanese lands in Mexico, a Niger attack kills 13 guards, Kuwait summons Iran's envoy, Brazil rebuffs Macron on meat, Chinese stocks rally, the Alaska beer seaplane case, AI helps Black Friday buyers, Leeds 3-0 Coventry, Ipswich 2-2 Villa, All Blacks beat England 26-8, New Zealand 330/8 against India with a Blundell century, Dallas erase 21 to beat Phoenix, boxer Alfredo Escalera dies aged 74, Quebec's symbols ban upheld, Google halted at a Belgium site, Wall Street's best week in a year (27 Nov), Germany's budget passed, Trump calls GDP data fake, OpenAI sues Apple back, Victoria flips to the coalition, SpaceX wins a 1m satellite nod, WHO keeps the Congo Ebola emergency, UN warns of famine in Sudan, Kunar blast kills 10 at a school, floods hit Peru and Ecuador, a Peru helicopter crash kills 8, Kenya's cult chief found guilty, Zapatistas start a Tour for Life, Kamchatka quake 6.7, planes clip wings at Reagan airport, 14 dead on a Canary boat. The footer lists the stories deliberately left out as other days' news: Strobe Talbott dies (26 Nov), George Whitesides dies (26 Nov), William Nordhaus dies (30 Oct), Nottingham Forest beat Chelsea (27 Nov), Italy reach the Davis Cup final (27 Nov).
- Plus a world map with 16 labelled places in boxed labels with real leader lines, a UTC timeline and a date check.

The pictures are drawn illustrations, labelled as such in the image, not photographs of the events. The broadsheet was composed with PIL; the build script is in `../work/build_broadsheet_v2.py`.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Writes `out/entry.png`, a 1024 by 1024 image, 340,242 bytes. Node 22, standard library only, no network. Two runs produce byte-identical output (md5 1daf829889c8ae8cde222c526a450b83).

## License

MIT, see LICENSE.
