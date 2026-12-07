---
title: "Formosan Bear Initiative's BuddyBear Project, A Camera-Free Generative AI Companion for Older Adults Living Alone at CYCU's National Competition"
tags:
  - AI
  - BuddyBear
  - Competition
  - Elder Care
date: 2026-12-07 12:00:00
thumbnail: wenzao-tshirts-next-to-main-poster.webp
---

On December 4, 2026, my teammate Van Thi Nhu Thuy and I presented our project **BuddyBear** at the finals of the 2026 National Competition on Innovative Applications of Smart Computing and Quantum Information, held at Chung Yuan Christian University (CYCU) in Zhongli, Taoyuan. We competed as **Formosan Bear Initiative** in the AI track (concept track). We did not win an award, but it was a good experience. The university has since published a news report on the competition (`https://www.cycu.edu.tw/?p=44667`), and BuddyBear is mentioned in it.

<figure><img src="{% asset_path cycu-news-buddybear-presentation.webp %}" loading="lazy" decoding="async" /><figcaption>Thuy and me with our posters at the finals, in a screenshot from CYCU's news report</figcaption></figure>

## The competition

According to CYCU's report, this was the first national contest on these themes organised by its College of Smart Computing and Quantum Information. 96 shortlisted teams from across Taiwan came to the finals, which were held in the sub-hall on the second floor of the CYCU gymnasium. There were AI and quantum tracks, each with a hands-on and a concept category, and the work was judged on innovation, technical maturity and practical feasibility.

Our team travelled up from Kaohsiung. The report notes that we presented in English, and that BuddyBear is a bear-shaped AI companion device without a camera, designed for elder care.

## What BuddyBear is

BuddyBear is a design for a small, stationary, bear-shaped companion device for older adults who live alone. The question behind it is how technology can protect them from undetected emergencies and phone scams without taking away their privacy, autonomy and independence. Our argument is that this is possible if the device is voice-only, keeps its data on the device, and leaves control with the older adult. We drew on Amartya Sen's capability approach, which gives a test for protection that does not shrink freedom.
## The posters

The posters on the day were four posters that I made with Claude, under the name Formosan Bear Initiative. The first is the main academic poster. The other three are short single-page posters that each explain one part of the idea.

<figure><img src="{% asset_path buddybear-poster-1.webp %}" loading="lazy" decoding="async" /><figcaption>Poster 1: the main poster, "BuddyBear: A Camera-Free Generative AI Companion for Older Adults Living Alone", with the abstract, research questions, design principles, scenarios, limitations and references</figcaption></figure>

<figure><img src="{% asset_path buddybear-poster-2.webp %}" loading="lazy" decoding="async" /><figcaption>Poster 2: the two questions BuddyBear must answer. Can we protect without watching, and will older adults trust it?</figcaption></figure>

<figure><img src="{% asset_path buddybear-poster-3.webp %}" loading="lazy" decoding="async" /><figcaption>Poster 3: "The AI speaks. The older adult stays in control." The AI model speaks, an expert-reviewed advice collection advises, and a rule-based policy layer decides</figcaption></figure>

<figure><img src="{% asset_path buddybear-poster-4.webp %}" loading="lazy" decoding="async" /><figcaption>Poster 4: "Why choose BuddyBear?" The microphone has three explicit states: muted, idle and active</figcaption></figure>

### The ideas on the posters

The first idea is protection without watching. There is no camera. The device only listens, and raw audio is never stored.

The second is that the AI speaks but does not decide. A fixed, pre-written rule layer decides when to raise an alert. The AI only converses and adapts the wording of advice from an expert-reviewed collection based on official anti-fraud guidance, and it may not create new instructions about money or personal data. If a call is unclear, the fallback is to hang up, not transfer money, and call family or the anti-fraud line.

