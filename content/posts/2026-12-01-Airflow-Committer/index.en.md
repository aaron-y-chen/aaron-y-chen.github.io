---
title: "From Zero to Apache Airflow Committer"
date: "2026-12-01T18:00:00-08:00"
draft: false
featuredImage: "airflow_cover.png"
---

# How It Started

Last year, I was all alone in the States and pretty lonely. My biggest source of joy was reading the goofy posts in 源來適你 (OpenSource4You) and snickering to myself. But the more I read, the more an idea started to sprout in my head: doing open source seemed really cool and fun. So I picked Airflow and set off on my journey.

Like everyone else, I started by reading the contributor docs. Whenever I spotted a typo or an outdated link, I fixed it along the way, and those became my first few PRs. After that, I moved on to the Providers I was more familiar with, doing simple bug fixes or adding small features. Then I started digging through issues opened by community veterans for topics that interested me, leveling up my skills while also getting a bit of face time with the big names.

One time, I worked on an issue opened by the legendary Jarek, and that PR was lucky enough to be selected as PR of the Month this January. I was over the moon. Not only was my contribution recognized, but it also felt like something I built might actually help more people around the world. But the introverted me still didn't know how the Airflow community worked. I hadn't even joined the dev list yet, so I missed the chance to interact with everyone and share at the Airflow Monthly Town Hall. Little did I know that a hardcore extrovert on the other side of the Pacific had already set their sights on me (?)

# Joining 源來適你 (OpenSource4You)

I think it was around February or March this year? Jason found me on the official Airflow Slack (yes, I had finally joined) and invited me to the 源來適你 Airflow community. I felt so much warmth from the folks there. The thing I looked forward to most every morning was checking whether anyone had replied to the random posts I left the night before. I also learned a ton from this community. Everyone works on different areas, which gave me a much deeper understanding of Airflow.

Inspired by everyone, I started interacting more and more with people from all over the world in the official Airflow community. Jarek is such a sweetheart: many of my early PRs were reviewed by Jarek, who never held back on praise. Of course, watching Jarek go to war with Ash on the dev list is a whole other story. Shahar, another total sweetheart, encouraged me over the summer to engage with the community in more ways, and often answered my questions.

Later, another one of my PRs was selected as PR of the Month. That one was Spark Durable Execution, which unexpectedly ended up under the umbrella of AIP-103, and it was my first time collaborating with engineers from Astronomer. My PR came in second in the vote, because first place went to Jason, and it was totally well-deserved. We were both invited to share at that month's Airflow Monthly Town Hall, and it felt like a Taiwan Night. I was super nervous about presenting, but figured it would be fine with Jason up there with me. Of course, that night Jason sent a pre-recorded video and went to bed, leaving me to face it all alone, but that's another story lol

There was also a PR involving the complex logic where Timetables and Assets intertwine that took ten months to get accepted, matching my all-time record. It touched airflow-core, so even though I checked it over and over, I still worried about whether it would cause performance issues or whether I had missed something. Thankfully, @Wei Lee helped push it forward and pointed out some cases I hadn't thought of. And @Tzu-ping Chung, the legend who designed the Timetable architecture, pointed out the parts that didn't quite fit the architecture and sent me back to refactor. Sure enough, after the changes the code felt clean and fresh, and readability went way up. It showed me the power of the community: a broader perspective makes a PR better, and I get to learn along the way.

# Looking Back

I'm truly honored to have been made a Committer, and I'm really grateful for everyone's recognition and help. While contributing to Airflow, I've met so many amazing people, from Taiwan and around the world, which inevitably makes me wonder: why me? It feels like my responsibilities just got heavier, but I'm also looking forward to continuing to learn and keep moving forward in this ever-changing world.

Finally, I want to thank Chia-Ping Tsai (@蔡嘉平) for founding this community. Even though geography keeps me from joining in person, it has truly been a home for my soul. I also want to thank the folks in the Taiwan Airflow community: @Zhe-You(Jason) Liu, @Wei Lee, @Henry Chen, @Andrew Chang, @邱冠銘, @楊博安, @Xch1, @Tzu-ping Chung, and everyone else I accidentally left out. Thanks for all the discussions. You are all my comrades-in-arms.

Thank you all, Taiwan Number One!