The third, which the posters call our most innovative idea, is an always-ready microphone that is made explicit and limited. The microphone is *muted* when a physical switch cuts the circuit. By default it is *idle*, and only a voice-activity detector and a keyword spotter run on a short buffer that is continuously overwritten. It becomes *active* only after the device's name, a help phrase or a scheduled check-in.

Two scenarios on the posters show how this works. Grandma Chen gets a call from a voice claiming to be her grandson, tells the bear, and is advised to hang up and call her son. Grandpa Lin lives alone, and when there is an official cold-snap advisory and he misses his morning check-in, the bear notifies his daughter or the local health service, because he had agreed to that.

The limitations are on the main poster too. The device only hears one room, recognising distress from tone may be less accurate for dialects and speech affected by illness, and running Taiwanese Hokkien recognition on small hardware is unproven. A later study would interview older adults, caregivers and community workers, build a prototype, and run a small home pilot with consent and ethics approval.

## The presentation and the judges' questions

Thuy and I presented on Friday morning, from 9 am to 12 noon, on the CYCU campus in Zhongli District, Taoyuan City. Thuy is my teammate from the Department of International Affairs at Wenzao University. By my own observation, most of the 96 teams were from universities in Taipei and New Taipei, and most were from electrical engineering and computer science programs. Our judges came from the School of Electrical Engineering.

<figure><img src="{% asset_path cycu-campus-main-gate.webp %}" loading="lazy" decoding="async" /><figcaption>The main gate of Chung Yuan Christian University</figcaption></figure>

<figure><img src="{% asset_path cycu-building-entrance.webp %}" loading="lazy" decoding="async" /><figcaption>The campus gym stadium building entrance, with the competition's registration desks and students lining up to check in</figcaption></figure>

<figure><img src="{% asset_path holding-rolled-posters-before-check-in.webp %}" loading="lazy" decoding="async" /><figcaption>Me holding our four posters in a roll, printed by a printing service the day before, ready to check in to the competition</figcaption></figure>

<figure><img src="{% asset_path cycu-competition-service-desk-sign.webp %}" loading="lazy" decoding="async" /><figcaption>The competition's reception desk area by the entrance</figcaption></figure>

<figure><img src="{% asset_path cycu-finals-hall-poster-stands.webp %}" loading="lazy" decoding="async" /><figcaption>The finals hall, with teams presenting at their poster stands to judges and visitors</figcaption></figure>

<figure><img src="{% asset_path wenzao-tshirts-next-to-main-poster.webp %}" loading="lazy" decoding="async" /><figcaption>Thuy (right, in the light blue shirt) and me (left), both in Wenzao University campus T-shirts, standing next to our main poster stand right in front of the main stage of the competition</figcaption></figure>

Their questions were detailed and excellent. They asked about the technical feasibility of the idea, including the possible technical specifications, which AI models we could use, and what our code base might be. They also asked how the system could be designed in terms of input and output, data structure and system architecture, and whether it should run connected to Wi-Fi or offline if we aim for privacy, transparency and autonomy.

## The result

We did not win an award. In my own view, our answers on feasibility were not strong enough to earn the points, and I think the teams that answered those questions best deserved to win. It was still good experience to present to several judges from an engineering school.

I am very proud of Thuy. She presented in English, with some Mandarin Chinese, and spoke confidently about our approach, the SDGs and the One Health perspective in front of judges with engineering backgrounds. It took courage, and she did it very well. She also caught a very early high-speed train to arrive on time.

It was also good to see that, from what I observed, many of the winning teams were female, even though by my own estimate only about 30% of the participants were women.

## Thanks to the scholarship

I am glad that Wenzao University's Tseng Wen-Yen Scholarship, which falls under Wenzao's extracurricular activities support, was willing to give Thuy and me a grant for our train tickets to take part in this national competition. I was glad that the scholarship existed and was ready for us to use. I personally think Thuy would not have made the trip without this special transportation support, and the competition would not have been such a great experience without the scholarship's financial help. I appreciate it very much.
