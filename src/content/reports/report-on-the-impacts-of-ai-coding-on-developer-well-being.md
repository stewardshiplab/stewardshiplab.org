---
authors: ['miranda']
category: 'maintainer-well-being'
title: "Report on the Impacts of AI Coding on Developer Well-Being"
date: "2026-12-30"
description: "An analysis of nearly 1,000 developers' thoughts and feelings on how AI coding is affecting their mental health and well-being."
featured: true
featuredOnHomepage: true
hidden: true
useToc: true
---

<h2 id="introduction" class="visually-hidden">Introduction</h2>

This report is a summary of developers’ testimony on the impact of AI coding on their mental well-being, and what needs to be done differently to protect it.

More and more developers are using AI in their work. A recent survey by [Devographics (2026)](https://state-of-devs-2026.onrender.com/en-US/ai/) found 65% of developers used AI to write upwards of half of their code. 10% used AI to write all of it.

This represents a huge transformation of working practices, with equally huge implications for developer well-being. And amidst excitement about AI’s capabilities, [many](https://news.ycombinator.com/item?id=50808749) [developers](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/) [are](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine) [reporting](https://43081j.com/2026/08/humanity-in-open-source) decreases in job satisfaction, and increases in stress, anxiety, fatigue and burnout.

We cannot afford to ignore their testimony. Doing so puts developers at risk of enduring psychological harm. It undermines software teams and companies that rely on developers having the capacity to do good work in order to function. It increases the risk of unsafe and unreliable code making it into our digital infrastructure.

Concerned with the impact of AI coding on developer well-being, Scott Tolinski, co-host of popular web development podcast Syntax, ran an online survey on mental health and AI coding. This comprised scale questions on topics ranging from prompt addiction to impact on sleep. At the end of the survey was a free text box, simply labelled *'other thoughts (optional)'*.

Of the 3,593 developers that responded, 998 chose to leave their thoughts on AI coding and mental health, despite having no obligation to do so. AI coding is changing the nature of development work, and developers want to talk about it: the good, the bad, and the ugly.

For this report, I read and analysed every response, identifying seven areas in which AI coding is having an impact on developer well-being. In the results section, I discuss these areas in detail, alongside quotes from respondents and insights from occupational psychology and research on developer communities. The seven areas are as follows:

1. *[Feeling the pressure](#1-feeling-the-pressure):* the rise of AI coding has been accompanied by pressure to be more and more productive, putting developers at risk of stress and burnout
2. *[The changing nature of work](#2-the-changing-nature-of-work):* developers are spending less time writing code, and more time reviewing AI-generated code, which make work more fatiguing and less rewarding
3. *[The changing nature of free time](#3-the-changing-nature-of-free-time):* the feeling of possibility AI creates is leading developers to reframe free time as wasted time, making it hard to switch off
4. *[Identity, meaning and value](#4-identity-meaning-and-value):* developers’ identity is under threat; many fear losing their craft, their profession and their value to others
5. *[Working with less friction](#5-working-with-less-friction):* AI removes some of the friction associated with programming, with both positive and negative impacts on motivation and learning
6. *[Attention and focus](#6-attention-and-focus):* AI coding taxes developers’ attention and focus in new ways, creating a risk of ‘prompt addiction’ and ‘AI brainfry’
7. *[Instability and insecurity](#7-instability-and-insecurity):* the rise of AI coding has left developers feeling insecure about the job market, token prices, whether their bosses have lost sight of what is realistically achievable with AI, whether anyone understands their codebases anymore, and where their profession and society are headed

In the discussion section, I identify three pathways through which negative well-being impacts occurred: the interaction between AI and tech industry culture, the interaction between AI and the human mind, and the impact of AI on identity. I recommend strategies for reducing the negative impacts of AI coding in each of these areas.

<div class="alert">
   <h3>Acknowledgements</h3>

   <p>
      Many thanks to
      <a href="https://tolin.ski/" target="_blank">Scott Tolinski</a> of
      <a href="https://www.youtube.com/@syntaxfm" target="_blank">Syntax</a>,
      who created the survey and collected the data used in this research for his video on
      <a href="https://www.youtube.com/watch?v=iPUn1Fnfn0k" target="_blank">AI coding and burnout</a>.
      Without access to this data and the insightful conversation we had, this research would not have been possible. I
      would also like to thank
      <a href="https://fastwonder.com/" target="_blank">Dawn Foster</a> and
      <a href="https://mikemcquaid.com/" target="_blank">Mike McQuaid</a>
      for their editorial feedback, and
      <a href="https://vlad.website" target="_blank">Vlad Miricioiu</a>,
      who not only helped edit and prepare the report for publication, but also supported me tirelessly throughout
      writing it so I did not burn myself out in the process.
      This research was funded by
      <a href="https://sentry.io/welcome/" target="_blank">Sentry</a>
      as part of their
      <a href="https://opensourcepledge.com/" target="_blank">Open Source Pledge</a>
      initiative, to whom I am deeply grateful.
   </p>
</div>

---

## Methodology

### Data

The data analysed in this report come from a survey promoted to people working in software development through Syntax and Scott Tolinski’s social media channels between the 31st July and the 28th August 2026\. While demographic information was not explicitly sought, some can be inferred. Syntax has a broad reach; at the time of the survey, their YouTube channel had half a million subscribers. They are US-based, web development-focussed, and their content is published in English. As such, survey respondents are likely to comprise mostly web developers working in the US and Western Europe. Respondents that volunteered information regarding their roles included junior developers, senior developers, engineers, designers, managers and leaders.

### Analysis

Responses were analysed using the framework method of thematic analysis. This entails first reading each response closely and sorting them according to the topics they describe, then analysing the responses in each topic area to look for underlying themes that characterise respondents' experiences. For an accessible, in-depth introduction to the framework method, see [Smith and Firth (2011)](https://link-gale-com.eux.idm.oclc.org/apps/doc/A248263371/AONE?u=googlescholar&sid=bookmark-AONE&xid=1079a3ca).

This report discusses the main underlying themes identified in developers' responses using the framework method, giving examples from the dataset for each. At various points throughout the report you can click 'more quotes' to see a few additional responses pertaining to the same theme. Additional quotes are illustrative rather than exhaustive; they do not represent every single response belonging to that theme.

The analysis was conducted by Miranda Heath, a qualitative social science researcher with expertise in the field of mental health among software developers. The findings were presented and discussed at two developer community meetings to provide feedback on whether they fairly represented developers’ experiences and were not overly influenced by the preconceptions and assumptions of the researcher. Multiple community members remarked on how thoroughly they felt the research covered the range of experiences they have had following the rise of AI coding, and none raised any concerns.

AI was not used in any stage of the creation of this report.

---

## 1. Feeling the Pressure

Developers are feeling increased pressure, both to *use AI* at work, and to be *more productive* simply because AI assistance is available. This is fuelling stress, fatigue and anxiety.

### Pressure to use AI

Many respondents reported *explicit pressure* from management to use AI in their workflows, backed-up by measures like AI usage quotas and leaderboards.

> *‘I try heavily to avoid AI usage, but I am pressured daily to use it as part of every aspect of my job by peers and supervisors, and my company just rolled out a usage leaderboard, which has made things particularly acute.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘My company is forcing me to use AI, I don't want to use it
      because it's making me a worse engineer - I no longer have any
      pride in what I build.’
   </blockquote>
   <blockquote>
      ‘I base my work on usage metrics, feeling the need to use AI
      when my usage is behind the current weekly window, and dreading
      having to pause if I go over.’
   </blockquote>
   <blockquote>
      ‘Pressure at work is increasing drastically because of
      executives mandating different ways of working for engineers,
      which is causing my stress and mental health to worsen.’
   </blockquote>
   <blockquote>
      ‘The pressure from my employer and clients to use AI to get the
      supposed productivity gains has increased to a point where I
      don't want to wake up and stay in bed all day.’
   </blockquote>
   <blockquote>
      ‘Pressure at work from leadership is still sooooo high though.
      My company is going “AI first” which means the goal is for AI to
      take the first pass on all tasks first and then you clean up the
      slop. And I fear that my healthy attitude towards AI is actually
      a negative on my own career in the eyes of my company. We need
      more conversations about healthy boundaries and how hard
      engineers are being pushed because of AI.’
   </blockquote>
</details>

They also commonly felt *implicit pressure* to use AI — like they had little to no choice but to use AI, even without anyone explicitly telling them to do so. This was due to production speed and quantity expectations being unachievable *without* AI, peer pressure resulting from colleagues’ use of AI, and anxiety about being laid off for failing to keep up.

> *'It sucks. I miss coding. My leadership has not explicitly said that we have to use AI tools to write code, but everyone is doing it and you don't want to be producing less than others. I don't want to review AI slop by colleagues anymore. I don't want to work in tech anymore.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘My management knows I use AI and seems to expect more from me
      because of it. I've even had other employees' problems passed to
      me by them with comments like, “Just ask your AI, we have a
      deadline to meet.” I personally pay for the AI tools I use, so
      that adds more stress there too.’
   </blockquote>
   <blockquote>
      ‘I hate relying on AI so much, but I'm basically forced to use
      it or else I won't produce as much (or as quickly) at my day
      job. The company has done a couple layoff rounds this year, so I
      can't slow down without risking my employment.’
   </blockquote>
   <blockquote>
      ‘AI, which is mandatory to use for me as I'd otherwise fall into
      the “low performer” category, took away what made my job
      enjoyable in the first place. I get more done, even produce less
      bugs, but my job turned from “problem solving” to “relaying
      instructions.”'.
   </blockquote>
   <blockquote>
      ‘I'm extremely conflicted on using AI morally but I cannot
      dispute the productivity gains, and it's for the sake of my
      career that I continue using it. Admittedly it has been a lot of
      fun in ways I didn't expect, but it's been an internal dilemma.
      I still code by hand in side projects that I have no intent of
      making money on because it's always been a fun hobby, but for
      anything making money, you pretty much have to use AI.’
   </blockquote>
   <blockquote>
      ‘I think the most frustrating emotional aspect is that I feel
      immense peer pressure to use them, truly more than anything else
      in my entire life, even if they are not very good.’
   </blockquote>
   <blockquote>
      ‘I think I feel more anxious and overwhelmed. I feel like I
      can't keep up with everything and that I'm falling behind most
      folks who can run multiple agents simultaneously. I struggle
      with chronic depression and I feel like it's gotten worse since
      AI.’
   </blockquote>
</details>

The **fear of missing out** or being left behind also left developers feeling *pressure to stay at the frontier* of developments in AI coding. Given the rapid pace at which the field changes, this was seen to be especially challenging, leading to exhaustion and anxiety and feelings of overwhelm.

> *'AI fatigue is real, I have been in the field for more than 25 years. And ever since AI became a big part of the industry, I've felt like I'm constantly trying to catch up.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel like there's pressure now to be using AI in innovative
      ways vs previous years where I'd just adapt my workflow to what
      actually seemed helpful. (i.e. years ago, I'd start using a tool
      if i wanted to. Now I'm supposed to invent the future).’
   </blockquote>
   <blockquote>
      ‘Sometimes I just want everything to stop, but I don't want to
      fall behind. It's just constant updates everyday. Everyday
      something is happening and you don't want to miss anything out.’
   </blockquote>
   <blockquote>
      ‘Constantly overwhelmed by new things and FOMO when colleagues
      are already onto the next thing.’
   </blockquote>
   <blockquote>
      ‘So dang hard to keep up anxiety kicks in when something new and
      shiny and more powerful enters the chat.’
   </blockquote>
   <blockquote>
      ‘I feel like I have the opportunity of a lifetime in front of
      me, but I'm failing to see it. Daily.’
   </blockquote>
   <blockquote>
      ‘The hardest thing is just the rate of change. It feels like
      every time I get a grip on new patterns that are sane,
      everything changes again. If we could have a quiet year with
      only what we have now (even if only the models didn't change) it
      seems like we/I could develop some wisdom around how to use the
      tools in healthy, productive, human ways.’
   </blockquote>
   <blockquote>
      ‘My sleep changes are due to constant tracking of whats going on
      within the AI development community: what new tools and new
      techniques to try in order to stay ahead. In many ways its made
      my consumption of social media: x.com and YouTube worse than it
      was. First thing I check in the morning. Last thing I check at
      night whilst I kick my agent off.’
   </blockquote>
   <blockquote>
      ‘Trying to keep up with every new tool or way of working has
      been the biggest psychological challenge with all of this.’
   </blockquote>
   <blockquote>
      ‘Consuming AI content on Twitter or YouTube makes you feel like
      you're behind and need to do more. Consciously or
      subconsciously, it pushes you to always work harder without
      breaks, which I guess results in burnout.’
   </blockquote>
</details>

Respondents who did not feel pressure to use AI at work tended to describe it more positively than those that did. The *freedom to explore* whether, how and how much to integrate AI into their workflows allowed them to identify ways of using AI that were exciting and useful to them, rather than fatiguing. This tracks with psychological research, which has long identified **agency** and **autonomy** as important factors in preventing stress and burnout at work ([Karasek, 1979](https://www-jstor-org.eux.idm.oclc.org/stable/2392498), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *'I work at a company and on a team that values quality contributions. Good handwritten code is 100% preferred over fast slop. That means I can use AI as a TOOL for research, troubleshooting, or tedious tasks instead of as the only way to move at the required speed. I'm fortunate in that way. ... For those that get pressured at work, it's gotta be the complete opposite experience.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Don't have access to any agentic tools at work yet so there is
      no pressure (yet). I feel that if my livelihood was tied to
      using AI to churn out features then my anxiety would be higher.
      I'm just having fun atm.’
   </blockquote>
   <blockquote>
      ‘I've particularly noticed how disenfranchised I feel at work
      now compared to hobby side-project. Bring able to explore and
      learn interesting combinations of tech is a lot of fun on my
      own, but having managers and designers adding slop to by day-to-day
      code makes me care very little about my own contribution to
      products.’
   </blockquote>
   <blockquote>
      ‘I'm luckily in the position that I'm programming AI-powered
      just for fun and not have any pressure to produce valuable
      software for the masses except for myself.’
   </blockquote>
   <blockquote>
      ‘It's less about the AI directly for me, and more about the
      impact it has on the expectations of my employer. I currently
      feel that I could use AI just as much, in a purely personal
      capacity, and be happier and better adjusted than I am when
      using it as much as I am as an employee of a company.’
   </blockquote>
   <blockquote>
      ‘I feel like I have no choice in this matter, that there is no
      path to going back to the way things were.’
   </blockquote>
   <blockquote>
      ‘I mostly enjoy the new workflows we now have, but that might be
      because I'm self-employed.’
   </blockquote>
</details>

### In the Grip of Productivity Culture

In economic terms, productivity refers to the ratio of goods or services produced to resources (time, people, money etc.) required to produce them. Developers’ responses painted a picture of an industry gripped by ‘**productivity culture**’, a culture fixated on increasing the volume of output (code, PRs, features etc.) an individual can produce in a given period of time.

Productivity, and whether or not AI had made them more productive, was one of the topics respondents talked about the most. Many described being able to *do more in the time available* with AI, moving forward with projects and ideas they previously could not make time for. This was one way in which AI could be a source of joy and renewed excitement in programming.

> *‘I'm 20 years into my career as a software engineer. I can make all of the changes that I never had time for before. There's a lot of joy in having a breadth of impact.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘It's tempting to do more but the realisation that I'm already 2-3
      times as productive tempers that temptation.’
   </blockquote>
   <blockquote>
      ‘I feel like my coding can keep up with my brain. I'm no longer
      limited by my input/development speed. I'm learning how to do
      things that took weeks or months to figure out previously via
      web searches and forums. But I do feel pressure to continue to
      build more.’
   </blockquote>
   <blockquote>
      ‘It continues to be a mixed bag. I have truly increased my
      productivity for both work and OSS, especially in cranking out
      larger meatier features or generating architectural explainers
      for a given part of a system. Just in the last couple weeks I've
      been able to push forward on large-scale ideas I'd been kicking
      around for months or years, and honestly would never have gotten
      to by hand.’
   </blockquote>
   <blockquote>
      ‘I feel both exhausted and happier. I have learned so much. I'm
      not a dev, but in a matter of weeks I've learn about Git,
      GitHub, node, react, squad, design engineering and so much
      more. I'm not becoming an expert of course but feel so empowered
      that it's worth the few hours of sleep I lost. This give me so
      much tools to realize visions of product, tools, news uses or
      even the way I see the future!’
   </blockquote>
   <blockquote>
      ‘AI has made me more productive and more ambitious, but it's
      also made me more aware of the importance of good guardrails.
      I'm intentionally earning trust in my workflows instead of
      handing everything over at once.’
   </blockquote>
   <blockquote>
      ‘I've seen impact on my sleep and had a burnout during initial
      exploration in Nov-Feb. But things are under control, I'm not
      getting a kick off slot machine anymore, it's just a tool now.
      I'm very productive with it, not 10x on everything's closer to
      30-50% more, but I still read the code, still review things,
      still code interfaces and sensitive parts by hand...’
   </blockquote>
</details>

However, many saw their AI-enabled productivity gains as a double-edged sword, allowing them to produce more, but at the cost of feeling more tired and enjoying work less.

> *‘I think the fast pace of building took the joy of craftsmanship out of my activities. I don't feel I resent it because it allows me to build things I wouldn't have in the past. But I don't enjoy building as much as I used to.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I get more done, even produce less bugs, but my job turned from
      problem solving to relaying instructions.’
   </blockquote>
   <blockquote>
      ‘AI made my business more profitable but I don't enjoy the work.
      less deep, more scattered, more reactive to bugs and issues
      instead of shipping quality to start with. competition and speed
      pressure is real in my vertical.’
   </blockquote>
   <blockquote>
      ‘It's a love hate relationship. I can actively feel myself
      getting worse at the actual coding and code review. But on the
      flip side, I'm enjoying seeing results faster, getting better at
      problem solving (in a different way), and shipping features and
      updates at 10x speeds. It's a vicious cycle.’
   </blockquote>
   <blockquote>
      ‘The goal is getting to a destination. Before AI we would just
      walk there. AI comes along, and its the shittiest car, with
      trash inside, stains, and spills. It leaks oil, spews fumes and
      is bad for the environment. No matter how terrible it is for us,
      and the environment, it is still faster than walking.’
   </blockquote>
   <blockquote>
      ‘Flow state has vanished. Productivity has skyrocketed. Burnout
      probability, skyrocketed.’
   </blockquote>
   <blockquote>
      ‘I feel(!) like I'm more productive but have never felt so
      tired.’
   </blockquote>
   <blockquote>
      ‘I miss the precision and clarity of coding by hand. But I do
      not miss the relatively abysmal productivity. I hope we find a
      way to have the best of both worlds.’
   </blockquote>
   <blockquote>
      ‘Using coding agents is both exhilarating and exhausting; I'm a
      very hands-on technical manager whose team was decimated by
      layoffs at the beginning of the year. Using AI has helped me to
      do more with less, which is great, but it still comes at the
      cost of long hours and less socialization with my remaining team
      and colleagues. Without AI, there's simply no way I could keep
      up with the breadth and depth of the work my team covers, let
      alone have opportunities to experiment and make improvements
      that I've never had time to address. I've had to limit my time
      on personal projects to stop myself from falling into these same
      patterns outside of work. While I continue to be excited about
      the new superpowers we possess, AI feels more and more all
      consuming.’
   </blockquote>
</details>

Others felt apparent productivity gains with AI were somewhat illusory, offset by problems further down the line. For example, some described how, the more heavily AI is used in production, the less familiar developers are with the codebase. As a result, it takes longer to spot, diagnose and fix bugs and to  make critical decisions.

> *‘With AI involved in every corner of production, it's hard to keep track of what was done by who and how. You end up estranged from “your own work” if you are not careful. That lack of intimacy with the codebase can add real delays when you need to make critical decisions because you'd have to catch yourself up. A lot of people might then ask AI to help catch them up, and once again, you'd only think you know, not gained any real intimacy with the code, and end up in the same boat later. Instant temporary solution at best.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Am I creating more? Or am I just thrashing more? Can I provide
      evidence? Are PRs progress or just technical debt to be excised
      later?’
   </blockquote>
   <blockquote>
      ‘AI feels genuinely useful, but how useful depends heavily on
      the task at hand. When working on a web dev side project, a
      domain I know really well, I can fly through things and get a
      lot done, catching mistakes or bad decisions easily along the
      way. At work where I'm having to step into backend spring boot
      development due to lack of manpower it's also useful, but
      because I know the domain much less I find that I don't always
      catch it making bad decisions.’
   </blockquote>
   <blockquote>
      ‘The quality of my output diminished significantly since I was
      forced to use “AI” for everything. Getting to 80 or 90% became
      super easy, but getting to 99% became almost impossible (for me,
      at least). I end every workday completely drained with 0 energy
      left for friends & family. For completeness, I've been using
      coding agents for more than 2 years now, and I have a tad under
      20 years of development experience in total. Also, I believe
      this will be an awesome tool, once hype dies down and
      expectations adjust. Until then, this feels like a death march.’
   </blockquote>
   <blockquote>
      ‘Been finding it's not saving time across the team, there's been
      a lot more back and forth because other devs have gotten lazier
      and just rely on what their agent says resulting in QA sending
      tasks back as needs work. Overall it's broken even budget-time
      wise and in some cases taken longer, even much longer in a few.’
   </blockquote>
   <blockquote>
      ‘The measurable outcomes of the effort and time and thought I'm
      putting in show mixed success. In some cases I build something
      that is really helpful, but in other cases I explore and learn
      deeply while producing very little that I would actually put
      into production. It is like overthinking on steroids, because
      the barrier to doing that is so low now.’
   </blockquote>
   <blockquote>
      ‘With coding agents available, there is push to do more and
      faster. AI gets things done faster but people are ignoring the
      later stages of proper review for correctness etc. AI tends to
      write lot of slop which makes reading it hard. Have seen a lot
      of times that only a subset of the code written by AI would have
      been sufficient. De-slopping is a real challenge.’
   </blockquote>
</details>

This left some developers feeling like their work is ineffectual. This has implications for developer well-being: *feeling ineffective or incompetent* at work can contribute to burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *‘It's just not quite the same anymore. A different kind of grind that's relentless. You build more yet somehow feel like you're getting less done.’*

### Pressure to be Productive

As well as feeling the pressure to use AI, developers also reported being under increased pressure to produce more, at greater speeds, simply because AI is available to help them do so. This raises the possibility that productivity gains associated with AI are not merely to do with the technology itself, but also with *how much harder management expects developers to work* in the post-AI world.

> *'...my job is certainly significantly more stressful than it was before. I am able to get things done faster, but the baseline expectation is so much higher now that it just means I'm so much more busy now than I was initially and I think the quality of the code I'm shipping is lower due to not being able to review code sufficiently.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...I feel I should be producing more because the perception of
      those around me is that AI makes it possible, even though it
      does not (or not to the perceived degree). I feel a lot of
      anxiety about it, and I think most of my coworkers feel the same
      anxiety but don't feel free to speak about it.’
   </blockquote>
   <blockquote>
      ‘There's an immense pressure to ship at my company. Previously
      it was OK. You could go an entire week with one or two major
      tasks completed. Now they expect a major ship EVERY DAY. And are
      actively punishing people whose productivity didn't rise.’
   </blockquote>
   <blockquote>
      ‘There's way more anxiety about not being fast/productive
      enough. Writing code by hand feels like taking a break (as in
      “stealing company time”), and actual breaks feel borderline
      illegal.’
   </blockquote>
   <blockquote>
      ‘I think the pressure from non tech team members has become
      outrageous. They read the loudest posts on Twitter and think
      everyone with a pulse can now deliver scalable solutions at
      light speed.’
   </blockquote>
   <blockquote>
      ‘Companies are crushing devs making us to produce more and read
      less.’
   </blockquote>
   <blockquote>
      ‘My management knows I use AI and seems to expect more from me
      because of it. I've even had other employees' problems passed to
      me by them with comments like, “Just ask your AI, we have a
      deadline to meet.” I personally pay for the AI tools I use, so
      that adds more stress there too.’
   </blockquote>
</details>

Some described how their teams were downsized with the introduction of AI, leaving them personally responsible for more work across more domains, often for the same pay as before.

> *'My entire team got laid off in a restructuring this February. I am now doing the work that used to take a 7-person team to finish. Crazy thing is that I am able to finish the tasks in even a short time compared to a year ago when I had support from the team, yet my energy level is never the same. Decided to quit the job and take a reset.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The perfect storm of layoffs/reduced headcount, increased
      delivery pressure due to AI, has me considering leaving
      corporate software engineering as it does not feel sustainable
      anymore.’
   </blockquote>
   <blockquote>
      ‘Corporate Execs/Management only want EBIDTA and less headcounts
      and they don't care on how we feel. I'm really struggling with
      the impact of AI on my mental health; the expectations placed on
      us are 10 times higher, and after 8 years, I'm considering a
      career change.’
   </blockquote>
   <blockquote>
      ‘In India, the expectation often seems to be that you should
      work more and more, and if a deadline is missed, managers
      usually ask things like, “You have AI now, so why wasn't this
      done in hours instead of days” This is something I've observed
      across many Indian service-based companies. My old team used to
      have 4-5 developers before AI, but now it's often just 2 people,
      while the expectation is still to deliver the same output as 5
      developers or even more because AI exists. ... In some cases,
      I've even seen colleagues take leave just to work on tasks
      quietly, without being interrupted by managers or facing
      embarrassment in standups...’
   </blockquote>
   <blockquote>
      ‘I have more responsibilities than expected to my level, because
      of what AI enables, yet that is not reflected on salary so far.’
   </blockquote>
</details>

Many cited the speed and volume at which their managers now expect them to ship as a big source of stress, misery and burnout. This tracks with a recent study of developer well-being: Devographics’ [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#workplace_difficulties) survey found poor management and company culture to be major sources of unhappiness at work. It also tracks with psychological research: there is a well-established link between heavy and unrealistic job demands and burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

> *‘Unrealistic expectations driven down from executives, fuelled by the hype around AI, have pushed many people toward burnout as they try to live up to those expectations. In a way, it's almost making AI appear as capable as the hype suggests* — *not because AI itself is delivering everything that was promised, but because engineers are working themselves to exhaustion to deliver at the pace executives now expect.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘A lot of the burnout I'm feeling isn't necessarily due to AI
      making it possible to do more. It's more that my organization
      expects it to do more. And the more isn't about building a
      feature better. It's about building more features faster. And if
      we were building a single feature better, my contact switching
      might not be so bad as trying to deliver four to five features
      in parallel.’
   </blockquote>
   <blockquote>
      ‘The expectation of enhanced productivity gave me burnout, and
      other health issues. I'm really considering a sabbatical to take
      care of my health, but I'm worried things will be worse when I
      come back, especially considering layoffs and the overall state
      of the world economy.’
   </blockquote>
   <blockquote>
      ‘I have 19 years of experience as a professional software engineer.
      My optimism for this career has never been lower. I have struggled
      with over work and burnout throughout my career. I try very hard to
      establish boundaries to keep my work healthy. The pressure I feel now
      is constant. We are now expected to produce one PR a day. We're expected
      to have AI write 90% of our code. We're expected to respond to code
      reviews within a few hours. The volume of code reviews has increased
      so much. Often the author hasn't even run the code. The company measures
      all these things and will use them in our performance reviews. If we
      are not AI native we are not a fit for the company. I'm constantly
      exhausted at work. I have to produce more and more. I context switch more
      than ever. I have between 2 and 5 agents going all working different
      problems...’
   </blockquote>
</details>

Increased expectations of productivity often led respondents to compare their own performance to that of their peers. Fearing others are achieving more with AI, some respondents described working longer hours, and struggling with feelings of **imposter syndrome** and **low self-esteem**.

> *'It's the work pressure for me. I feel as if the company is expecting about triple my normal output. It's increasing my impostor syndrome because it seems as if my team is able to build faster but I need to work weekends to keep up.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The constant thought of feeling behind and when it doesn't work
      or produces slip code, blaming yourself that you mustn't be
      doing it correctly.’
   </blockquote>
   <blockquote>
      ‘I (fortunately) am employed full time as a SWE. There is immense
      pressure from upper management to increase output; KPIs are quite
      literally double output expectations from previous years. In terms
      of the metrics that the company tracks (merged PRs, cycle time,
      jira tickets, etc), my output is actually exceeding expectations.
      I do feel pressure to produce more, but what I find most challenging
      is that there is never a slow down. Tickets done? I must be grabbing
      more. My work feels forced into this speed code production line, and
      I cannot tell if I feel that I'm getting better or worse at software.
      I feel like I can do so much more, but then I consider how long something
      might take me if I didn't have AI or if I even could have managed to
      accomplish some tasks without it and I question my position, worth, and
      abilities. It also feels like AI has brought everyone up to a (high)
      minimum skill level. It seems that everyone should be able to do, more
      or less, everything. Everyone should be able to work on any kind of task,
      and individual's stand out by the sheer amount of work they produce
      rather than the quality, depth, and ability that it used to be just a
      year ago.’
   </blockquote>
   <blockquote>
      ‘I'm ok mentally, but I do work a lot more. One thing I notice
      is anyone can produce web apps now, no one has said this to me
      but I feel I need to always be delivering better quality and at
      a much higher pace to prove my worth as the pro web dev. E.g you
      say 1 week for a new integrated feature, but a non dev one shots
      something that looks visually appealing it in a day, it devalues
      your work even if behind the scenes it can't integrate well and
      is throw away code.’
   </blockquote>
</details>

### Role Conflict

Developers explained how it can be difficult to maintain expected quality standards given the speeds at which they are required to deliver, leaving them struggling to relax and feeling they might have missed issues in their code that they will get in trouble for later.

> *‘Lately, because of pressure from management to just use AI and get things done fast, I have been increasingly just accepting LLM generated and LGTM PR reviews. The worst parts are the production bugs and getting blamed by management saying I am still responsible. The ironic catch 22 that it brings and that everyone sees except my employer is affecting my mental health. I don’t eat, can't sleep, constantly worrying about prod bugs.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel a significant amount of pressure to produce more,
      knowing less about the overall architecture of our system, and
      it genuinely feels like we will create a problem somewhere in
      the system at some point that none of us will be able to solve
      because of it. Some days, the whole situation has me feeling
      like I need to stop programming and take up physical labor...
      fully knowing how good I have it as a dev.’
   </blockquote>
   <blockquote>
      ‘AI coding is changing the business of software delivery to a
      ridiculous degree. ... Expectations are now completely
      unrealistic as we formed a new team to turn fantasy into a fully
      secure and shippable app with 6 weeks. Huge amounts of stress,
      no oversight, just chuck it into the cloud and make it work. At
      least a third of the team set up to deliver have nothing to do
      cause it's already in whatever the AI produced. Little thought
      to debugging, monitoring or support but still constant pressure.
      It's a shitshow.’
   </blockquote>
   <blockquote>
      ‘I feel the pressure to be more efficient than to be a better
      engineer by quality. I am not on a senior level to be confident
      on my judgement and the pressure just amplifies my self-doubt.’
   </blockquote>
</details>

A major source of burnout is **role conflict**: when job demands that have to be met are at odds with one another ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)). Developers who are under pressure to both produce at speed and maintain code quality are being given conflicting demands, and are therefore at risk of burning out.

### AI Buck-Passing

AI-fuelled productivity culture seemed to be giving rise to a workplace dynamic of **AI buck-passing**. Respondents described their colleagues producing more and more agentic output, and checking this output less and less. This left the people who care the most about code quality — or who were the most likely to be held accountable for it — to bear the burden of reviewing the large volumes of declining quality code their colleagues generate.

> *‘From other engineers I've talked with including myself. I find there is more of a burden on engineers who care about quality and have high standards for the software they ship. For those that treat software as just a 9-5 I've noticed they put up a lot more PRs (a lot of the time without ever reviewing the work) then it falls on us engineers who care about quality to review this work therefore spending a lot more time code reviewing. Unfortunately a lot of the time this code gets through the PR process and makes it into production and because the engineers have no context of how the code works and the design/architecture of the system they've built is often poor because this step was skipped then when it comes time to extend on it it increases the mental overhead.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Additionally, what made me feel burn out at a point was that
      the company I worked for push out AI to everyone to help develop
      things faster without ever trying to give incentives; at the
      end, reviews pile up to engineers (who will be held accountable
      if something goes awry). That is all because of the
      fearmongering-based marketing and quantity-based marketing
      (number of commits/PRs/deployments) instead of a humanized and
      quality-based marketing; it made the executives they have the
      silver bullet to make their business successful.’
   </blockquote>
   <blockquote>
      ‘I don't enjoy software anymore. I genuinely don't. My team
      mates just YOLO the entire thing. I can't review the codebase
      anymore, it's just too much daily changes. The product is
      completely broken because Agents don't even take note of unhappy
      paths. And yet I take the blame for not reviewing the codebase
      and when I try to review the codebase, I am told I am slowing
      the team down. I dont stay up past working hours anymore. It's
      simply not worth it. I am considering another bachelors degree
      to start my life over again. AI will be in new career but other
      careers have a lot more adults in the room. I haven't built a
      side project in months because the sheer volume of agentic code
      just drives me insane.’
   </blockquote>
   <blockquote>
      ‘At my company there is an explicit statement that I'm
      accountable for everything that gets merged under my name. That
      means no lines of code get committed without me reviewing and
      understanding every single one. This takes longer than if I were
      to write it and my retention of what was done is much worse,
      however, the corpo assholes in charge tell us to use it. I have
      colleagues committing code in languages and technologies they
      don't know, simply because of the pressure and the imminent
      threat of unemployment. I have been a software engineer for 18+
      years and I will not succumb to the idiocy, but I also feel
      scared for my professional future. I'll let you judge for
      yourself, how healthy any of this really is!’
   </blockquote>
   <blockquote>
      ‘I was an eager and willing passenger on the AI hype train, but
      my mental health has declined rapidly, and my company is now
      mandating use of AI as both a carrot and stick, hiring freezes
      (unofficially threatening layoffs), a feeling of FOMO/NGMI
      causing competition with coworkers to push harder, review our
      work less, put more of a PR review burden on each other. This
      culture shift has absolutely destroyed the enjoyment or pride I
      used to feel in my work, whilst having to “perform” enjoyment
      and enthusiasm to make sure my performance review goes well. I'm
      tired, boss.’
   </blockquote>
   <blockquote>
      ‘...I review a lot of code from other people in my team who now use AI 
      for everything, and the quality of the code I review has gone down 
      massively!! I strongly believe that people feel more productive when 
      using AI because they do not really review their code. I have to spend 
      so much longer to review other people's code because of how many logic 
      errors there are...'
   </blockquote>
</details>

The well-being of the people left holding the code review bag is at risk. *Heavy responsibility*, especially over factors that are not entirely within your control, contribute to stress and burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

---

## 2. The Changing Nature of Work

Another big topic was how AI is changing the nature of development work. Respondents noted that they are now spending many more hours each working day reviewing code generated by agents, and fewer hours writing code themselves. This tracks with findings from Devographics’ [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/ai/) survey, which found that roughly a third of developers use AI to generate more than half of their code, and 1 in 10 use AI to generate all of it.

> *'I wonder whether the biggest shift isn't coding speed, but how much time we now spend designing systems and reviewing AI-generated work instead of writing code ourselves.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...the code review process, which is my least favorite aspect of
      engineering, is basically all I do.’
   </blockquote>
   <blockquote>
      ‘AI should be a supporting tool. Because otherwise, you reduce yourself
      to a overpaid code reviewer.’
   </blockquote>
   <blockquote>
      ‘I see myself having a harder time reviewing others code too, there is
      a sense of too much review having to happen and it makes things feel
      way harder than previous just due to sheer volume. I would like to
      understand how others turn/frame the tools as quality tools rather than
      productivity tools.’
   </blockquote>
</details>

### I'm Tired, Boss

This change was often associated with a feeling that work is more fatiguing than it used to be. Respondents described how reading and reviewing AI-generated code, issues and documentation can take extra effort, time and willpower. Agents' output is often verbose, and this verbosity can conceal hard to spot problems. This is corroborated by a recent survey commissioned by [Sourcegraph (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026), in which 60% of the people working in development they surveyed reported that AI-generated output needs significant human rework before it ships.

> *'PRs these days are 2000 lines and comments and descriptions are so verbose and there's an expectation to review them even with very less context as everyone is moving so fast. ... I am so exhausted even if I haven't written any code or actually debugged something, AI does it all. Everyone keeps talking about this and yet everyone feels the need to keep pushing through because the other option would be to lose the job. It's a very scary situation.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘With coding agents available, there is push to do more and faster. 
      AI gets things done faster but people are ignoring the later stages 
      of proper review for correctness etc. AI tends to write lot of slop 
      which makes reading it hard. Have seen a lot of times that only a 
      subset of the code written by AI would have been sufficient. De-slopping 
      is a real challenge. ’
   </blockquote>
   <blockquote>
      ‘...I review a lot of code from other people in my team who now use AI 
      for everything, and the quality of the code I review has gone down massively!! 
      I strongly believe that people feel more productive when using AI because they 
      do not really review their code. I have to spend so much longer to review other 
      people's code because of how many logic errors there are. On projects where I am 
      forced to use AI, I feel so productive to start with that I end up really motivated, 
      but getting my code to a stage that is ready for production actually takes longer 
      than if I just did the entire thing myself. AI pushes for scope creep, extra features 
      no one will ever use, and so much complexity that in the end, after hours of 
      prompting "one more time" to fix it, I end my day feeling dreadful. I no 
      longer feel excited by my job and I am actively looking for another job.'
   </blockquote>
</details>

Diagnosing and fixing these problems might entail retroactively figuring out what the agent did and why, which can be unclear and time-consuming. This is also tracks with [Sourcegraph’s (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026) survey: 65% of respondents said their teams spend more than a quarter of their time trying to understand existing code now that so much of it is generated by agents.

> *'The code they write is ridiculously bad most of the time and the codebase can quickly become a black box. If you need to fix something an AI agent made in a day, you would have to learn everything it did and why, so it's easier to just ask the AI agent to fix it, and so you continue the loop where nobody wants to touch that code ever again. Thinking and reviewing are more mentally demanding than implementing and writing code. So for me this is the embodiment of hell and suffering, I really wish it could just disappear.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘You find yourself asking the agents all day about the software,
      it's fucking exhausting, especially as they'll often get it wrong/read
      stale comments they wrote/an old plan doc.’
   </blockquote>
   <blockquote>
      ‘I'm essentially doing double the mental work (often more than double,
      because something in the AI generated code - while it might work - doesn't
      necessarily make sense to me, so I have to figure out its entire thinking
      process first). Not to even mention the number of times AI has straight-up
      lied to me and suggested functions that do not even exist.’
   </blockquote>
</details>

On top of this, because AI makes it possible to open issues and PRs faster than ever before, and because its rise has been accompanied by a pressure to produce more, faster, developers are now expected to review *greater volumes* of code each working day than they used to.

> *‘I burned out since my employer forced the use of AI. I can't get in flow state, tons of technical documents and PRs are created everyday with AI and you can't keep up, at this point I'm rubber stamping my way through between Claude output and PRs reviews like a zombie.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I haven't built a side project in months because the sheer volume
      of agentic code just drives me insane.’
   </blockquote>
   <blockquote>
      What I'm exhausted from is reviewing volumes of slop in PRs. The 
      code is not even worse than my mediocre colleague would have produced 
      before AI - it's probably even slightly better. It just comes in much 
      higher volumes now, and I feel like I'm doing all the thinking for him 
      in these reviews, while he acts as a meat proxy between an agent and myself.
   </blockquote>
</details>

Accompanying this shift from writing to reviewing code, developers talked about how their work now involves more *managing, architecting, and overseeing the creation of code* than it used to. They also noted working across more and less familiar domains than they used to. Developers who enjoy bigger-picture, system-level thinking seemed the most able to navigate this change, and to find enjoyment in this new approach to working.

> *‘AI coding has me more excited about software development than ever. I have become more of a generalist architect with my day to day shifting towards being a systems designer rather than my old role as a frontend code specialist…’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm more of a software architect and was slowed down by my ability to
      write code that matched my kernel ideas. I'm loving the freedom of not
      worrying about the curly branches and being able to focus on the beauty
      in my kernel design - realizing the concepts, implementing the abstractions,
      to make a clean engine.’
   </blockquote>
   <blockquote>
      ‘Enjoyment and flow are different things. I am in flow more often, I enjoy
      product building, but lost the enjoyment of putting the code together
      myself.’
   </blockquote>
</details>


However, developers who enjoy creating, problem-solving and close proximity to the code often resented it, and found work *more superficial*, *less rewarding* and *less intellectually stimulating* than it used to be.

> *‘AI, which is mandatory to use for me as I'd otherwise fall into the 'low performer' category, took away what made my job enjoyable in the first place. I get more done, even produce less bugs, but my job turned from problem solving to relaying instructions.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I swear I keep hearing from managers that the industry is changing
      and the meaning of your role or level has evolved. And it's like
      please I didn't sign up for any of this. Let me just do my work. And
      I kind of get it, you know, higher abstractions and whatnot, but the
      whole job is now judgment. You are paid to judge what needs to be
      done and is it done correctly? And that was the hardest part of the
      job and you used to do it maybe twice a week. Now it's like three,
      four times a day I'm doing the hardest part of the job. And it's so
      tiring. And then you talk to a director and it's so obvious they
      don't understand how any of this works, they are also hanging on by
      a thread but they see AI like a magic pill or a bean that you put in
      your repo and a giant beanstalk would come out. Oh, why is this work
      hard? Can't AI do it? Who do you think needs to teach AI how to do
      it and then verify if it did it right?!’
   </blockquote>
   <blockquote>
      ‘I love being a developer - I absolutely love thinking through a
      problem, coming up with a solution, deciding what the best options
      are, work through the whole problem, working out the most efficient
      solution that I can come up with. This is 100% the aspect of coding
      that I love the most. Now, with AI, I'm effectively expected to be
      the manager to a junior, delusional, overly confident developer. And
      I have to read everything it comes up with, and essentially compare
      it in my head with how I would have done it. I'm essentially doing
      double the mental work (often more than double, because something in
      the AI generated code - while it might work - doesn't necessarily
      make sense to me, so I have to figure out its entire thinking
      process first)...’
   </blockquote>
   <blockquote>
      ‘I just don't feel smart anymore, and feel like I'm lagging because
      I enjoy the problem solving aspect so much that I'm not really touching
      AI that often. When I do use AI I generally just feel gross.’
   </blockquote>
</details>

Developers often talked about how these shifts towards reviewing and architecting meant they were spending more of their working day making *critical decisions*, which can be mentally draining, and less of it in a **flow state**, which can be energising. This further added to the feeling that development work is more fatiguing than it used to be before the explosion in AI usage. _(For more on the impact of AI coding on flow, see [section 6](#cognitive-overload).)_

> '*... the whole job is now judgment. You are paid to judge what needs to be done and is it done correctly? And that was the hardest part of the job and you used to do it maybe twice a week. Now it's like three, four times a day I'm doing the hardest part of the job. And it's so tiring…'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The time between impactful technical decisions that require deep
      thinking and understanding shrunk very sharply, because
      implementation (code generation) takes a couple of minutes at most.
      This used to be a large chunk of the focus/flow time, and it barely
      exists anymore, largely replaced by code review.’
   </blockquote>
   <blockquote>
      ‘My biggest issue is the mental drain of getting my agents unstuck.
      20 issues a day that are all tedious, hard decisions, need to talk
      to another human, design heavy or otherwise mentally taxing of some
      form.’
   </blockquote>
</details>

Taken together, many developers are finding their workloads are *heavier, more tiring and less rewarding* than they used to be.

> *'AI has increased the amount of code that can be produced in a short amount of time, which adds to the burden of PR code reviews. That was never the part of the job I particularly enjoyed anyway but now it makes it even worse. I've also found colleagues generating big technical documents or PR descriptions which sound very AI generated, adding to the review burden. With some people it also feels like you're essentially prompting their AI, where you give some feedback, they paste it into their chat and then copy and paste the AI response back to you, which isn't very enjoyable to work with.'*

When the demands of work are greater than the rewards associated with it in this way, the risk of burnout is greater ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).

### 'Babysitting Idiots'

Another change in the nature of development work was that respondents described spending less time interacting directly with human colleagues and more time interacting with agents — both directing their own, and responding to the output of others'. These interactions were often experienced as *frustrating* and draining.

> *'I get furious, irritated, disappointed in sessions with AI like I've never been with any colleagues for 26 years' professional life. The emotional rollercoaster in the world of product development with AI is draining, my emotional swings from excitement to feeling I want to throw the computer out the window or smash the keyboard is unprecedented in my life.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I still consider AI assisted development to be a net positive,
      despite the frustration that I constantly have to fight and berate
      these stupid machines to get them to do what I want.’
   </blockquote>
   <blockquote>
      ‘Everyone says vibe coding is super fun, I haven't found it to be
      that way. I just get frustrated and give up.’
   </blockquote>
   <blockquote>
      ‘I cuss at the AI a lot when it does stoopid mistakes.’
   </blockquote>
</details>

Existing research has shown frustration to be a common emotion when using agents for software development, especially when they produce flawed or incorrect output ('hallucinate') or fail to follow developers' stated preferences ([Montes & Khojah, 2025](https://dl.acm.org/doi/10.1145/3756681.3756951)). These were also common sources of AI frustration among the respondents in our study. Respondents were additionally frustrated by agents' apparent dishonesty, their sycophantic tone and how difficult it can be understanding their output.

> *‘The agent not following instructions, forgetting things and lying is a drain*  — *even more when people online tell you there's a magic prompt to solve this (there is not).'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Swearing at the agents a lot ... using exclusively codex. Can't tolerate
      sycophantic Claude agent.’
   </blockquote>
   <blockquote>
      ‘The lying and casino element has knocked me back big time. Built a
      whole homelab just to make sure it isn't doing that. The carrot cloud
      model is dead in my eyes.’
   </blockquote>
   <blockquote>
      ‘Cognitive overload from not understanding what AI is saying is
      what's starting to affect me. models will list '1. an entry was missing
      from the manifest -  fixed' (no context, they never give context..)
      instead of saying '1. the component was not defined as a dependency in
      registry.ts - fixed', just to name a single example. But yeah, this shit
      is starting to hurt. I'e found myself in tears several times b/c I want
      to ship something but this has killed my ability to spot slop and de-slop
      b/c I have no fucking idea what these models are saying!’
   </blockquote>
   <blockquote>
      ‘You find yourself asking the agents all day about the software,
      it's fucking exhausting, especially as they'll often get it wrong/read
      stale comments they wrote/an old plan doc.’
   </blockquote>
   <blockquote>
      ‘I often plan tasks in detail together with AI, and everything seems
      ready for implementation, but the execution repeatedly gets stuck or
      makes the same mistakes again, even with well-defined rules and skills
      in place. After model updates, it often feels like starting from scratch
      again. This is especially frustrating with larger, more ambitious projects.’
   </blockquote>
   <blockquote>
      ‘Lack of trust on anyone or anything now, Caused by these things that
      are manipulative word salad liar machines. But I still think this is not
      an AI problem, somebody should make it better, Its the AI peddlers marketing
      bullshit thats causing this issue for all developers.’
   </blockquote>
   <blockquote>
      ‘I find that Opus 5 communication is so bad it has increased my cognitive
      load so much just trying to understand it that I am starting to hate it.’
   </blockquote>
   <blockquote>
      ‘I'm essentially doing double the mental work (often more than double,
      because something in the AI generated code - while it might work - doesn't
      necessarily make sense to me, so I have to figure out its entire thinking
      process first). Not to even mention the number of times AI has straight-up
      lied to me and suggested functions that do not even exist.’
   </blockquote>
   <blockquote>
      ‘I started using recently and I get annoyed with it's mistakes quite often.’
   </blockquote>
</details>

Part of the experience of AI frustration seemed to stem from the fact that communication with agents takes place through natural language. This makes working with agents feel a bit like working with a human colleague, but one that routinely violates expectations of how a colleague should behave: lying, ignoring specific instructions, failing to retain information that has been given repeatedly, all while cheerfully acting like nothing is wrong. Respondents variously described their agents as *untrustworthy, disappointing, stupid, manipulative and sycophantic*. They personified them, at best, as talented but inexperienced junior developers with blind spots, at worst, as accident prone children in need of babysitting.

> *'My stress levels are through the roof all the time because AI pretends it knows what it’s doing but it's just constantly lying. I want it to be good so badly it hurts, but it’s worse than a junior dev as they will at least ask for help. I truly worry AI is going to lead me to a heart attack, I recently had to up my blood pressure meds and I am sure it’s related.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm starting to hate my job because of this shit. It's like working
      with interns that won't never apply retroactively the shit I teach them.
      I don't want to fucking update my AGENTS.md or create skills, no. I
      care about code quality, I care about polished code. I care about the
      craft.’
   </blockquote>
   <blockquote>
      ‘Working a corporate job and completely lost the will to do software
      engineering anymore, everyday feels like a babysitting session for
      Claude, who outputs verbal slop at me and I have to read it, it's
      very tiring, sitting on my chair on the verge of crashing out, software
      engineering has become a joke.’
   </blockquote>
   <blockquote>
      ‘I feel like a strong secondary to a junior dev that's extremely fast
      but has no experience.’
   </blockquote>
</details>

Unable to fully trust their new agentic colleagues, respondents described having to expend extra time and energy closely supervising, interrogating and correcting their output. They also discussed their attempts to address the problem by contriving *ways of working with agents* that minimise the likelihood of them producing problematic output.

> *'I tried letting the LLM steer, that only caused frustration. Now I'm much more focused on understanding the core concepts and design. The LLM is now my translator, it knows the coding language better, I know better to steer the direction.'*

<details>
   <summary>More quotes</summary>
      <blockquote>
      ‘I think AI coding works well in two scenarios. 1) You can look at it
      like the worst PhD from the best university. 2) It's already been
      specifically trained on exactly what we're demanding of it. If scoped to
      these two scenarios/roles, it's pretty supportive. My personal test as
      to whether I'm letting it out of these roles is if I can out-reason its
      answers. So for me, using AI is a slow and active process, as opposed
      to a fast, passive process a lot devs seem to suffer from.’
   </blockquote>
   <blockquote>
      ‘Coding with AI is at the same time magical and pure madness. If
      you do not know how to manage these agents, test the heck out of
      every feature or function coded, and don't have a plan, it will
      absolutely wreck your production and your sanity. ... The social
      networks will have you believe you can set AI agents on autopilot,
      go golf 18 holes, and come back to things being done. There's not
      one CTO I know that allows that or could sleep with that. AI is
      absolutely magical. But good Lord I bow down to those that say
      they set it on autopilot pilot, go golfing, and come back to
      everything magically just working without one royally intense and
      focused human in the loop with a whip in hand.’
   </blockquote>
</details>

Many developers found this change in the nature of work, from collaborating with trusted human colleagues to closely managing unpredictable agents, deeply unrewarding.

> *'The nature of “work” has changed from something akin to an artisan task, to babysitting idiots and constantly fixing mistakes made by a machine.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...Now with AI, everyone gets to experience the joy of being an EM
      for a swarm of robots. My whole job is setting up bumper lanes and
      writing specs and tickets for a bunch of virtual interns I can't trust,
      and I also have to guard the codebase against all the slop that everyone
      else's dogshit process churns out. It sucks ass and I hate it.’
   </blockquote>
</details>

Additionally, some respondents felt AI is eroding their *connection to their human colleagues*, leaving them feeling lonely and like a meaningful part of their work is vanishing. This was partly attributed to the ease of reaching for your agent when you are struggling rather than puzzling it out with your coworkers, and partly to coworkers increasingly using agents to do their communication for them, writing not only PRs but also issue discussions, emails, and even performance reviews.

> *'I'm starting to despise my teammates and colleagues for being a meat proxy for Claude in every interaction that I have with them. AI has single handed removed the joy of my work and I don't know what to do anymore.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I am a senior software engineer (mobile dev) at one of those companies
      that burn ridiculous amounts of money on AI quarterly, and encouraged to
      use AI as much as possible. I've never felt as alone as I do now. We're
      no longer expected to work with each other, but instead chat all day with
      a soulless bot designed to fake human behavior so we become addicted to
      it. It also doesn't help that its responses are completely devoid of
      humanity and, even if useful, not at all like talking to a person.’
   </blockquote>
   <blockquote>
      ‘What bothers me more than how AI has changed coding is how it has killed
      so much human to human interaction at work. Nobody asks questions anymore.
      It's more likely you will get a PR with an insanely long LLM-authored
      description because Claude said that was the solution to their problem.
      It's very disheartening to see PRs from senior engineers that have clearly
      not been verified, with slop descriptions they likely haven't read. It puts a
      lot of burden on the reviewer. But also, nowadays if you ask a question in a
      PR, people frequently use their agent to reply to you without engaging themselves.
      Like buddy, I have access to AI as well, I'm asking YOU. It's the same when you
      ask for help in slack. These interactions used to be opportunities for
      mentorship/learning. Performance reviews are also heavily AI generated. As is
      almost every google doc, and every GitHub issue. The content is very verbose
      and frankly exhausting to read. Personally I think this shift is damaging
      my mental health more than the push to produce an increasing amount of code.
      Hopefully it's just my company's culture and moving elsewhere will fix it,
      although I fear this is the reality everywhere now.’
   </blockquote>
</details>

We are social beings, and collaborating with, learning from and teaching others can be a source of joy and purpose in our work. Devographics [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#job_happiness) report found that relationships with colleagues is one of the things most developers enjoy about their work. If the proliferation of AI is undermining these relationships, developers may enjoy their work less, find it less energising, and be at greater risk of burnout.

---

## 3. The Changing Nature of Free Time

Philosopher Theodor Adorno noted that the concepts of free time and work are inextricably linked, since we define one in opposition to the other ([Adorno, 1991/1977](https://xenopraxis.net/readings/adorno_freetime.pdf)). Perhaps this is why the rise of AI coding not only brought about changes to the nature of work, but also to how developers think about and utilise their free time, in many cases making it harder to switch off and relax.

### The Tyranny of Possibility

The pressure respondents felt to be more productive with AI did not come just from management. Respondents also reported feeling a kind of internally generated pressure to produce more, *simply because AI makes it possible to do so*.

AI was sometimes likened to a superpower, enabling developers to do things they previously lacked the time and cross-domain expertise to do on their own. However, this expanded horizon of possibility had a darker side. Under the influence of a culture that valourises production speed and profit, respondents often described feeling that if they *can* do more in the time available thanks to AI, then they *should*. As one respondent put it, *'If my agents aren't running I'm wasting time'*, and time, after all, is money. Further, some felt that if they don’t make efficient use of the possibilities created by AI, someone else will, leaving them anxious about falling behind or **missing out**.

Feeling increasingly like downtime is unproductive and unprofitable, some respondents *struggled to switch off*, running agents on the backseat of their cars while driving home, on their phones after work, and throughout the night —  even waking in the middle of the night to check on their progress.

> ‘*Due to demanding job and family with kids I have limited time* — *but I use it all to do something* — *even when I drive to work, my laptop is open and some agents are running in the background ... This feeling of being able to build without the need to convince or motivate somebody to help me, and at the same time almost immediately see results and do corrections, propels me to the next level. Sometimes I have strong FOMO that I don't do enough. Sometimes I am blaming myself that I did not have energy and went to sleep instead of burning the tokens to hit the usage limit before the next reset. Somehow we need to have self-regulation in order to stay sane. But knowing that some smart kids on the other side of the planet don't sleep while you do* — *this hyper competition* — *makes me sick’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Even when I'm firm about my boundaries, the fact that others are using AI
      at all times gives a sense of falling behind on off hours. The idea that I
      can always chat with an AI to kick off some work makes time away from my
      computer feel less like a breather and just another time to be optimized
      for productivity.’
   </blockquote>
   <blockquote>
      ‘Biggest thing I feel is the pressure of “I am now enabled to do a lot more”
      which manifested into "I'm wasting my time” in workplace and my own time
      because I'm not rich. pre AI, I have a good job, steady life, expectation is
      the same. Now everything seems/deemed to be chaotic.’
   </blockquote>
   <blockquote>
      ‘Idk what to tell you man. AI is demonstrably killing us and no one is
      doing anything about it. My job used to be “write code to solve problems.”
      Now my job is “talk to the AI agent to make it write code to solve ALL THE
      PROBLEMS. Then DISCOVER MORE PROBLEMS and repeat until you die and we've
      spent every resource imaginable.”’
   </blockquote>
   <blockquote>
      ‘Bed time, that's another monster but when you work for yourself, time
      becomes a secondary matter. No kids, happy wife, I don't care if I'm
      coding late night or broad day. This is a new habit for me and after some
      thought, yes, it's likely brought out by AI. Infinite productivity can be
      very addicting!’
   </blockquote>
   <blockquote>
      ‘I often find myself getting up at 2, 3, or 4AM to check on agents.
      Sometimes multiple times a night. Always been curious how common that is.’
   </blockquote>
   <blockquote>
      ‘AI makes me feel like limits, stopping, small scale changes aren't possible
      anymore because -- why? When there's this tool that allows me to ship 8 times
      much more, there is no explanation as to why I would craft slower. There are
      no limits anymore, a blessing and a curse. But the toll is real: why ship a
      half-assed MVP for a feature when, for the same effort as before, a complete
      feature is possible now?’
   </blockquote>
   <blockquote>
      ‘There is a certain joy in the ability to finally work on things you otherwise
      would never have had time for, whether that be side projects, quality of life
      for your job, or learning new things. But that constantly fights with the feeling
      that you must be spending your time doing so.’
   </blockquote>
</details>

This anxiousness to continually exploit the possibilities offered by AI was heightened by the costs associated with using it. Several respondents talked about the phenomenon of '**token anxiety**', a preoccupation with making the most of token allocation and discounted model subscriptions while they are still available.

> *‘Desire to use unspent allocation otherwise it is wasted money and wasted potential.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel like I'm wasting money if I don't use my limits efficiently which
      adds more pressure to us it.’
   </blockquote>
   <blockquote>
      ‘For me, i think the subscriptions are causing the most mental drain.
      The MASSIVE FOMO by not making the most of the 'bargain' influence -
      like what kind of an idiot wouldn't pay $200 for $5000 worth of usage...
      of wait it's dropping to $4000... i best get my projects done NOW before
      the subs loose their value. Oh claude is 50% more right now and i can talk
      to Fable - AKA God - of course i should max that out too! It's just
      exhausting... and then you end up with a system only sol or fable can
      understand, but it was so close to completion... if i just get that bit
      of polish i can use my super new harness tools to speed up my next project...
      honestly i'm just exhausted feeling like I need to “solve” AI for my own
      workflows. As programmers we love golden hammers and silver bullets, so i
      guess that makes AI the arkenstone and we all have dragon fever now.’
   </blockquote>
   <blockquote>
      ‘All of this is because of the limited usage and the thought of running
      behind. I don't want to pay and then not completely use it. Because it's
      damn costly.’
   </blockquote>
   <blockquote>
      ‘The token limit our company provides is very low from where it started
      and now there is extra pressure in how to use it. Originally what meant
      to solve boring tasks has now become a precious thing that only needs to
      be used for very important tasks.’
   </blockquote>
</details>

### More Free Time, or Less?

Technological advancement and automation has long carried with it the promise of greater leisure time. In line with this promise, some respondents felt they had *more free time* to spend on their own projects and with family and friends now they can offload tasks to AI.

> '*A positive is that I can now use AI to earn twice as much, in half the time. I've picked up several new hobbies and spend more time with family, sleep better and generally have more energy.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...My relationship with AI is highly ambiguous. One one hand, it's
      addictive, with all the side-effects, coming from it. On the other hand:
      it allows me currently to “work two jobs”, without spending all too much
      time at my computer. I'm a employed developer AND a freelancer, and the
      income boost through juggling my freelance gigs with relative easy is
      considerate. So I can practically right now earn a LOT more money, than
      I did before, which is nice, but at the same time I literally close to
      burning out from time to time.’
   </blockquote>
</details>

On the other hand, many described feeling too *fatigued* after a day spent wrangling agents and working with AI generated code to find the energy to engage in their own projects or leisure activities they previously enjoyed.

> *'Since I've had to start using it for coding, I told myself I'd just clock in, do what they are paying me to do, then clock out at the end of the day and work on my own projects without AI. But now I'm feeling so burnt out at the end of the day, I don't have any desire to work on my personal projects anymore either.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The type of tired that I feel at the end of the day is different. I don't
      have a word or phrase for it, but I feel different after a day full of
      agentic coding vs. a day of coding on my own, or writing docs, or even being
      stuck in meetings... Part of it is feeling less able to make decisions,
      although that's not quite it. I also notice less motivation to read or
      watch educational or productive content and much more of a pull to pure
      entertainment in the evenings.’
   </blockquote>
   <blockquote>
      ‘I haven't built a side project in months because the sheer volume
      of agentic code just drives me insane.’
   </blockquote>
</details>

Additionally, several respondents (particularly junior developers) reported finding it hard to learn on the job when they are expected to use AI heavily and ship quickly. This left them having to *use their free time to learn* and stay competitive in an increasingly precarious job market. _(For more effects of AI coding on learning, see [section 5](#5-working-with-less-friction).)_

> *'The big one for me was the whole “if you don't learn it you'll be left behind” narrative. Instead of up-skilling at my own pace (which fit around the shifting context of home/family life), I suddenly found myself having to learn on top of work and family. Because if I didn't learn I wouldn't have the work. It's fuckin' bonkers.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm a junior-mid level developer, and using AI for speed is really
      hindering my learning. I hate relying on AI so much, but I'm basically
      forced to use it or else I won't produce as much (or as quickly) at my day
      job. The company has done a couple layoff rounds this year, so I can't
      slow down without risking my employment. I'm spending more time outside
      of work to lock-in and learn at a more reasonable pace, but I feel like
      learning on the job is hard with how fast we move. My seniors are all too
      busy writing tech reviews and tackling their own tickets with multiple
      agents, and picking up the slack from recent layoffs to mentor me properly.
      It sucks being a junior right now, at least in a startup-type environment.’
   </blockquote>
</details>

### The Puzzle of Agent Downtime

Another interesting way in which AI was changing how developers relate to downtime was the question of *what to do while their agents are running*.

Sometimes driven by boredom, sometimes by the guilt of sitting idle on the clock, developers described juggling *multiple tasks with multiple agents* in parallel. Multitasking and **task switching** creates mental strain, and this kind of workflow often left developers feeling drained. _(For more on the cognitive effects of multitasking with AI, see [section 6](#multitasking-and-task-switching).)_

Respondents with greater freedom over how, where and when they work seemed better able to make use of the time it takes for their agents to finish running. For example, while office-based developers found themselves juggling more agents than they could effectively supervise, or idly scrolling social media, a home-based developer described using this time to finish household chores so they could properly relax and reset after work.

> *'...I use agentic coding to keep things getting done while I deal with life logistical items like washing dishes, laundry, etc.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I've found that AI allows me to complete my work more quickly and frees me
      up to do other things. I work from home and for a small company that assigns
      me projects and tasks, not one that expects me to be at my desk 8 hours a day
      producing. So when I finish my assigned project/task I am free to do whatever
      I want.’
   </blockquote>
   <blockquote>
      ‘...using AI gives flexibility to do other things while the AI is working
      but the problem comes when what we do is more work related tasks ... so at
      the end my working day becomes fully working time and then extra work at night
      or weekends because this AI addiction starts creating burnout. If the normal
      work time would be flexible and allow me to do other non-working things I
      think it then will be a positive thing as that will allow me to have an
      extended but very flexible working time that will allow me to, for example,
      attend to my kids activities that sometimes overlap working hours, or have
      some walks, gym, nap, watch TV, etc. during working hours in exchange for
      working in other non-working hours when maybe I've “nothing” really to do or
      when is not the best time for that.’
   </blockquote>
</details>

Respondents' struggles with how to effectively use agent downtime raises an interesting question: is the stop-start nature of agentic coding a bad fit for traditional models of office-based shift work? Would freedom over when and where to work help developers make healthier use of their downtime? In turn, would this help them to engage more effectively when at work?

---

## 4. Identity, Meaning and Value

### AI Identity Threat

The changes to the nature of development work and the expectations associated with the role brought about by AI left many respondents feeling like they are *losing their craft*, watching it transform into something unrecognisable, less enjoyable and less personally meaningful.

> *'Coding was my little temple for 15 years and AI took this place. And I'm happy for all the side projects that can be finished and I'm sad that this short term dopamine will affect my expertise and the pleasure I had. I'm the craftsman you put in a line assembly. It's not how you would do it, but it works and people are buying way more than when you were the pilot.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘AI is taking away my essence and my joy of crafting’
   </blockquote>
   <blockquote>
      ‘In general I'm feeling less creative with AI and constantly questioning if
      I am doing the right thing. I'm trying to figure out a way forward without
      losing my joy or creativity in a job and craft I used to love’
   </blockquote>
</details>

Some found this change profoundly sad, describing it in terms of *loss, grief and mourning*; this particularly seemed to be the case for developers that value close proximity to, and intimate knowledge of, the code.

> *‘AI has killed the love of what I do. I think those who only wanted to solve a business or product problem and saw coding as a required evil, don't feel this pain. However, I loved writing code as a craft, adding a new feature easily because my tests were well written … The feeling of just writing some nice code that works. It's just gone now. Even though I have refused to pay for AI for my personal projects. I feel like I'm wasting time hand writing the code. I have lost a craft, and doing that craft feels pointless.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Sometimes I get sparks of excitement from how much is possible with AI tooling,
      but broadly its just massive bouts of depression & grief of loss of what made me
      love development in the first place.’
   </blockquote>
   <blockquote>
      ‘...I'll grieve the loss of something beautiful for a while, but I'm also hopeful
      about my future away from tech.’
   </blockquote>
   <blockquote>
      ‘It feels like a different job entirely now. It will take time to come to terms
      with that. In the meantime, it feels like we have to go through the grieving process
      to let go of what software engineering was before.’
   </blockquote>
</details>

Our work is often bound up with our *identity*; think how often we arrive at the question *‘what do you do for a living?’* in conversation with strangers. Identities are also a source of *meaning*: identifying as a developer entails a conceptualisation of *what it means to be* a developer [(Petriglieri, 2011](https://www.jstor.org/stable/41318089?seq=1)). The feeling that their craft and their profession had been transformed left some respondents reappraising what it means to be a developer and whether they still identify with the role.

> *'Going through a complete identity crisis at the moment. Writing software gave me satisfaction and formed part of my identity as an engineer. That has now gone and I am wondering what the future holds.'*

This matches a phenomenon in the field of occupational psychology known as **identity threat**. Identity threat is defined as a perceived risk of harm to the *value, meanings, or enactment* of one's identity ([Petriglieri, ibid.](https://www.jstor.org/stable/41318089?seq=1)). Respondents identified the rise of AI coding as a potential threat to each of these three factors. They feared AI undermining the *value of their skills*, creating the impression that anyone with an agent can do the work that they do.

> *‘I feel like both my coding and my creative skills have been devalued to 5% of the original value, what I could do before seemed like magic to most people, now anyone can do 95% of what I can do.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel less motivated to work. That my skillset is less valuable and the creative
      process is no longer there.’
   </blockquote>
   <blockquote>
      ‘It just feels soul crushing, I feel like my skills and expertise used to
      be respected and almost revered. Now I feel like dog who is constantly being
      kicked.’
   </blockquote>
   <blockquote>
      ‘On the one hand I love the productivity. As an engineer I can steer AI the way I
      want and produce stuff way faster. Take on big parts of features and build it. I
      can learn, I can ask it to challenge my (technical approaches which is great). On
      the other hand I feel the diminishing value of knowing or studying the nitty gritty
      details, getting depressed with thoughts like “will this all still matter in 5-10
      years?”.’
   </blockquote>
   <blockquote>
      ‘I don't prompt past midnight, and I do exercise quite a bit to help with mental
      health. But I still find myself burning out feeling less and less valued. I do
      get stuff done, I just feel like it's at the cost of my reputation or my skills
      as an engineer.’
   </blockquote>
</details>

They felt aspects of *what it means to be a developer* — someone who writes and understands code — were being erased.

> *'I don't have time to understand my projects anymore. As a programmer I believe my job is to understand the logic and build on it, but being forced by schedules to move faster than I can grasp destroys the whole identity of the job.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I've had severe panic attacks, gut/stomach pain, severe anxiety. Part of that
      was the job market, but the majority has been watching AI completely upend the
      role of a programmer.’
   </blockquote>
   <blockquote>
      ‘I loved the learning part of coding, and now there's this constant struggle of:
      do I give this task to an agent, or do I open the editor and try to figure it out
      myself? Obviously, the latter is way more fun to me, but then I start wondering:
      is the time spent doing it myself worth it? And should that even matter? I'm almost
      envious of agents because I genuinely loved doing the work and problem solving.
      I'm not trying to sound like a doomer. I love AI, and what we're able to accomplish
      with it is incredible. I think I'm just trying to figure out what my role is in
      all of this, what it means to keep getting better, and where the joy of actually
      doing the work fits in.’
   </blockquote>
</details>

Finally, many feared *losing their developer jobs altogether* as companies increase lay-offs and decrease new hires in anticipation that AI will enable them to do the same amount of work with fewer employees.

> *‘My answers made it seem like it's not affecting my mental health a lot, but I am constantly worried about being replaced because AI is improving at doing everything I have to offer faster than I am able to learn new things to gain an edge over it.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I've been a dev for almost a decade and it has been my passion and hobby and
      now I honestly feel like I might not be able to do this the next 30 odd years
      till I look at retiring. I'm 32.’
   </blockquote>
   <blockquote>
      ‘Seems like our profession will not exist in a few years...’
   </blockquote>
</details>

[Mirbabaie et al., (2022)](https://link-springer-com.eux.idm.oclc.org/content/pdf/10.1007/s12525-021-00496-x.pdf) found multiple links between AI and identity threat among IT workers. This report corroborates and extends this finding by indicating that AI identity threat is prevalent among software developers and engineers.

Unresolved identity threat has consequences for mental well-being. It can cause *psychological distress*, undermine *self-esteem*, and lead to people *leaving their profession* ([Petriglieri, 2011](https://www.jstor.org/stable/41318089?seq=1)). This was evident in many developers’ responses.

> *'This has been a nightmare. It is increasing my impostor syndrome to unimaginable limits, while I am pushing myself to do more and more and more. It's scaring me and I don't have an identity in anything I am doing. I am no longer anything. If I am fired, I am done. I don't even remember what I used to be good at.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I am constantly worried about being replaced because AI is improving at doing
      everything I have to offer faster than I am able to learn new things to gain an
      edge over it’
   </blockquote>
   <blockquote>
      ‘I don't have the experience and skills necessary to continue to be “smarter”
      than the LLM, so I feel like I'm constantly missing things in the AI's results
      that I should be catching. I'm a senior dev, but I've never felt more dumb and
      disconnected in my life. I've been trying to read and write more in my free time,
      just to keep my brain engaged and my thoughts moving. Having deep conversations
      with friends also helps.’
   </blockquote>
   <blockquote>
      ‘I've felt actually less self worth and I do think this may have triggered severe
      imposter syndrome. Also felt anxious and pretty bad for the first time in my life,
      like burning out or depression.’
   </blockquote>
   <blockquote>
      ‘Now I feel useless. Anyone with some system design knowledge can build pretty
      much anything. I still write code by hand and when I get stuck on something, I
      ask the agent and fixes it in 30 seconds with the right context what me could
      have taken hours or days even. We were looked up by society like wow they geniuses
      to be downgraded to “400 dollars for a feature ? chatgpt can make it in 5 minutes
      for free”. I feel my bachelors my years of experience are equivalent to nothing.’
   </blockquote>
   <blockquote>
      ‘I also feel threatened by younger AI-booster devs who think AI can create
      automated test suites to match the app code they generate. The real threat is
      perceived productivity by management when the big gap is time and expertise to
      actually think through problems and risks. I have struggled with worry, anxiety,
      stress-related episodic illnesses like panic attacks, diminished self-confidence,
      and other behaviours, burnout, energy and stamina depletion, retrenchment in
      communication and social skills (isolation and introversion). Challenging at this
      stage of a career.’
   </blockquote>
</details>

Furthermore, the more strongly one identifies with the threatened role, the more likely they are to experience these negative effects ([Petriglieri, ibid.](https://www.jstor.org/stable/41318089?seq=1)). AI identity threat left respondents who reported caring deeply about the craft of programming feeling devalued, demotivated, questioning their worth to others and wondering whether they want to continue working in software in the future. This seemed to be particularly acute among participants who identified as **autistic**, and described programming as a special interest or an important way in which they can be valuable to others without requiring strong social skills.

> *‘...There are many ways to contribute to somebody's life … Like “being present”, “being emotionally supportive”, “being a good person to somebody”. Everything of which spins around the skills I don't have. Social fucking skills. Coding is the only thing I have. I sit in my room, never leave, scared and have no idea about how to talk to people and make contributions into society. ... I have no way to connect with people as everybody else does. Coding is my special interest and I genuinely saw myself doing it all my life to achieve everything else. To be of use to society. But if it's taken away, what's left?'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The folks who find their identity in the code itself or in the process of
      hand writing code are struggling the most right now. Code is now cheap (to
      create at least). Now the focus is on architecture, security, and taste over
      time. The people who are able to adapt to this newest abstraction layer will
      be the best suited for the industry going forward. I think. We'll see...’
   </blockquote>
   <blockquote>
      ‘The use of AI within the industry has left me feeling depressed and at times
      suicidal. I'm pretty sure I have autistic traits that maybe make coding and
      understanding systems easier. It's like a puzzle to solve and I enjoy that and
      feeling' as I refactor is part of that. I want to be close to the code. AI has
      ruined that for me. I have friends who heavily use AI and it saddens me. I think
      the industry I knew and loved no longer exists and I don't know where I fit in
      that anymore. I haven't worked in 18 months. I used to have a CV that got me
      instant calls back but now there' nothing. Adapt or die they say. How true that
      might be for me.’
   </blockquote>
   <blockquote>
      ‘...I maintain my sanity because I have connections outside of work. Being a
      software engineer is part of my identity, but not all of it. My spouse, my church,
      volunteering all keep me grounded.’
   </blockquote>
</details>


### Diminishing Pride

Alongside feeling AI is a threat to their identity as developers, some respondents also expressed that they *identify less with their work* when AI is involved in creating it. They described feeling a diminished sense of ownership over their code. This, in turn, diminished their feelings of accomplishment, pride in their work, and the extent to which they felt their work to be representative of their capabilities as a developer.

> *‘This craft that I spent years learning, honing, mastering is slipping through my fingers. It’s like sitting in front of a block of marble instructing a sculptor with my hands tied behind my back, understanding that technically nothing would have been created without my input but that I didn’t **really** do it. It wasn’t **really** me, and it would almost be hubristic and inappropriate to derive any sense of achievement from the end result.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I used to make things because I enjoyed building them. Now I can make
      more, and better things, but I am not the one building it. Lost any sense
      of purpose in coding.’
   </blockquote>
   <blockquote>
      ‘I'm a lead engineer. I feel like I did go through a short period where I was
      pulling the slot machine lever and the output was really affecting my overall
      mood. When the output was bad I blamed myself and my own skill issues. But when
      the output was good I credited the model. Thankfully I realized this and
      stepped back and I feel like I have a much healthier set up.’
   </blockquote>
   <blockquote>
      ‘My company is forcing me to use AI, I don't want to use it because it's making
      me a worse engineer - I no longer have any pride in what I build.’
   </blockquote>
</details>


Some felt this way despite being capable of more technical work with AI than without.

> *'I miss coding. I miss the rush of solving a problem. I like that more technical ability is within my reach, but is it really “my” reach?'*

Respondents also described *caring less* about AI-generated code and feeling *less attached* to it — both their own, and that created by others. Two respondents likened it to plastic: cheap to mass produce, comparably low quality, disposable, and with lasting effects on the environment.

> *‘Knowing that AI coded something significantly reduces the perceived value of the code. It's like a throwaway cheap plastic toy instead of the wooden cow that grandfather made where you glue the legs back on for the 10th time because you care about it* — *equivalent of code handwritten in the zone.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I miss when I cared about my job and my craft. Or at least was mentally cared for.’
   </blockquote>
   <blockquote>
      ‘I think AI makes us care less about what we do as professionals and I think we
      should take every chance to care about something that we do instead.’
   </blockquote>
</details>

This decline in care was often accompanied by a feeling of apathy or disinterest in work.

> *'I find coding to be far more enjoyable if I don't involve AI and find myself feeling very apathetic toward projects with code produced/written by AI.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘In general I feel more relaxed compared to pre AI times. Nothing seems to matter
      any more.’
   </blockquote>
   <blockquote>
      ‘...having managers and designers adding slop to by day-to-day code makes me
      care very little about my own contribution to products.’
   </blockquote>
</details>

This could have knock-on effects for both developer well-being and performance. Several studies show a link between finding work mundane, unhappiness and decreased performance among software developers ([Graziotin et al., 2017](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3084226.3084242); [Graziotin et al., 2015](https://peerj.com/articles/cs-18/), [Khan et al., 2011](https://link.springer.com/article/10.1007/s10111-010-0164-1)).

### Value Shift in the Tech Industry

Some respondents felt AI is accelerating a *shift in tech industry values*: away from collaboration, quality and craftsmanship, and towards production speed and profit. As one developer put it, their work no longer feels like engineering, but *‘the worst parts of startup culture amplified to the limit’*. Not only is this putting developers under pressure to be ever more productive, fuelling stress and burnout (see [section 1](#pressure-to-be-productive)), it is also leaving some developers questioning whether their values still align with those of their profession.

> *‘Today I do not recognize the tech community anymore. Everywhere I look, it's been invaded by people obsessed with the business product side of technology, always looking to “ship” the next useless hype that will allow them to exit. I know there are still good folks out there, but it's getting harder to find them, and many of the ones I knew are falling into this trap. ... I'll be signing off soon ... I'll grieve the loss of something beautiful for a while, but I'm also hopeful about my future away from tech.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I don't feel like this is engineering, it's the worst parts of startup culture
      amplified to the limit’
   </blockquote>
   <blockquote>
      ‘Now, after the initial wave of curiosity and excitement of using tools like
      Claude Code it has settled into a relationship where I am worried that my job
      is changing into something I don't enjoy so much. The creative problem solving
      and pride in and ownership of the code base feels like it's disappearing while
      productivity expectations are only increasing. This is made all the more
      deflating by some of the absolutely ghoulish things a lot of the silicon valley
      types are saying and where their interests lie. It's a confusing time.’
   </blockquote>
</details>

If AI is widening the gulf between the values of the tech industry, and the values of the people it employs, this is bad news for developer well-being. Psychological research has shown that **value misalignment** — when one's values are at odds with those of their employer — can make work feel less meaningful, leading to cynicism, indifference and decreased feelings of accomplishment. It can also be a source of workplace conflict. These factors all make work more exhausting, increasing the risk of stress and burnout ([Hossli et al., 2024](https://www.ssoar.info/ssoar/bitstream/handle/document/108559/ssoar-2025-3-hossli_et_al-On_the_importance_of_congruence.pdf?sequence=1), [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)).

Additionally, the more *idealistic* one is, the greater the negative impact of value misalignment ([Leiter and Maslach, ibid.](https://pubmed.ncbi.nlm.nih.gov/10621016/)). This was also observable in our dataset; people who had strong ideals regarding code quality and the human value of their contributions were powerfully affected by this perceived shift in industry values.

> *'...How can I share my excitement with people and say now “look at what I've built\!\! Isn't it beautiful?” about the thing I only barely participated in creation of? … How can I share something with people and ask them to give their attention to something of mine? When I have not even a faintest idea how it's working under the hood? What does it mean to create if creation doesn't imply effort anymore? Realistically everything just becomes about consumption and ownership. like “how can I own more? Who can own more projects? Who owns more resources?” These are the values now. How do I live with that?'*

If AI is accelerating a culture shift in tech work towards quick profit rather than human value, the industry may be at risk of driving away some of its most idealistic and conscientious programmers.

---

## 5. Working With Less Friction

Respondents reported that AI removed some of the *friction* associated with writing and building things with code. It helped them circumvent gaps in their skills and knowledge. It enabled them to find answers quicker when they got stuck, without spending hours combing through documentation and forums. It also allowed them to automate tasks they found tedious. This had both positive and negative effects on motivation, joy and learning.

### Friction and Motivation

Removing these sources of friction left some participants feeling *more creative*, with more ideas for projects or the directions their projects could take.

> *'Soooo many ideas now pop into my head than before as the usual barriers aren't there. I'm loving the throughput and productivity though and enjoying coding way more.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘It continues to be a mixed bag. I have truly increased my productivity for both
      work and OSS, especially in cranking out larger meatier features or generating
      architectural explainers for a given part of a system. Just in the last couple
      weeks I've been able to push forward on large-scale ideas I'd been kicking around
      for months or years, and honestly would never have gotten to by hand.’
   </blockquote>
   <blockquote>
      ‘...I do feel I'm coding much more in terms of that question, and more
      than I would have without AI, but it's 99% because AI is exciting in ways
      that makes me happy...’
   </blockquote>
</details>


This was often accompanied by a feeling of *increased confidence, ambition and drive* to translate those ideas into reality, knowing an agent would be on hand if they ran into barriers.

> *'Agentic coding cured my video game addiction and helped me get started on a side project I'd been wanting to start for years.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘My projects are now vastly more ambitious, and the number of prototype products
      I'm creating is (literally) 40x - 50x what I was doing prior to AI.’
   </blockquote>
   <blockquote>
      ‘I feel both exhausted and happier. I have learned so much. I'm not a dev, but
      in a matter of weeks I've learn about Git, GitHub, node, react, squad , design
      engineering and so much more. I'm not becoming an expert of course but feel so
      empowered that it's worth the few hours of sleep I lost. This give me so much
      tools to realize visions of product, tools, news uses or even the way I see the
      future!’
   </blockquote>
</details>

By helping respondents move forward with more projects — and more ambitious projects — than before, AI could be a source of *renewed motivation and excitement* in programming among developers who felt they were stagnating.

For others, AI-driven decreases in friction were *demotivating*, and made work *less enjoyable*. More often than not, respondents felt like working with agents made it harder to get into a **flow state** — a state of total, energising and joyful absorption in a task, when intrinsic motivation is at its peak ([APA, n.d.](https://dictionary.apa.org/flow)). _(For more on the effects of AI coding on flow, see [section 6](#cognitive-overload).)_

They also reported feeling *apathetic* and *less like creating* when confronted with the thought that any idea they choose to work on could be executed by AI with less effort.

> *'AI has made it less fun. You don't create anymore, and you don't feel like creating, because an AI could do what you can in less than a second, so it's a waste of time to try and do it yourself.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel the demotivation in day to day work, only looking into 5-6
      terminals everyday. Wait for it to finish, then next, and so on. It's
      wonderful that it tackles the heavy weight, but I feel like I have no
      purpose in my work. I feel like I don't bring any value. I have a lot
      of ideas on my head to be done for personal project or business idea
      but I never even started. But I already can imagine how I can build it
      with AI. It's just pouring non-stop.’
   </blockquote>
   <blockquote>
      ‘This is the first time in 20 years where I honestly feel depressed about
      our industry. I do a lot of gamedev on the side and it can feel so pointless
      when people are (apparently) one shotting games on X.’
   </blockquote>
   <blockquote>
      ‘I feel less motivated to work. That my skillset is less valuable and the
      creative process is no longer there.’
   </blockquote>
   <blockquote>
      ‘I find myself hitting a wall feeling stagnant and uninspired at times,
      with the thought “it will just be solved tomorrow, why bother”.’
   </blockquote>
</details>


Some described how, with AI, work had ceased to be intrinsically motivating (*i.e., rewarding as an end in itself*) and that they were now only motivated by extrinsic factors, like making money and retaining the benefits that come with employment.

> *'I lost my spark, my passion, now it's just money, for however long I'll be able to do it.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I just used to enjoy coding, reading technical books. Now I don't even care
      about my skills just want to get the job done and finish my work.’
   </blockquote>
   <blockquote>
      ‘Some sort of purgatory is how I'd describe it. Am I making progress and
      growing or just spinning wheels to keep a paycheck coming.’
   </blockquote>
   <blockquote>
      ‘At the beginning of the Claude Code boom, I was 'one more prompt'-maxing.
      Now burnt out and just doing enough to stay employed.’
   </blockquote>
</details>


This suggests that, for some developers, overcoming friction — solving problems and figuring out how to execute a vision — is part of what drives them to code. For others, friction is just a demotivating obstacle to getting things done.

In the psychological literature on motivation, a distinction is often made between **outcome-driven motivation** (when one is motivated by the outcome of their work) and **process-driven motivation** (when one finds the work process itself motivating) ([Touré-Tillery & Fischbach, 2014](https://compass-onlinelibrary-wiley-com.eux.idm.oclc.org/doi/epdf/10.1111/spc3.12110)). By removing some of the friction associated with programming, AI seemed to *decrease* motivation and enjoyment among process-driven developers, who relish immersion in the code and the intellectual challenges of working with it.

> *‘I feel demotivated to write and explore code, reason being, if AI can produce the same, if not better at times, what’s the point of learning and then come up with a novel cool out of the box solution hiding in plain sight? I feel AI has sucked the joy out of programming, the very reason I started with this profession. People said pre-AI, work with what you love and you will never find it a chore, but this doesn't hold for programming as of today for me. People counter the above saying that with AI we can build a lot of things but BUILDING is the end goal, how we build and get there was the fun and it's sadly GONE.’*

However, it sometimes seemed to *increase* motivation and enjoyment among outcome-driven developers, who find joy in seeing their ideas come to life.

> *'I'm more of a software architect and was slowed down by my ability to write code that matched my kernel ideas. I'm loving the freedom of not worrying about the curly branches and being able to focus on the beauty in my kernel design \- realizing the concepts, implementing the abstractions, to make a clean engine.'*

This suggests work in the post-AI era is more draining for process-driven developers, putting them at greater risk of burnout. Process-driven developers may also be at greater risk of the negative psychological effects of **identity threat** when encouraged to let AI take over the code writing process in which they find value and meaning.
_(For more on AI identity threat, see [section 4](#ai-identity-threat).)_

### Friction and Learning

Removing friction also had both positive and negative effects on learning and skill development. Some developers talked about how much more they were able to learn thanks to AI, and how *empowering* this could feel.

> *‘I feel both exhausted and happier. I have learned so much. I'm not a dev, but in a matter of weeks I've learnt about Git, GitHub, node, react, squad, design engineering and so much more. I'm not becoming an expert of course, but I feel so empowered that it's worth the few hours of sleep I lost. This gives me so many tools to realize visions of product, tools, news uses or even the way I see the future\!’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘AI has been a net positive for me. It made my job a lot easier and taught me
      approaches I would have never discovered on my own’
   </blockquote>
   <blockquote>
      ‘I feel AI made coding feel accessible to me, as I take everything literally,
      and often documentation or teaching material language is subjective or based on
      assumptions which is confusing to me (I think it is the ASD brain). With AI I can
      break everything down to it's simplest explanation. The danger is being misled by the
      AI with inauthentic information. It's like a tutor that always has time for you
      but has early stages of Alzheimer's disease.’
   </blockquote>
</details>

This was often credited to AI making it quicker and easier to find relevant information and providing a conversation partner that is always available to answer questions, rather than having to fight through forums and patchy documentation.

> *'Never expected my daily job to change so drastically. But I enjoy it. The getting-stuck at a stupid mistake or the long searches for obscure answers are gone. And that was never the nicest part about coding. I learn more, quicker, and am more goal oriented. Tech debt finally gets picked up at a serious pace.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Best value from AI is replacement of searching stack overflow (getting past
      simple blockers quickly).’
   </blockquote>
</details>

However, there was a sense among respondents that, while AI could help them develop a broader skillset and feel more confident working across unfamiliar domains, their learning was somewhat *superficial*, lacking in depth.

> *'Picking up a lot more “skill areas” than I would've in the past e.g. as a mobile engineer I deal now with terraform, databases, cloud, web, high level system architecture. However, it doesn't mean I would be able to design system like these myself.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I have been able to learn a ton of things more, even if superficially.’
   </blockquote>
   <blockquote>
      ‘...regarding skills: I would rather stay they are transforming, more
      judgement, decision making, code review. I also learn things, but not to
      the same depth as before, because the agent can often fill that in, I “just”
      need to be aware of all the concepts, have a good mental model of them, and
      then be able to correctly judge the design and implementation.’
   </blockquote>
</details>


The majority of respondents who discussed the impact of AI on learning felt it was having a negative impact on their hand-coding skills. This was partly because pressure to be productive with AI led to them *working too fast*, across too many topic areas, to acquire in-depth understanding.

> *'I feel that I'm not learning just executing but I can't stop because we don't have time for it.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I am a fresher and I graduated with a degree in Bioinformatics. I learned to
      code during my master's. In college, it was easier for me to understand the f
      undamentals. But now, as I work in an internship, I feel like I can't learn
      anymore. I can't give myself time to write a new code because the pipeline needs
      to be up and running in like 2 days, the company actively encourages the use of
      AI to speed up the process. I love this field and what it's capable of producing,
      but I can't stop thinking, “How long would I have taken to write this code without
      AI? Do I even belong here if can't write a code like this on my own?”. There was
      always a gap between academia and industry but the gap seems so much bigger after AI.’
   </blockquote>
   <blockquote>
      ‘I'm a junior dev and I'm finding it impossible to actually learn and improve
      while keeping up with the other developers who also use AI. It makes me feel like
      I'm retarded.’
   </blockquote>
   <blockquote>
      ‘The fact that AI can feel like an slot machine is the scariest bit. I was
      trying to build something ... for a hackathon recently. Pressed for time, I
      started prompting. Instead of learning the library, I started prompting what
      I wanted based on shaders and examples. By the end of it, I was left with a
      facsimile of what I envisioned, a missed deadline, and no deeper knowledge of
      the project I just built than what I'd skimmed from the code.’
   </blockquote>
   <blockquote>
      ‘AI has significantly changed the industry and my relation to programming in a
      negative way, so much so that I have been considering a career transition which
      I've never had considered before. Before, we had a buffer between requirements
      and delivery, that made us absorb knowledge and context much better. Now it's
      just impossible to keep up with it.’
   </blockquote>
   <blockquote>
      ‘I find that I am learning less, and getting tasks done quicker. But at the same
      time getting fewer tasks done. Sometimes your 8 hour days is gone with prompting,
      when in 2 days you could have done it and had new skills.’
   </blockquote>
</details>

Another contributing factor was that, given AI's capabilities, respondents were unsure *which skills were still valuable* to put time into learning,

> *'AI has made developers more interchangeable and has made it easier for companies to replace us. I'm no longer as inclined to master a subject completely.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘On the one hand I love the productivity. As an engineer I can steer AI the way I
      want and produce stuff way faster. Take on big parts of features and build it. I
      can learn, I can ask it to challenge my (technical approaches which is great). On
      the other hand I feel the diminishing value of knowing or studying the nitty gritty
      details, getting depressed with thoughts like “will this all still matter in 5-10
      years?”.’
   </blockquote>
</details>

But most of all, respondents felt they were losing their skills because AI keeps them at arms' distance from the code. Less proximity to the code made it harder to build a mental model of the codebase. Less time writing code led to a decay in hand-coding skills. In short, they described *losing the skills they did not use*.

> *'I can feel my skills atrophy the more I use AI. I have to refresh my memory much more frequently and I feel just overall less aware of the state of any of my projects because of it. I don't look forward to work and I'm considering walking away after 20 years in the profession.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The field I once loved has now locked me into golden handcuffs. ... AI
      short-circuits my learning path, which is a lot of hands-on trial-and-error.
      So anything I present that was written by AI is near impossible for me to
      present or talk about confidently...’
   </blockquote>
   <blockquote>
      ‘I feel it is becoming harder to focus, coding was like a brain exercise which
      has been replaced by these agents who are doing the heavy lifting. Finding
      solutions to a problem by going through dozen of stack overflow pages was another
      brain exercise which is gone. I feel I am producing more but getting dumber.’
   </blockquote>
   <blockquote>
      ‘I've been programming since I was 14. I am 31 now. Brain rot is real and here to stay.’
   </blockquote>
   <blockquote>
      ‘I've started understanding the codebase less since I don't really need to with AI
      which has caused some problems.’
   </blockquote>
   <blockquote>
      ‘Sometimes I feel that my actual coding skills are degrading and I am getting
      dumber. I am trying to force myself to do manual coding. It feels so good.’
   </blockquote>
</details>

Moreover, using AI more made respondents less tolerant of the friction of getting stuck, or running up against the boundaries of their understanding. They described a creeping temptation to reach for AI instead of taking the time to work out the information they were missing, and a sense they were 'becoming lazy'.

> *'AI is making me lazy to the point that I don't even want to think about a solution and I just start prompting the problem to get the solution, even for easy things.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The barrier to “hand it to the AI” is getting significantly lower, I find myself
      getting frequent headaches and feel as though I'm deskilling the more I'm forced
      to use it.’
   </blockquote>
   <blockquote>
      ‘I really see how using coding agents has changed my approach to coding. When I
      rely too much on generated code, I become lazy about looking into issues manually.’
   </blockquote>
   <blockquote>
      ‘AI has been instrumental in learning and growing as an engineer, but it does make
      me a lot lazier.’
   </blockquote>
   <blockquote>
      ‘I feel an urge to offload all thinking to AI, which makes going into “deep focus”
      mode harder and harder.’
   </blockquote>
   <blockquote>
      ‘I've been programming for a long time. I always really loved coding. On the one
      hand I do miss what coding used to be, but on the other it is genuinely exciting
      how much more I can do. It is a constant struggle to use it as a tool vs. a
      substitute for thinking.’
   </blockquote>
</details>

This temptation to use AI to sidestep friction, instead of grappling with problems directly, could explain why developers felt their learning with AI was shallow. **Transformative learning** is learning that goes beyond surface-level memorisation of facts, allowing one to analyse and synthesise information to make complex decisions, or to think critically about existing practices and adapt them for new purposes ([Frenk et al., 2010](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S0140673610618545)). Pedagogical research shows that friction,  including the negative emotions that result from struggling against your own ignorance — is necessary for transformative learning [(Neve et al., 2020](https://www-tandfonline-com.eux.idm.oclc.org/doi/pdf/10.1080/14739879.2020.1819170?needAccess=true)). In removing the friction of coding by hand, AI may also be removing the conditions that foster transformative learning, making it harder to develop into a truly exceptional and autonomous programmer.

The temptation to reach for an agent when stuck could also be reducing opportunities for developers to acquire **threshold concepts**. These are concepts that are troublesome to grasp, but when they are grasped, they irreversibly transform your understanding of a topic — like a missing piece of a puzzle that helps you connect the dots between the pieces of knowledge you already possess ([Meyer and Land, 2006](https://research-ebsco-com.eux.idm.oclc.org/c/ncuzv4/search/details/sgembv4fbj?request-context=plink&db=nlebk&db=nlabk)). Proposed examples in computer science include objection-orientation and pointer arithmetic in C ([Bousted et al., 2007](https://dl-acm-org.eux.idm.oclc.org/doi/pdf/10.1145/1227310.1227482); [McSkimming et al., 2023](https://ieeexplore-ieee-org.eux.idm.oclc.org/document/10343211)). Threshold concepts are associated with a rewarding 'ah-hah\!' moment where everything clicks. Respondents described experiencing this sensation less and less when working with agents instead of wrestling with troublesome problems directly. This raises the possibility that AI assistance disrupts the process of acquiring threshold concepts. Developers also found that it made work less rewarding, and less likely to lead to feelings of accomplishment.

> *'I've been thinking about this for a while myself as a manager and how work \[can be\] motivating to people when they don't get the “I figured out the puzzle!” dopamine hit we used to have. We definitely need studies on this.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Coding aptitude feels depleted with an absence of the 'oh yeah' feeling of
      actually working through a problem successfully. Replace that with a burden of
      output and FOMO related to keeping agents running as close to 24/7 is taxing us
      in a less satisfying way than we are used to without the joy. :(’
   </blockquote>
   <blockquote>
      ‘I feel increased pressure to deliver, feel like I understand less (so get more
      reliant on the AI), and don't get the satisfaction I used to get from solving
      problems with code.’
   </blockquote>
   <blockquote>
      ‘I find that I enjoy learning with AI, and I don't miss the grindy stressful
      aspects of coding, but overall agentic coding is not an enjoyable experience.
      I find myself less patient because I just want it to do the stuff, and hurry
      up already. And I twiddle my thumbs in the mean time or try to do multiple
      things at once. Not great. No flow like before. No breakthrough moments. Just
      prompting again and again.’
   </blockquote>
</details>

Feeling incompetent at work is a risk factor for burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)), and developers who feel their learning is shallow, whose skills are decaying, or who rarely experience the confidence boost of problem-solving without AI as a crutch, may be especially vulnerable.

Aware of the risk of deskilling, many developers tried to find ways of working with AI that retain opportunities for learning. These clustered around using AI as a *tool for understanding* (e.g., using it for code review suggestions, having it explain the principles behind its output then implementing it yourself), and consciously *shaping AI tools* to suit your own purposes.

> *'One thing I spend time on these days is the meta-work* — *refining my strategy of working with AI to improve efficiency or proficiency ... I think that is part of what keeps us sharp and in control as top developers. Don't just use the tools, write the tools\!'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I consciously use AI to learn and extend my capabilities. I often get AI to review
      my code and offer suggested improvements. I want to feel as if I'm growing and am
      conscious of not letting AI just do everything.’
   </blockquote>
   <blockquote>
      ‘It's an extremely powerful tool but I don't believe in vibe-coding. The way
      I use it is to learn - AI can decompose and explain everything, can give sources,
      can provide some articles to read, so instead of asking AI to just implement
      some logic, you can ask what principles are behind some problem. AI is good for
      rapid prototyping, though I almost always wipe everything after I have decided on
      an API and rewrite everything from scratch... And importantly, AI is now very
      capable and can solve many algorithmic, math and in general programming problems
      and, if you don't know how this solved by AI, you shouldn't use it. I just start
      learning from the generated code and ask questions why it works this way and until
      I fully understand this ... I won't keep this solution. In general, I'm not willing
      to intentionally kill my skills with AI...’
   </blockquote>
   <blockquote>
      ‘AI is, for me, a useful tool. I prefer to minimize the back and forth as
      much as possible, and I use it rarely and sparingly. I prefer to troubleshoot
      my own code and leave AI to just do the gruntwork of actually writing things
      up for me. But it's just a tool, and I use it sparingly enough that I rarely
      ever even run over my free Claude allotment. I have zero desire to get sucked
      in and “explore” it.’
   </blockquote>
   <blockquote>
      ‘I choose to use AI for collaboration rather than as code spout. So I still
      do the assessment of the problem, use AI for a chat session to organise/summarize
      brain dumps, and then write assisted code for my problems. I am not solving world
      problems, nor do I want to do things like that. All code that is produced makes
      sense to me, and where the chat goes off the rails I intervene. I am fortunate
      that my job is still to code, not merely code reviewing. But there is less flow.’
   </blockquote>
   <blockquote>
      ‘...If I was stepping back and just pulling the slot-machine wheel, I'd
      almost certainly be at risk of falling into a cognitive debt hole. But
      it's kind of like it's always been—curious and disciplined mind was “always”
      finding ways to use whatever the environment was to outsmart the environment...’
   </blockquote>
</details>

Others were unconcerned about their AI use leading to a loss of hand-coding skills as they felt they were gaining skills in other areas like architecting, higher-level problem solving and managing.

> *'My coding skills are diminishing, but my problem solving and management skills are improving. I am okay with that, because coding was never my identity, problem solving was.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Coding skills diminishing but software engineering skills increasing
      massively. I can do so many things the right way, that I couldn't have done
      before.’
   </blockquote>
   <blockquote>
      ‘I don't think of my work as just “coding”. There's a TON of decision
      making prior/during coding that needs to happen and I feel like that's
      holding steady if not improving because I'm facing all the different
      options I get. And I usually continue to learn/dig behind the pieces of
      code I don't understand. So “coding” alone, I do suppose may be rusting
      up even if just from lack of typing characters in. But again, this is
      not necessarily a reflection of diminishing programming productivity/growth.’
   </blockquote>
   <blockquote>
      ‘My excitement towards programming has decreased but my learning pace in
      terms of architecture has increased which means my excitement towards
      trying out and building architectures has also increased.’
   </blockquote>
   <blockquote>
      ‘I think pure coding skills are softening but architecture skills are
      going through the roof.’
   </blockquote>
   <blockquote>
      ‘It's a love hate relationship. I can actively feel myself getting
      worse at the actual coding and code review. But on the flip side, I'm
      enjoying seeing results faster, getting better at problem solving
      (in a different way), and shipping features and updates at 10x speeds.
      It's a viscous cycle.’
   </blockquote>
   <blockquote>
      ‘...regarding skills: I would rather stay they are transforming, more
      judgement, decision making, code review. I also learn things, but not to
      the same depth as before, because the agent can often fill that in, I “just”
      need to be aware of all the concepts, have a good mental model of them, and
      then be able to correctly judge the design and implementation.’
   </blockquote>
   <blockquote>
      ‘As someone who runs my own company as well as a consulting company, AI has
      fundamentally changed how I work. I find that my expertise has moved a bit
      away from the metal and I'm more responsible for managing better full-stack
      practices that just weren't possible as a team of 1 before AI (full regression
      tests, vulnerability scans, accessible UIs, custom CI/CD, etc.)...’
   </blockquote>
</details>

This could be a response to **AI identity threat**; these developers may be refocussing their identity on skills they believe will continue to be valued in the post-AI landscape.
_(For more on AI identity threat, see [section 4](#ai-identity-threat).)_

---

## 6. Attention and Focus

Another way that AI was affecting respondents psychologically was through its effects on attention. Respondents described AI capturing their attention, sucking them into prompt addiction; demanding too much of their attention, leading to fatigue; and fragmenting their attention, leaving them struggling to focus on a single task or see tasks through to completion.

### Prompt Addiction

Syntax's survey on AI coding and mental health was driven in part by a concern that **prompting can feel addictive**. Respondents often described agents capturing their attention, making it an act of will to stop prompting.

> *'I find the process of agentic coding very addictive, I think if I didn't have my kids and wife to interrupt me I could lose myself in prompting all day and night.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘AI is exhausting, it's the new “don't do drugs kids” ... “don't do AI kids”.’
   </blockquote>
   <blockquote>
      ‘I am so excited and hooked to the late night prompting.’
   </blockquote>
   <blockquote>
      ‘It helps to know “when to stop”: define what you want to push out in the
      day and just keep background agents running to deliver the “little bits” at a
      regular clip. If you NEED inbox 0 and suffer from those completionist compulsions,
      agents are like dangerous slot machines—the lack of “there, you're done now” means
      you can keep going forever. You define “done.” You are the only one who can say when
      you've had enough.’
   </blockquote>
   <blockquote>
      ‘I am training myself to adjust to how AI impacts me, and am learning how to stop
      and not necessarily to start as soon as I can. I could be checking Claude progress
      on my phone now and a month ago I would have.’
   </blockquote>
   <blockquote>
      ‘For me, coding with agents feels more like an unhealthy addiction than a real
      learning experience.’
   </blockquote>
</details>

One reason for this seemed to be that AI makes it possible to build quickly, leading to a sense of *instant gratification*. Seeing ideas immediately come to life kept respondents prompting longer than they planned.

> *‘...Compare it to raking leaves. If you have a normal size rake and a large yard you'll do it section by section, maybe over a day or two. But AI is like having a giant rake which is so exciting that all you do is rake leaves into massive piles and you don't want to stop, so you rake the neighbors' yards and even the park down by the river, but by the time you're finished it's dark and the kids are in bed and dinner is cold and your wife is pissed off and on the phone to her mother.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I miss the puzzle solving aspect of hand coding, but AI creates a different
      kind of enjoyment in seeing how fast you can bring ideas to life. Although it
      ends up feeling like a slot machine some days.’
   </blockquote>
   <blockquote>
      ‘I think the issue right now is most of us have had so many ideas and
      projects we've started and not finished or got sidetracked or even just
      have been thinking about for years and now we can build them quicker and
      easier and it's hard to stop. Personally I end up procrastinating everything
      else and just keep giving it things to do on these projects and ideas to
      bring them to life. By the time an agent finishes you have to write more
      and explain more about the next tasks and then get it going again.’
   </blockquote>
</details>

Another reason respondents identified was the feeling that the desired output could always be one more well-structured prompt away. Prompting was often likened to a slot machine, and prompting like pulling the level again and again and hoping that, this time, you will hit the jackpot.

> *'It's just that the next idea, bug resolution, feature request is one more prompt away from getting solved, but then the agent doesn't one shot it and then you're stuck and prompt again, and again and again.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The “one more time” idea on usage of AI is also accurate, like casino slots.’
   </blockquote>
   <blockquote>
      ‘Feel like I'm buying lottery tickets with my time and attention. But it's so
      fun to build!’
   </blockquote>
</details>

A longstanding and robust finding in behavioural psychology is that, if a behaviour leads to a rewarding outcome some, but not all of the time, *and* the likelihood of it leading to a rewarding outcome is variable, making it hard to predict, then we are more likely to repeat that behaviour. This phenomenon, known as the **variable ratio of reinforcement**, is exploited in slot machine design to make them more addicting. Similarly, slot machines are engineered to produce **near misses**, since there is evidence near misses encourage people to keep playing (e.g., [Barton et al., 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5663799/); [Palmer et al., 2024](https://psycnet.apa.org/fulltext/2024-81139-001.html)).

Developers' responses suggest that, owing to their stochastic nature, agents produce desired output unpredictably, and often produce output that is *nearly* good enough, but not quite there. If this is the case, then agents may be inadvertently reproducing the variable ratio of reinforcement and the **near miss effect**, making it hard to stop prompting. This could have negative consequences for developers' well-being: several respondents blamed the compulsion to keep prompting for them working longer hours, sleeping less, taking worse care of themselves, spending less time with their family, feeling more fatigued, and risking burnout.

> *‘I feel lucky that the increased use of AI in my workflow came along at a time when I was very aware of the importance of improving my work-life balance. I fear that if it had been available when I was earlier in my career and doing more late nights with strict deadlines I would have burned out big time.’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I stopped eating, sleeping, going out, it got to the point where I was
      so weak in my muscles that i could not walk, hardly being able to lift a
      glass of water.’
   </blockquote>
</details>

Interestingly, a pattern could be discerned in some respondents' prompting behaviour. When they first started using AI, they felt a surge of excitement at the possibilities it could bring. During these early days and weeks, they *fell down the rabbit hole*, using AI heavily and spending long hours prompting — often at the expense of sleep. Some described their level of absorption in the tools as '**AI psychosis**' or 'AI mania', implying they believed their behaviour at this time to be irrational or against their best interests. This state would prove unsustainable, leading to burnout. After this they would go on to develop healthier, less addictive ways of working with AI, and more realistic expectations of its capabilities.

> *'I've seen impact on my sleep and had a burnout during initial exploration in Nov-Feb. But things are under control, I'm not getting a kick off slot machine anymore, it's just a tool now.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘There was absolutely a feeling of AI mania when I first dipped into these tools,
      it's subsided but it was an intense week’
   </blockquote>
   <blockquote>
      ‘When I started I gone 3 days sleepless almost.. like 10 hours of sleep in
      those 3 days and when I finished it didn't gave any satisfaction or sense of
      achievement either’
   </blockquote>
</details>

This suggests there is a period during initial adoption of AI tools where developers are at increased risk of prompt addiction, and all the negative consequences that come with being unable to will oneself to stop working.

### Cognitive Overload

Working with agents and reviewing agent-generated code can be extremely **cognitively demanding** (i.e., it uses a lot of the brain’s information processing capacity). Respondents described having to keep on top of more code than they could comfortably hold in their heads, heavily taxing their attentional resources.

> *'...the volume of code that goes through now is exponential and I have a hard time even holding the domain model and logic in my head anymore.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...The content is very verbose and frankly exhausting to read.’
   </blockquote>
   <blockquote>
      ‘...the mind cannot process such a large volume of information at high speed.
      Agents perform tasks, and you are operating multiple agents across parallel
      work streams.’
   </blockquote>
</details>

Additionally, several stated that they experience **flow** less when working with AI than when coding by hand. Flow is a state of total and joyful absorption and focus on a task ([APA, n.d.](https://dictionary.apa.org/flow)). Long hours spent in a flow state can feel energising. By contrast, respondents often felt long hours spent coding with agents was exhausting. Some attributed this reduction in flow to the time agents take to respond. Others blamed decreased immersion in the code itself.

> *'I think when I would hand-code 100%, the flow would be unmatched by my experiences with AI. Using AI means waiting for prompts, which breaks flow pretty fast.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel like I cant get in flow state anymore.’
   </blockquote>
   <blockquote>
      ‘I feel significantly more drained mentally at the end of my day. I
      think this is down to reduced time in coding flow state and increased
      abstract higher level thinking. The best analogy I can think of is that
      it feels like instead of painting a picture, I'm directing a robot to
      paint a picture.’
   </blockquote>
   <blockquote>
      ‘Now because I'm not entering that flow state, it's harder for me to
      know when to walk away because really I'm not using mental energy in
      particular to come up with solutions or code. I, similar to a lot of
      people in our industry, used to enjoy getting into the flow state,
      which I don't find happening anymore. Therefore I feel that my skills
      are diminishing but also that the job isn't fun anymore...’
   </blockquote>
   <blockquote>
      ‘I hate it from start. I never really liked talking with people,
      programming let me just flow and ignore others. You cannot flow with AI,
      you just wait for it or jump between multiple works. And it like
      constantly talking to people, I could be manager if I liked that.’
   </blockquote>
   <blockquote>
      ‘I find that I enjoy learning with AI, and I don't miss the grindy
      stressful aspects of coding, but overall agentic coding is not an
      enjoyable experience. I find myself less patient because I just
      want it to do the stuff, and hurry up already. And I twiddle my
      thumbs in the mean time or try to do multiple things at once. Not
      great. No flow like before. No breakthrough moments. Just prompting
      again and again’
   </blockquote>
   <blockquote>
      ‘Hard to get into flow state, which is the greatest joy. other than
      that, this is fun.’
   </blockquote>
</details>

Unlike machines, humans cannot keep processing information non-stop without tiring. Working at machine-pace, with large volumes of AI-generated code, across an increasingly broad array of topics, left respondents feeling a special kind of *fatigued*.

> *'The type of tired that I feel at the end of the day is different. I don't have a word or phrase for it, but I feel different after a day full of agentic coding vs. a day of coding on my own, or writing docs, or even being stuck in meetings which (since our company works remotely and are via screens are especially tiring for me). Part of it is feeling less able to make decisions, although that's not quite it. I also notice less motivation to read or watch educational or productive content and much more of a pull to pure entertainment in the evenings.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...I've experienced heavy brain fog that makes me feel mentally impaired
      sometimes after particularly high hallucination OR productivity sessions,
      especially if I continue the pattern for days’
   </blockquote>
</details>

The sensation of cognitive overload associated with agentic coding is both common enough, and distinct enough from similar experiences, that it is spawning neologisms. One respondent referred to it as 'Claude brain'. Elsewhere in the tech world it has been labelled ‘vibe coding paralysis’ ([@francedot, 2026](https://x.com/francedot/status/2017858253439345092)), ‘AI burnout’ ([Chepurin & Turner, 2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)), and ‘**AI brainfry**’ ([Bedard et al., 2026](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)).

### Multitasking and Task-Switching

With AI, respondents found themselves working on multiple tasks at the same time more often. This was partly due to the increased pressure to be productive with AI (see [section 1](#1-feeling-the-pressure)), and partly due to respondents trying to make the best use of the downtime while their agents are running (see [section 3](#3-the-changing-nature-of-free-time)). Working on multiple different projects in parallel can be excessively mentally taxing. Moreover, psychological research reliably indicates that switching between parallel tasks can make us slower, and more prone to mistakes ([APA, 2006](https://www.apa.org/topics/research/multitasking)). Respondents identified the challenge of multitasking — and task switching in particular — as contributing to **AI brainfry**.

> *'After 3-4 hours of running multiple agents, when I stop it feels like my brain is literally on fire. Like actually burning hot in a way I have never experienced. I am 100% 50/50 on if this will have negative long term effects, or if I will be sharp as a tack at 120 years old.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm often context switching and get overwhelmed more often due to that.’
   </blockquote>
   <blockquote>
      ‘The fast pace switching between different tasks and projects is
      really demanding on the power to focus. I have the feeling that my
      power to focus is decreasing rapidly in the last year of giga power
      using agentic engineering.’
   </blockquote>
   <blockquote>
      ‘The context switching fucking sucks...’
   </blockquote>
   <blockquote>
      ‘The context switching between all the Claude sessions has increased
      the stress level.’
   </blockquote>
   <blockquote>
      ‘Context switching was always hard. Constantly switching between
      tasks that require deep understanding is even more exhausting...’
   </blockquote>
   <blockquote>
      ‘In general feeling more comfortable exhausted through context
      switching for keeping multiple agents working at different topics.’
   </blockquote>
   <blockquote>
      ‘Less parallelization makes for a calmer mind. Just watching the
      agent rather than doing another task in parallel is definitely easier
      on me. Faster coding agents (less wait) might help here.’
   </blockquote>
</details>

### Easy to Start, Hard to Finish

Respondents discussed another interesting effect of AI on attention and focus; with AI, projects can feel easy to start, but hard to finish. Some described diminishing returns when using AI on a project, in which things progress rapidly at first, but the final hurdles take longer to surmount

> *'...what I didn't realize at first was that these results were subject to serious diminishing returns... meaning that at first it seems like AI had the potential to “accomplish great things quickly”, but the truth is more like AI has the potential to “start great things quickly”.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The process of going from 0 to 100% used to have a steady
      (not necessarily linear) curve. This made it easier to estimate how
      much time I need to get to my goal. This dramatically changes,
      0 to say 80% can be done extremely quickly. You could expect the
      remaining 20% to be similarly paced, but it is not, it's way slower
      and sometimes hard to accurately predict. This can fuel the
      “just one more prompt, I'm almost done” behavior.’
   </blockquote>
</details>

Others described losing focus as projects neared completion, struggling to know when to stop adding new features (since AI lowers the bar to doing so) and to instead sharpen existing ones, or move towards a release.

> *'It has enabled me to focus more on being an architect for my own projects and to try ideas out easily, but actually have resulted in me shipping less open source stuff as I feel less inclined to pull the trigger to release it, instead taking one more turn of review that gets an accidental additional feature in, and then tokens run out or one of my other agents takes my focus and I forget about the first one etc.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘It feels like a never ending loop, you are iterating one task after another,
      and continuously pushing yourself harder, losing sleep and then wake up and
      see what agent did, did it stop for some confirmation...’
   </blockquote>
   <blockquote>
      ‘...I have an idea, I build it, then I just skip to next I am trying to stick
      more to a few ideas and making sure to sharpen those ideas. I am struggle way
      more mentally knowing that I just need to learn how to say no if that makes sense.’
   </blockquote>
</details>

### AI and ADHD

There was also interesting discussion among respondents with ADHD about how AI interacts with their condition. **ADHD** is associated with impairments in planning and attention. Some found that AI helped them organise and plan work better, for example, by helping them talk through the implications of their ideas before implementing them.

> *'Using AI has made it easier for my ADHD brain to keep track. More has to be written down. I'm forced to be more clear in my thinking before I start. I try more things before I implement a full solution.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘It helps me organize things, research and similar things...’
   </blockquote>
   <blockquote>
      ‘Without AI I wouldn't be able to code at all, or hold a job.
      I'm more functional as an adult because of AI, i'm better at keeping
      my commitments and have stronger executive function because of AI assistance.’
   </blockquote>
   <blockquote>
      ‘It's bad for every other aspect of my life but revolutionary for the work
      I want to do. I have ADHD.’
   </blockquote>
</details>

Others found it helped them put their plans into action by removing stumbling blocks that previously would have undermined their motivation.
_(For more on how AI can remove demotivating barriers, see [section 5](#friction-and-motivation).)_

> *'Personally, I find that AI helps me overcome ADHD. Roadblocks that would previously stop me dead in the tracks and kill all my motivation can now be bypassed.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘As someone who might have untreated ADHD or some other type of mental health
      issue where I can't start tasks easily/ruminate too much, I've found that coding
      agents really help me reduce the mental barrier to actually starting tasks and
      getting them done. Work has gone from “research a bunch of stuff and eventually
      try to implement a POC but maybe there's still some info I don't have so I'll
      keep digging through docs until I can find the perfect solution, I can start on
      the POC tomorrow, that's fine” in a constant loop to “just ask Claude to do a draft
      and refine from there” and it's really helped a ton. I used to have pretty bad
      work anxiety because of how long I'd drag on tasks and feeling like I was too
      slow/too perfectionist, and I'd also get feedback from my managers that I need
      to just make a decision and move forward quicker because moving in any direction
      is better than being stuck spinning your wheels. I'd take that feedback and be
      terrified that next time I'd get fired, so I was always stressed and it didn't
      help me get stuff done, I just felt worse and worse. Coding agents have actually
      been a godsend because now the barrier to starting a task is just opening up a
      chat window and saying “hey I need to do this this and this and here's the
      limitations we have and here's a doc with something I think we can use” and
      basically having “someone” to talk through all those things with me, help c
      onsolidate all the info together and propose multiple solutions where I can
      visibly see all the tradeoffs at once and pick something from there, has really
      been awesome for me.’
   </blockquote>
</details>

However, still others found that AI coding interfaced badly with their ADHD. They reported struggles with directing attention, for example, getting overly fixated on prompting, or losing focus while attempting too many tasks at once.

> *'You can now code at the speed of thought* — *which is a bad thing, especially for people with ADHD who hyperfocus.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Maintaining focus between many concurrent contexts is my main challenge,
      especially since I have ADHD.’
   </blockquote>
   <blockquote>
      ‘I don't know how to describe this well, but I often wake up in the
      morning thinking about/visualizing myself writing a prompt to an AI about
      something I've been working on or thinking about. I think I'm probably
      undiagnosed ADHD and I've always had racing thoughts when waking up,
      but it just feels different lately, like my brain just wants to ask AI
      about everything instead of working through it myself or thinking about
      anything critically.’
   </blockquote>
</details>

This suggests that AI can be a boon or a burden to developers who have difficulty focussing, such as those with ADHD. It may be helpful to use agents to assist with planning, organising and unsticking, but using multiple agents simultaneously could prove a hindrance. The tendency to hyperfocus could also pose an increased risk of prompt addiction.

---

## 7. Instability and Insecurity

Finally, one big theme running through developers' responses was that the arrival of AI has ushered in a period of great instability and uncertainty. While this instability could be exciting, bringing with it new possibilities, it was also a source of great insecurity, leaving respondents anxious about what will happen in the future, and whether they are prepared to cope with it.

### Job Insecurity

Many respondents associated the rise of AI coding with increased job insecurity. They described a constant background anxiety that AI will lead to layoffs, as companies come to believe they can get more work done with fewer employees if their employees use AI. This added to the feeling of increased pressure to be productive described in [section 1](#1-feeling-the-pressure), driving them to work harder and faster in order to avoid being next in line.

> *'I just feel like I need to ship things in like 2 days and get done with it otherwise I'll be laid
off. With the AI being here it feels like you are at gunpoint if you don't ship fast. Any moment if you
slack off you'll be laid off. Job market is also ruined, I have interviewed 7 companies all of them expect me to know everything.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Job safety isn't thing anymore, at least I don't feel so.’
   </blockquote>
   <blockquote>
      ‘I'm not losing sleep because I use AI too much, I am losing sleep
      because I'm stressed out about staying employed. Not because I think AI
      “is gunna take my job” but because AI will give an excuse to someone in
      the boardroom to lay people off “because of AI”.’
   </blockquote>
   <blockquote>
      ‘We're only hiring seasoned/experienced contractors. AI seems to be replacing
      junior hires’
   </blockquote>
   <blockquote>
      ‘I think this is, in aggregate, an awesome time to be a software
      engineer, but I have serious doubts about if the industry needs the
      amount of SWE that it has right now. And I wonder what will happen
      once agents/models are truly cheap (for true, not subsidized) because
      either local models or they become commodities: how many SWE will loose
      their jobs?’
   </blockquote>
   <blockquote>
      ‘...I'm terrified that one day I'm going to lose my job.’
   </blockquote>
</details>


Some feared being replaced — being made literally redundant by AI reaching a point where it is able to do whatever they can do, faster and cheaper. This seemed to contribute to the feeling of **identity threat** discussed in [section 4](#ai-identity-threat)., leaving respondents fearing their programming skills are of declining value, and that soon they may be unable to work as a developer at all.

> *'I am constantly worried about being replaced because AI is improving at doing everything I have to offer faster than I am able to learn new things to gain an edge over it.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘AI has made developers more interchangeable and has made it easier
      for companies to replace us.’
   </blockquote>
   <blockquote>
      ‘The fact that few months back, everyone said AI can do anything to,
      you need to make a shit load of documentation and skill files for the
      models to understand is outright laughable. Instead of focusing on
      building the product now we are just writing documentation, in hopes
      that it will magically solve everything. And once the documentation is
      done, people are getting fired.’
   </blockquote>
   <blockquote>
      ‘We are in the transition phase where the overall quality gets worse
      so we are more easily replaceable.’
   </blockquote>
   <blockquote>
      ‘I feel like there's now a good potential to build something solo and
      advance my career, and I'm afraid that this window of opportunity will
      close (or worse, AI will take my job altogether). I just had a child
      and can't spend much time experimenting outside of my day job. That's
      definitely a source of stress.’
   </blockquote>
   <blockquote>
      ‘At my last job AI made me more productive and I liked it, but now that
      I'm unemployed it is very nerve-racking, especially when managers are just
      waiting for AGI to take all our jobs.’
   </blockquote>
</details>

Junior respondents in particular described struggling to skill up and demonstrate their value in the job market after leaving formal education. They attributed this to the expectation that they use AI at work, rather than engage directly with code or receive mentorship from their seniors.

> *'I'm a junior-mid level developer, and using AI for speed is really hindering my learning. I hate relying on AI so much, but I'm basically forced to use it or else I won't produce as much (or as quickly) at my day job. The company has done a couple layoff rounds this year, so I can't slow down without risking my employment. I'm spending more time outside of work to lock-in and learn at a more reasonable pace, but I feel like learning on the job is hard with how fast we move. My seniors are all too busy writing tech reviews and tackling their own tickets with multiple agents, and picking up the slack from recent layoffs to mentor me properly. It sucks being a junior right now, at least in a startup-type environment.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The big one for me was the whole “if you don't learn it you'll be left behind”
      narrative. Instead of up-skilling at my own pace (which fit around the shifting
      context of home/family life), I suddenly found myself having to learn on top of
      work and family. Because if I didn't learn I wouldn't have the work. It's fuckin'
      bonkers.’
   </blockquote>
</details>

More seasoned developers were also affected by job insecurity fears, describing a reluctance to leave jobs they are unhappy with (often because of changes to their role brought about by AI), for fear of being unable to find a suitable alternative. This suggests developers are becoming increasingly tolerant of working conditions they are unsatisfied with out of a fear that this is as good as it gets.

> *'Used to overall enjoy coding and my job. Now I hate it and dread going to work. Would seriously consider switching industries if I could find something that paid near the same.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The expectation of enhanced productivity gave me burnout, and other health issues.
      I'm really considering a sabbatical to take care of my health, but I'm worried things
      will be worse when I come back, specially considering layoffs and the overall state of
      the world economy.’
   </blockquote>
   <blockquote>
      ‘I'm considering looking for different jobs, but my current job is very cushy
      and I'm terrified of having to find a new job in this job market.’
   </blockquote>
   <blockquote>
      ‘I don't want anything to do with “AI”, but I can't leave this job or else my
      family will lose health insurance and won't be able to pay our bills. This
      productivity isn't worth the cost to our society or our future.’
   </blockquote>
   <blockquote>
      ‘...now I am trapped here b/c I've spent my entire career honing these skills
      instead of doing anything else, no other job will pay me 200k a year, and my
      family depends on my paycheck to keep the lights on. Fuck AI, fuck this dumb
      ass industry and fuck all the spiritually-barren, megalomaniac little dickhead
      nerds that run it.’
   </blockquote>
   <blockquote>
      ‘More feeling a complete disconnect from work/programming, uninterested in how
      it evolved to just prompting and stuck in this until I can retire (10-15 years).’
   </blockquote>
</details>

Several respondents reported having lost their job in AI-related layoffs. Others described struggling more to find work since the AI boom. Psychological research suggests unemployment increases the risk of mental health problems ([Sterud et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12505101/)). Among respondents struggling to find work in the post-AI world, self-esteem and mental well-being was sometimes remarkably low; two even indicated they were having suicidal thoughts.

> *'I used to have a CV that got me instant calls back but now there's nothing. Adapt or die they say. How true that might be for me.'*

> *'you know what's worse than all this? Is looking at this from the outside, not having a job and seeing people get all this experience you don't have and feeling useless. Another level of burnout is when all you can think all day long is how to kill yourself while causing the least harm to the people you love. I know, I've done both.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Something I don't see in the questions, but I feel very strongly, is the
      unease many of us feel around the future of our craft. As someone with anxiety,
      it has really affected my general mental health. I put “No Changes” for how i
      t affects my sleep, as the question pertains to actually using AI for coding.
      From this perspective, I don't think it's affecting my sleep. But I can
      personally distinguish how using it affects me, versus how it's impacting
      the industry and career prospects. When thinking about the latter, THAT
      is negatively affecting my sleep, and it's been worse the last few months,
      especially being unemployed.’
   </blockquote>
   <blockquote>
      ‘20 years hardcore systems developer, got laid off because corporation
      wanted to fund AI data centers. Extreme anxiety, need to feed family,
      world has gone crazy. There is not a single post on LinkedIn that isn't
      about “AI”. Starting own company using AI means many years of no income.
      Too risky this late in my career.’
   </blockquote>
</details>

Job insecurity can undermine people’s belief that their relationship with their employer is characterised by fair reciprocal exchange (e.g., that their time, effort and skills will be rewarded with career opportunities and a stable income). This feeling of being treated unfairly increases the risk of burnout ([Maslach & Schaufeli 2001](https://www.researchgate.net/publication/228079161_Job_Burnout)).

### AI Pricing Insecurity

Another source of insecurity for respondents was the cost of using agents. Several respondents shared anxieties about the affordability of tokens, if AI companies will increase prices in the future, and whether their workflows will continue to be sustainable if this happens.

> *'One important realization is that we are currently in the subsidized area of AI, where big companies (Anthropic, OpenAI) take large investment rounds and put that money into subscriptions ... I need to be productive with the subscriptions right now to set my tools up, so that when they decide to charge properly for the AI consumption, I can stop consuming so many tokens and instead only use the tools that I build.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm a light user at the moment. I feel lots of pressure to produce more
      since it's easier now than ever. I'm actively looking for and pursuing ways
      to produce at a higher rate that falls within my monetary and physical means.’
   </blockquote>
</details>

Adding to the anxiety, two respondents shared that, while they are pressured by clients and companies into using AI, they are also expected to pay for their own token consumption.

> *'...clients and companies are cutting budgets and projects but asking for more and management expects more with less now more than ever and provides no internal budget to use these tools but expects us to use them'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘My management knows I use AI and seems to expect more from me because of
      it. I've even had other employees' problems passed to me by them with
      comments like, 'Just ask your AI, we have a deadline to meet.' I personally
      pay for the AI tools I use, so that adds more stress there too.’
   </blockquote>
</details>

This uncertainty about token and subscription prices contributed to **token anxiety** (a stressful preoccupation with trying to achieve as much as possible within model usage limits) discussed in [section 3](#the-tyranny-of-possibility).

> *'All of this is because of the limited usage and the thought of running behind. I don't want to pay and then not completely use it. Because it's damn costly.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘The token limit our company provides is very low from where it started
      and now there is extra pressure in how to use it. Originally what meant
      to solve boring tasks has now become a precious thing that only needs to be
      used for very important tasks.’
   </blockquote>
</details>

Uncertainty about token prices also left some developers concerned about inequality of token access, fearing a future where development entails using AI, and only the well-off can afford to do so.

> *'Worst of all, my craft was one of open source, freedom and sharing our creations with one another. I could write code in a browser and make something wonderful in codepen. Now it feels like the new floor is a walled garden, where only those with no worries about the cost can programme now. Time is money, but it feels like we are moving to a world where we are expected to rent a skill we already had.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘What makes it tiring is that AI influencers on social media talk with
      high-end and most often, 'unlimited tokens', which maybe some (if not most)
      of other engineers can't have.’
   </blockquote>
   <blockquote>
      ‘The rising costs of AI tokens means the job market will eventually split
      between companies that rely on AI-assisted programming to get work done
      faster and the ones who don't because they can't afford it.’
   </blockquote>
</details>

This could compound AI **identity threat** (discussed in more detail in [section 4](#4-identity-meaning-and-value)) by increasing developers' perception that AI is a threat to their ability to continue to be a developer into the future.

### Losing Control

For many respondents, the rise of AI coding was accompanied by a feeling of loss of control over their code and what they are building. They reported feeling that fewer and fewer people are taking the time to read and understand their code, and that AI-generated code is being added to their projects faster than anyone can build a mental model of the codebase. They described a slippery slope, where the more people use AI to contribute, the less they understand the codebase, the more they are dependent on AI to work with it. Some respondents felt this had reached a point where neither they, nor anyone they work with, fully understands the code or what it is doing. This tracks [Sourcegraph’s (2026)](https://sourcegraph.com/resources/whitepapers/big-code-report-2026) report on code understanding, which found 62% of respondents reported moderate to significant amounts of production code that were not understood by anyone on the team. Losing control over codebases in this way left respondents feeling anxious and insecure about bugs, breakages and security issues, and whether they would be independently capable of addressing them.

> *'I've been consistently losing ownership of the codebase. Bugs have increased, and I don't even know how to touch the code without AI.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I feel a significant amount of pressure to produce more, knowing less
      about the overall architecture of our system, and it genuinely feels like
      we will create a problem somewhere in the system at some point that none
      of us will be able to solve because of it. Some days, the whole situation
      has me feeling like I need to stop programming and take up physical labor...
      fully knowing how good I have it as a dev.’
   </blockquote>
   <blockquote>
      ‘I feel like the pressure is always on, because even if I choose
      to slow down my coworkers seem to be always pushing PRs or
      reviewing other's PRs. PRs these days are 2000 lines and
      comments and descriptions are so verbose and there's an expectation
      to review them even with very less context as everyone is moving so
      fast. I have been able to just log off at 5, that's the choice I
      have made, but honestly I also fear that I am missing something
      because I am not using my time to understand what's happening around
      with things changing so fast. I am so exhausted even if I haven't
      written any code or actually debugged something, AI does it all.
      Everyone keeps talking about this and yet everyone feels the need to
      keep pushing through because the other option would be to lose the
      job. It's a very scary situation.’
   </blockquote>
</details>


For some respondents, this anxiety around loss of control over their codebases was compounded by the feeling that *no one else seemed to be concerned* about it. Seeing peers and people they looked up to abandon norms around reading, understanding and shipping quality code was disorientating. Continuing to worry about the consequences of this could be lonely, exhausting and exasperating.

> *'We can't work like this. We're building systems we don't understand and expected to stand behind them.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘We are losing sense of what we are developing, previously we used to
      understand each line of the code, now you just know the flow, at times,
      you can not even figure, where is the code, because your focus is on building
      building... overall, I see a drastic change in expectations from management,
      from peers. No sure where this whole thing will lead to.’
   </blockquote>
   <blockquote>
      ‘My team has dramatically lowered its coding standards over the past 6 months
      and trusted more in Claude md files for standards enforcement. I no longer
      understand much at all about our codebase without asking Claude,
      even though I understood it thoroughly 6 months ago.’
   </blockquote>
   <blockquote>
      ‘Everyone seem to suddenly accept garbage work now where before it would have
      been kicked back, super weird.’
   </blockquote>
   <blockquote>
      ‘Wild to see/read how many people don't read their code that much, or at
      least that's what it feels like.’
   </blockquote>
   <blockquote>
      ‘Differences between seniors and juniors come down to reputation and
      self confidence in shipping the code we all don't look at any more.’
   </blockquote>
</details>


Roles with **ambiguous expectations**, and that leave employees feeling incompetent, undermine motivation to engage with work ([Lee et al., 2024](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S1029313223000775?via%3Dihub)) and increase the risk of mental health problems like burnout ([Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)) and depression ([Schmidt et al., 2012](https://www-tandfonline-com.eux.idm.oclc.org/doi/full/10.1080/1359432X.2012.711523#d1e316)). Working every day with code neither they nor their colleagues understand could undermine developers' feelings of competence and make it less clear what they are expected to do or how to achieve it, making these negative outcomes more likely.

> *'I most certainly had a very severe case of intense burnout around March from using TUI coding agents for months and realising I don't understand what's happening, my skills are severely hampered in actually being able to take over at this point due to the amount of code that's being introduced...'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Have been in the software industry professionally for 15 years. This
      is the craziest thing I can recall. ...The pressure to perform is higher
      than it's ever been. People seem worn out. I feel worn out. The range
      of AI skeptics vs AI enthusiasts is vast, and the tensions between them
      are high. And not only do I feel a pressure to build more and faster
      with AI, but the features we need to build quickly are AI features. And
      the paradigms all change when building AI features. The boundaries are
      squishier. The technical boundaries are much more confusing for everyone.
      We're pivoting with urgency and toil with no real direction at the end
      of the day. Never experienced anything quite like it. It's a mighty
      cocktail that I hope leads just to a hangover and fun memories and not
      a fatal car crash wrecking many lives.’
   </blockquote>
</details>

For many, this problem of losing control over what is being built and why seemed to start at the top. Respondents often talked about how their management and leadership (especially those without technical backgrounds) had unrealistic expectations of AI, and that their ideas about how quickly things can be produced while still maintaining acceptable quality standards were ill-informed. This was a big cause of stress and workplace conflict. It left some respondents feeling disrespected, and like their expertise was being disregarded in favour of fantastical ideas of productivity and profitability.

> *'You talk to a director and it's so obvious they don't understand how any of this works, they are also hanging on by a thread but they see AI like a magic pill or a bean that you put in your repo and a giant beanstalk would come out. Oh, why is this work hard? Can't AI do it? Who do you think needs to teach AI how to do it and then verify if it did it right?\!'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I think the pressure from non tech team members has become outrageous.
      They read the loudest posts on Twitter and think everyone with a pulse
      can now deliver scalable solutions at light speed.’
   </blockquote>
   <blockquote>
      ‘What concerns me is the pressure to increase velocity from leadership and
      the reduction in team size on projects. There is a justified push from
      boards/public/etc. to show some quantifiable ROI on the massive AI spend
      line items that have appeared over the last 18 months. There are still
      one-way decisions, and I see them being made in smaller groups without input
      from more tenured coworkers. Just as software engineers are parallelizing with
      multiple agents, I see companies parallelizing more work with smaller and
      smaller teams. There are similar coordination and alignment issues. And the
      two multiply.’
   </blockquote>
   <blockquote>
      ‘AI coding is changing the business of software delivery to a ridiculous
      degree. Likely not in a good way. ... Expectations are now completely
      unrealistic as we formed a new team to turn fantasy into a fully secure
      and shippable app within weeks. Huge amounts of stress, no oversight,
      just chuck it into the cloud and make it work. At least a third of the
      team set up to deliver have nothing to do cause it's already in whatever
      the AI produced. Little thought to debugging, monitoring or support but
      still constant pressure. It's a shitshow’
   </blockquote>
   <blockquote>
      ‘...I am convinced that handing a bunch of middle-manager level engineers
      AI tools, with no clear definitive plans, no clear definitive checks
      and balances, and no clear intended outcomes, is why Uber blasted through
      its AI budget in 4 months instead of 12 and Amazon cut off half of
      engineering middle management from it....’
   </blockquote>
   <blockquote>
      ‘I've been in the industry for 13 years, I've never felt as hopeless as
      I have in the past two years. I feel like AI has been a tool for senior
      leadership to become openly hostile to their employees. ... I actually
      ended up leaving the company as there was SO MUCH political infighting at
      the company. People who were leaning into AI systems and shipping faster
      were getting promoted, but if you were to actually ask them if they
      understood the code itself, they would go back to an AI to come up with
      a response. It got to a point where it was so bad that I took a job with
      a SEVERE pay cut but who genuinely seem to respect their engineers, but
      even here they are leaning heavily into AI.’
   </blockquote>
   <blockquote>
      ‘...the worst is, now leadership become more stupid. They just have insane
      expectations.’
   </blockquote>
   <blockquote>
      ‘It's especially frustrating when business leaders who haven't looked at
      a line of code in their life are hyping it up constantly and asking people
      what their “wow moments” have been with AI recently like it's all upside.
      No mention of tradeoffs, no mention of inefficiencies from multitasking,
      scope creep, misunderstandings and arguments with the agent, etc. At least
      until the cost catches up and we start getting significantly limited again,
      then I'm sure the narrative will shift.’
   </blockquote>
</details>

It was not uncommon for respondents to describe their bosses as in the grip of '**AI psychosis**', a metaphor that frames their expectations as delusional, rather than just a little out of touch. To make matters worse, some respondents felt that part of the dream management has for AI is to be able to get by with fewer employees.

> *'I think it's more than the AI Psychosis, it's the CEO got the psychosis, promised unrealistic productivity outputs to our owner, and now is now threatening to fire engineers if they aren't able to deliver—worse, warning them the will not be able to find another job, once he fires them. I've never felt such a toxic loss of agency as this “Revolution.”'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘Worst thing is the pressure from management to vibe code everything as
      fast as possible and not read the code. AI as a tool is really cool, but
      management AI psychosis makes me thing about changing profession at least
      once a week.’
   </blockquote>
   <blockquote>
      ‘Unreasonable expectations from leadership. Total AI psychosis. Complete
      misunderstanding and disregard of requirements management. All this while
      claiming to have 20+ years of experience in project management.’
   </blockquote>
</details>

Other research into developer well-being suggests clashes with management and leadership are not uncommon in the age of AI. Devographic's [State of Devs (2026)](https://state-of-devs-2026.onrender.com/en-US/workplace/#workplace_difficulties) report found the biggest workplace issue developers reported that year was poor management, and developers with poor managers were more likely to be unhappy with their job.

Bosses who have unrealistic or delusional ideas about what is possible with AI put the well-being of their employees at risk. A review of the psychological literature on leadership and employee well-being found that, when leaders are inconsiderate, unsupportive or **unclear in their expectations**, job satisfaction is lower and the risk of stress, burnout and anxiety is higher ([Skakon et al., 2010](https://www.tandfonline.com/doi/full/10.1080/02678373.2010.495262?needAccess=true#abstract)).

### Ethics and Existential Concerns

For some, the insecurity brought about by AI extended beyond its impact on their work and profession, creating a general and pervasive atmosphere of uncertainty about society and what it will look like in the future.

> *'I think the end of the world is around the corner every day.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I've recently started calling agent-written code 'plastic'. It's
      overly abundant, generally low quality, can be created for pretty
      much any purpose, and it's horrible for the planet. It has its uses,
      but it's scaring me to see people building 'plastic skyscrapers' out
      of AI slop. Usually you'd use something more structurally sound, right?’
   </blockquote>
</details>


Respondents worried about: the consequences for our infrastructure of building software on a bog of AI slop, what happens to the economy and the people that depend on it if the AI bubble bursts, the impact of the proliferation of AI on the climate, erosion of the concept of intellectual property to provide AI models with more training data, and the exacerbation of existing inequalities in wealth and power. These concerns left some feeling morally conflicted about their own AI use.

> *‘I'm very conflicted on the ethical and environmental aspects of AI use. In some ways using AI feels like it might be the morally wrong position. The environmental impacts are real, training was done on content without consent or compensation. I know the technology has some utility, but at what cost?’*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I'm extremely conflicted on using AI morally but I cannot
      dispute the productivity gains, and it's for the sake of my
      career that I continue using it. Admittedly it has been a lot of
      fun in ways I didn't expect, but it's been an internal dilemma.’
   </blockquote>
   <blockquote>
      ‘This productivity isn't worth the cost to our society or our future.’
   </blockquote>
   <blockquote>
      ‘...I haven't even started talking about the moral/ethical/environmental
      implications of that stuff. I feel bad using AI and I don't want to keep
      doing things this way. I'm tired, boss.’
   </blockquote>
</details>

Succumbing to pressure to use AI despite it running counter to one’s values constitutes another instance of **value misalignment**. Multiple studies ([Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)) have shown that value misalignment can lead to feelings of cynicism, indifference and meaninglessness in work.
_(For more on the phenomenon of value misalignment and its psychological consequences, see [section 4](#value-shift-in-the-tech-industry).)_

### Navigating the Transition

Respondents sometimes described their strategies for facing up to the uncertainty and insecurity brought about by the sudden arrival of AI. Some coped through *acceptance*, focussing on changing the difficulties brought about by AI coding that they control instead of fighting to reject AI wholesale.

> *'Accepting the creep in of mediocrity in software. There's no way around this, probably this will change in the future. But way too many junior devs/below average senior devs have the PR machine now and you literally can't fight it. So let it go. Make your boundaries clear with your TL or Manager. You can't review slop, so say it for what it is.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I don't think we should worry about skills diminishing. If a skill truly
      matters, it won't stop mattering. If we find that a skill no longer impacts
      outcomes at all, then perhaps it didn't matter in the first place.’
   </blockquote>
</details>

Some had a hopeful, '*wait and see*' attitude, concluding that it's too early to tell the effect AI will have on the development landscape, and having faith that we will find healthy ways of working with it.

> *'We're in a phase transition. It'll get sorted.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I hope that it gets better.’
   </blockquote>
</details>

Some tried to focus on the positives, while at the same time allowing themselves to feel sad and angry about the negatives.

> *'I mourn the old days. I've adapted and I'm glad I did, for my own peace of mind. And there is actual joy in accomplishing things I couldn't before. But it's not a universally positive experience either.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘AI pretty much destroyed my previous business which was the hardest part
      for me. I went through a period of intense mourning where I resented AI,
      but have now embraced it to my advantage. I still hold some of that resentment,
      but realise holding on to the past is worse. A positive is that I can now
      use AI to earn twice as much, in half the time. I've picked up several
      new hobbies and spend more time with family, sleep better and generally
      have more energy.’
   </blockquote>
</details>

Several emphasised the value of staying curious and alert for new opportunities and new skills they can develop to adapt to the post AI landscape. For example, experimenting with tools for working with AI, or focusing on broader topics like architecture and security.

> *'...I feel it's too early to assess given something new and emergent is definitely forming within the practice. If I was stepping back and just pulling the slot-machine wheel, I'd almost certainly be at risk of falling into a cognitive debt hole. But it's kind of like it's always been* — *curious and disciplined mind was always finding ways to use whatever the environment was to outsmart the environment. This feels like just an environment shift (a bloody exciting one at that)\!'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘...Code is now cheap (to create at least). Now the focus is on
      architecture, security, and taste over time. The people who are able
      to adapt to this newest abstraction layer will be the best suited for
      the industry going forward. I think. We'll see...’
   </blockquote>
   <blockquote>
      ‘It's odd. I feel like the cognitive load is higher with AI for sure, and some
      of the 'joy of coding' is gone, but it does open the door for different
      possibilities, so it's not all bad. If anything, the way individual companies
      rely on AI is most of the issue with it. It is a tool.’
   </blockquote>
</details>

Finally, people who had worked in software for a long time took comfort from their experience of previous disruptive innovations, framing AI as just another tool developers will learn to adapt to, rather than a threat to the profession and to programmers' identities.

> *'In the long term, I don't think AI will replace software engineers, like everybody is inclined to think. It’s just another tool, like Intellisense once was. But this tool had the biggest impact on the IT world yet, in my humble opinion.'*

<details>
   <summary>More quotes</summary>
   <blockquote>
      ‘I've adapted many times over my 34 year career. I see the value of AI
      in my work, but I was quick to remember there are no silver bullets. AI
      is just going to settle in to being yet another tool in my toolbox.
      Sometimes I learn cool new things. But other times I'm saying, “dude,
      what are you thinking?”.’
   </blockquote>
   <blockquote>
      ‘Very experienced developer here. To some degree, this is “just another
      tool”. Yes it changes what programming looks like - so did high level
      languages, the web, FP, etc. It also feels like this is different.
      One thing I spend time on these days is the meta-work -- refining my
      strategy of working with AI to improve efficiency or proficiency ...
      I think that is part of what keeps us sharp and in control as top
      developers. Don't just use the tools, write the tools!’
   </blockquote>
</details>

---

## Discussion

In some ways, AI had a positive impact on developer well-being. Developers found renewed creativity, motivation and excitement in programming. They became more confident working across unfamiliar domains. They moved forward with projects they previously lacked the time and bandwidth to pursue.

However, the majority of well-being impacts discussed were negative. There were three main pathways through which these negative impacts occurred: through the interaction between AI and the dominant tech industry culture, through the interaction between AI and our human psychology, and through the impact of AI on developers’ sense of identity. I will discuss each of these pathways in turn, and make recommendations for how to respond to them. Disrupting these pathways may help us move towards a landscape in which developers are free to explore whether and how AI could have positive effects on their well-being, without suffering so many negatives.

### AI Coding and Industry Culture

Many of the ways in which the rise of AI coding negatively impacted developer well-being could be attributed to its interaction with broader cultural attitudes towards productivity, i.e., the ratio of goods or services produced to resources (time, people, money etc.) required to produce them.

Developers' described their working culture as one in which productivity is highly valued. In this cultural context, AI tended to be valued because it enables developers to produce a greater quantity of output (code, PRs, features etc.) in the same period of time. Developers were incentivised to use AI as a means of achieving the goal of increased output — sometimes implicitly, through expectations that are unattainable without it, and sometimes explicitly through usage quotas and leaderboards. This attitude towards AI coding was the source of many of its negative well-being impacts:

* Pressure to produce more, faster, made work more demanding and led to conflicting job demands (e.g., to maintain quality while producing more output than it is possible to meaningfully review). On top of this, developers feared they could be fired for failing to keep up with these increased demands. High job demands, conflicting job demands, and job insecurity are all big risk factors for stress and burnout ([Schmidt et al., 2012](https://www-tandfonline-com.eux.idm.oclc.org/doi/full/10.1080/1359432X.2012.711523#d1e316), [Lee et al., 2024](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S1029313223000775?via%3Dihub) [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).
* Pressure to use AI to keep up with productivity demands undermined developers' agency and autonomy (i.e., their freedom to choose how to approach work). Decreasing agency and autonomy increases the risk of stress and burnout, particularly in high-responsibility roles like software development (see [Karasek, 1979](https://www.jstor.org/stable/2392498?origin=crossref), for the origin of this theory).
* Developers became anxious about how their own productivity gains with AI compared to others’. They described working to the point of exhaustion to remain competitive, feelings of inadequacy, like they are constantly falling behind their peers and new developments in the field, and a stressful preoccupation with maximising output from every available minute and token.
* Developers described not having the time to engage with AI in ways that are conducive to deep learning. This made work less rewarding, and undermined their sense of competence and value to others — all factors which increase the likelihood of burnout ([Demerouti et al., 2001](https://doi.apa.org/doi/10.1037/0021-9010.86.3.499), [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)).
* Developers described having neither the time nor the capacity to review and comprehend all the code being added to their codebases. Some were anxious about their team's ability to respond to bugs and vulnerabilities. Those that do try to read and comprehend it risk 'AI brainfry' from the cognitive demandingness of the task ([Chepurin & Turner, 2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)).
* Finally, pressure to be more productive with AI left some developers feeling the priorities of the wider tech industry no longer align with their own personal values (e.g., making well-designed software, being part of a community solving problems with code). When employees' values are misaligned with their employers', cynicism, meaninglessness, workplace conflict, stress and burnout may result ([Hossli et al., 2024](https://www.ssoar.info/ssoar/bitstream/handle/document/108559/ssoar-2025-3-hossli_et_al-On_the_importance_of_congruence.pdf?sequence=1), [Leiter and Maslach, 1999](https://pubmed.ncbi.nlm.nih.gov/10621016/); [Mehjabin et al, 2026](https://arxiv.org/html/2609.19556v1#S3)).

It is safe to assume companies want to produce products and services that people will pay for at a competitive rate. By making it possible to ship more code, faster, the rise of AI coding demonstrates that cultural value systems focussed solely on output quantity — and using AI to increase output quantity — may be too restrictive to sustainably achieve this goal.

Pushing developers to ship more, faster, without taking time to understand how this impacts their well-being and their work, pushes them towards stress, unhappiness and burnout. In turn, they become less motivated, less efficient, and more likely to quit altogether, taking their expertise and product-specific knowledge with them ([Graziotin et al., 2017](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3084226.3084242); [Graziotin et al., 2015](https://peerj.com/articles/cs-18/); [Maslach, 2003](https://www-annualreviews-org.eux.idm.oclc.org/docserver/fulltext/psych/52/1/annurev.psych.52.1.397.pdf?expires=1797350988&id=id&accname=ar-371202&checksum=8270C2D6BAD251AA310DC562981922BD); [Maslach et al., 2001](https://www-annualreviews-org.eux.idm.oclc.org/content/journals/10.1146/annurev.psych.52.1.397)). It also pushes developers to ship code they do not understand. Research suggests nearly two thirds of teams now have moderate to significant amounts of production code nobody understands ([Sourcegraph, 2026](https://sourcegraph.com/resources/whitepapers/big-code-report-2026)). This increases the risk of bugs, vulnerabilities and poor design implementations that impact customer experience ([Jyn, 2026](https://jyn.dev/open-source-is-about-interface-design/)).

If your role entails management or leadership, you are in a position to broaden your organisation’s cultural value system, avoiding a narrow focus on output volume that threatens developer well-being and, with it, your organisation’s ability to sustainably produce quality products and services. Here are some recommendations for achieving this.

#### Do not mandate AI use

Giving developers the autonomy to choose whether, how and how much to integrate AI into their workflows enables them to work in ways they find the most effective given their working style, expertise and personal preferences. In high responsibility roles, autonomy increases job satisfaction and protects against burnout.

#### Avoid restrictive metrics for assessing performance

Measures that focus exclusively on AI usage and output quantity might incentivise developers to ship more code, but they
do not necessarily incentivise ways of working that are creative, enjoyable, encourage skill development or add value to
the product.

Try a broader focus, for example, including measures of developer retention, burnout, user trust, and code stability and
security.

Whatever metrics you use, make time to reflect and explore what they are actually optimising for, and whether this is
helping or undermining the team/companies’ broader goals.

Finally, be mindful that there are tradeoffs when choosing which measures to prioritise, for example, pursuing
production speed may lead to a decline in production quality, and expecting developers to achieve both may push them
towards stress and burnout.

#### Encourage open discussion and reflection

Create space for honest and open conversations about the impacts of AI coding, in which hierarchy is disregarded and people are free to question and seek justification for existing practices. This could improve developer well-being because it entails valuing and respecting them for their expertise on what is and isn’t realistically achievable with AI. It allows developers to see they are not alone in their anxieties about AI coding. Finally, it creates opportunities to collaborate on working practices that are effective, achievable, rewarding and sustainable in the post-AI landscape.

#### Be alert to value capture

If you are a developer working in a culture that valourises productivity, try not to lose sight of your own sense of what is meaningful or valuable about your work. In his book ‘The Score’, philosopher Thi [Nguyen (2026)](https://www.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975) describes a phenomenon he calls ‘**value capture**’: when we come to judge our own value against overly simplified institutional systems, to the neglect of our own richer, more complex personal value systems. This can hollow out activities we once enjoyed, making their pursuit feel meaningless. For example, Nguyen describes finding joy in how it feels in his body when he climbs. But the more he engages with the sport, the more he becomes fixated on climbing routes with higher and higher community difficulty rankings. This ultimately makes climbing frustrating and joyless, because he forgets to focus on what he found joyful about it in the first place: how it feels.

There is a risk that the cultural emphasis on AI-driven productivity might make you come to see your own worth in terms of how much more output you can produce with AI, neglecting aspects of the work you used to find meaningful and joyful. In the [final section](#ai-coding-and-identity) of the discussion, I give 3 prompts for identifying and pursuing the things you personally value about being a developer and how to continue to pursue them despite the changes brought about by AI.

---

### AI Coding and Psychology

Some negative effects of AI coding on well-being were consequences of how AI interacts with the limitations and tendencies of the human mind. Respondents described new ‘pathologies’ of the mind-in-interaction-with-AI, from AI psychosis and AI mania, to AI brainfry and prompt addiction. To reduce these negative impacts, we need to make our practices for working with AI more compatible with human psychology. Here are some ways in which AI creates problems for the human mind, and recommendations for how to adapt to them.

#### Manage exposure to AI output

AI output is verbose, can contain hard-to-spot errors, and may not follow a process of reasoning that is intuitive to
humans. This makes working with it cognitively demanding, putting developers at risk of fatigue and AI brainfry.

One way to reduce the risk is to be mindful of how much AI output you engage with in a working day. Approaches to this
could include restricting automated/programmatic creation of PRs/issues and restricting the number of PRs that can be
opened at a time.

Our work affects others, so it is also important to be mindful about how much AI output we make our colleagues and
collaborators engage with. Possible approaches to this include signing [the Contributor
Pledge](https://contributorpledge.com/) (a set of guidelines for respecting people’s time and capacity when contributing
to their projects), and avoiding agent use for tasks like issue discussion, where economy of information is important.

#### Normalise breaks while agents are running

Agentic responses take time to compute, and developers are often tempted to start multiple tasks in parallel while
waiting for a response to [avoid the perception that they are not working](https://xkcd.com/303/). There are limitations
to how many tasks the human brain can juggle effectively at the same time ([APA,
2006](https://www.apa.org/topics/research/multitasking)), and running multiple agents in parallel seems to be a key
ingredient in AI brainfry ([Chepurin & Turner,
2026](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)).

This could be avoided if companies encourage a cultural shift in working practices. Companies could normalise spending
time on non-work tasks and taking longer or more frequent breaks during office hours, or give developers more freedom to
work from home. This would liberate developers from the dilemma of ‘sit idle and feel guilty’ or ‘start a new process
and risk brainfry’. Developers could instead choose to use their agent downtime to complete cognitively undemanding
tasks that impinge on their free time, like household chores. Alternatively, they could engage in activities that are
actively restorative rather than mentally draining, like a social lunch outside the office, exercise, or time in nature.

#### Protect yourself against prompt addiction

Agents produce exciting output, but unpredictably. The human brain is sensitive to unpredictable rewards, so it can be
hard for developers to stop prompting and switch off. This puts them at risk of burnout.

Watch for signs of prompt addiction in yourself and others, particularly during initial adoption when the initial
excitement of seeing what AI can do appears to make the risk more acute. Pay attention to how many hours you are working
each day. Consider keeping agents off your phone, reducing the temptation to prompt outside working hours.

#### Remember that learning takes friction

Getting stuck on a problem can generate unpleasant feelings of friction. AI can remove that friction. However, friction
aids deep and transformative learning ([Neve et al.,
2020](https://www-tandfonline-com.eux.idm.oclc.org/doi/pdf/10.1080/14739879.2020.1819170?needAccess=true)). Developers
are relying on AI more when they are stuck, becoming less accustomed to friction, struggling to gain a deep
understanding of the problems they encounter, and feeling inadequate and disempowered as a consequence.

One way to escape this cycle and find ways to learn and grow despite the temptation to reach for AI is to teach others.
Informal mentoring and assistance helps developers consolidate their programming skills, and feel rewarded and connected
to others ([Feng et al., 2024a](https://dl-acm-org.eux.idm.oclc.org/doi/10.1145/3540250.3549167);
[2024b](https://www-sciencedirect-com.eux.idm.oclc.org/science/article/pii/S0950584924000752)). It may be needed now
more than ever, as junior developers’ reported struggling to find opportunities for human mentorship in the post AI-era.

---

### AI Coding and Identity

Finally, AI coding negatively impacted developer well-being through its effects on identity. With AI, it is possible to build without writing or fully understanding code — skills that were once essential to the role. This threatened developers’ identity, leaving them wondering [what it means to be a developer anymore](https://ky.fyi/posts/ai-burnout), what they will be valued and esteemed for in the post-AI world, and whether the role as they know it will continue to exist. This led to profound feelings of loss, reduced self-worth, detachment from work, and meaninglessness. These feelings were particularly acute among developers who found joy and purpose in the process of writing and solving problems with code.

Professor of organisational behaviour Jennifer [Petriglieri (2011)](https://www.jstor.org/stable/41318089?seq=1) identified one of the most effective responses to identity threat as emphasising what is *positively distinct* about the threatened identity, i.e. what remains valuable about it despite the threat. This suggests developers can meet the challenge of AI identity threat by introspecting on the aspects of work that they find meaning and value in, and identifying roles in which these continue to be valuable to others. If you are a developer, try asking yourself the following:

1. Do you value proximity to the code? The process of writing and solving problems with code? Low-level programming? If so, it might be damaging for you to be in a role where AI comes between you and the code. Consider fields like embedded systems, where intimate and low-level knowledge of the code is valued. Look for communities and events that share these passions with you and know that they are important regardless of the wider tech industry’s current focus on using agents to work at higher levels of abstraction.
2. Are you motivated by seeing your ideas come to life? Do you enjoy architecting, planning, and systems-level thinking? Then you might find joy in roles that allow you to use agents to build rapidly and work across multiple, unfamiliar domains. You should also be mindful of whether the speed and quality of your output is creating code review burdens for others.
3. Do you find meaning in managing, mentoring, teaching and collaborating with others? Then roles that involve interacting with and via agents may be unrewarding for you. Look for opportunities to work with other humans. Community and developer relations, mentorship and advocacy roles may be more important than ever in the face of the changes wrought by AI.

If you are a manager, take time to find out what the members of your team value, and make sure no one is left in a role that is especially draining for them given their identity and values.

---

### Limitations

There are some limitations to bear in mind when using this report to draw general conclusions about the state of developer mental health in the age of AI.

Firstly, the topic of the survey was AI and mental health. People experiencing effects of AI coding on their mental health — both positive and negative — may have been more likely to fill out the survey and to respond to the free text question asking for their thoughts. This means that the views of developers who feel neutral about the impact of AI on their mental health may not be as well represented in this report as those of developers who feel strongly about it.

Secondly, survey questions were presented in the same order for all participants, with the free text question at the end after respondents had seen all of the other survey questions. This means that the topics developers chose to discuss were likely shaped by the topics of the preceding survey questions (you can read the survey questions in full in the [appendix](#appendix-ai-coding-and-mental-health-survey-questions)).

Thirdly, on August 14th, Syntax released a [YouTube video](https://www.youtube.com/watch?v=iPUn1Fnfn0k&t=76s) discussing the results of the survey so far. This also featured discussion by the researchers Scott Tolinski and Miranda Heath, an interview with a psychologist, and interviews with developers regarding their views on AI coding and mental health. The video linked to the survey and invited viewers to take part. This means that responses to the survey after the release of the YouTube video may have been influenced by the topics discussed in the video. For example, in the video, the analogy of a slot machine is used to talk about the potentially addictive effects of prompting. Responses after the release of the video often drew on this slot machine analogy.

Finally, since survey respondents were most likely web developers based in the US and Western Europe, the experiences of developers outside this group may not be as well represented in this report.

---

## References

- Adorno, T  (1991) Free Time. In Bernstein, J. (Ed.) *The culture industry: Selected essays on mass culture* (pp. 162–170). Routledge. [https\://philpapers.org/rec/ADOFT](https://philpapers.org/rec/ADOFT)
- American Psychological Association. (n.d.). Flow. In *APA dictionary of psychology*. Retrieved November 24, 2026, from [https\://dictionary.apa.org/flow](https://dictionary.apa.org/flow)
- American Psychological Association. (2006). Multitasking: Switching costs. Retrieved November 18, 2026, from [https\://www\.apa.org/topics/research/multitasking](https://www.apa.org/topics/research/multitasking)
- Barton, K. R., Yazdani, A., Ayer, N., Kalvapalle, S., Brown, S., Stapleton, J., Brown, D. G., & Harrigan, K. A. (2017) The effect of losses disguised as wins and near misses in electronic gaming machines: A systematic review. *Journal of Gambling Studies*, *33*(4), 1241–1260. [https\://doi.org/10.1007/s10899-017-9688-0](https://doi.org/10.1007/s10899-017-9688-0).
- Bedard, J., Kropp, M., Tsu, M., Karaman, O. T., Hawes, J., & Kellerman, G. R. (2026). When using AI leads to “brain fry”. *Harvard Business Review*. Retrieved November 24, 2026, from [https\://hbr.org/2026/03/when-using-ai-leads-to-brain-fry](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)
- Boustedt, J., Eckerdal, A., McCartney, R., Moström, J. E., Ratcliffe, M., Sanders, K., & Zander, C. (2007). Threshold concepts in computer science: Do they exist and are they useful? *Proceedings of the 38th SIGCSE Technical Symposium on Computer Science Education*, 504–508. [https\://doi.org/10.1145/1227310.1227482](https://doi.org/10.1145/1227310.1227482)
- Brynjolfsson, E., Chandar, B., & Chen, R. (2026). Canaries in the coal mine? Six facts about the recent employment effects of artificial intelligence. *Stanford Digital Economy Lab*. Retrieved November 25, 2026, from [https\://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/)
- Chepurin, I. & Turner, T. (2026). AI-assisted engineers are burning out, is this fine? *Evil Martians*. Retrieved November 24, 2026, from [https\://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine](https://evilmartians.com/chronicles/ai-assisted-engineers-are-burning-out-is-this-fine)
- Demerouti, E., Bakker, A. B., Nachreiner, F., & Schaufeli, W. B. (2001). The job demands-resources model of burnout. *Journal of Applied Psychology, 86*(3), 499–512. [https\://doi.org/10.1037/0021-9010.86.3.499](https://doi.org/10.1037/0021-9010.86.3.499)
- Department for Science, Innovation and Technology (2026). A snapshot of entry-level hiring in the UK. Retrieved November 25, 2026, from [https\://www\.gov.uk/government/publications/entry-level-hiring-in-the-uk-a-snapshot/a-snapshot-of-entry-level-hiring-in-the-uk](https://www.gov.uk/government/publications/entry-level-hiring-in-the-uk-a-snapshot/a-snapshot-of-entry-level-hiring-in-the-uk)
- Devographics (2026). *The State of Devs 2026*. [https\://state-of-devs-2026.onrender.com/en-US/](https://state-of-devs-2026.onrender.com/en-US/)
- @francedot (2026). Vibe coding paralysis: When infinite productivity breaks your brain. *X*. Retrieved November 24, 2026, from [https\://x.com/francedot/status/2017858253439345092](https://x.com/francedot/status/2017858253439345092)
- Feng, Z., Kimura, K., Trinkenreich, B., Sarma, A., & Steinmacher, I. (2024). Guiding the way: A systematic literature review on mentoring practices in open source software projects. *Information and Software Technology*, *171*, 107470\. [https\://doi.org/10.1016/j.infsof.2024.107470](https://doi.org/10.1016/j.infsof.2024.107470)
- Feng, Z., Steinmacher, I., Gerosa, M., Menezes, T., Serebrenik, A., Milewicz, R., & Sarma, A. (2025). The Multifaceted Nature of Mentoring in OSS: Strategies, Qualities, and Ideal Outcomes. *2025 IEEE/ACM 18th International Conference on Cooperative and Human Aspects of Software Engineering (CHASE)*, 203–214. [https\://doi.org/10.1109/CHASE66643.2025.00031](https://doi.org/10.1109/CHASE66643.2025.00031)
- Frenk, J., Chen, L., Bhutta, Z. A., Cohen, J., Crisp, N., Evans, T., Fineberg, H., Garcia, P., Ke, Y., Kelley, P., Kistnasamy, B., Meleis, A., Naylor, D., Pablos-Mendez, A., Reddy, S., Scrimshaw, S., Sepulveda, J., Serwadda, D., & Zurayk, H. (2010). Health professionals for a new century: Transforming education to strengthen health systems in an interdependent world. *The Lancet*, *376*(9756), 1923–1958. [https\://doi.org/10.1016/S0140-6736(10)61854-5](https://doi.org/10.1016/S0140-6736\(10\)61854-5)
- Graziotin, D., Fagerholm, F., Wang, X., & Abrahamsson, P. (2017). On the unhappiness of software developers. In Proceedings of the 21st International Conference on Evaluation and Assessment in Software Engineering (EASE '17). *Association for Computing Machinery*, 324–333. [https\://doi-org.eux.idm.oclc.org/10.1145/3084226.3084242](https://doi-org.eux.idm.oclc.org/10.1145/3084226.3084242)
- Graziotin D, Wang X, & Abrahamsson P. (2015). How do you feel, developer? An explanatory theory of the impact of affects on programming performance. *PeerJ Computer Science,* 1:e18. [https\://doi.org/10.7717/peerj-cs.18](https://doi.org/10.7717/peerj-cs.18)
- Hossli, N., Natter, M., & Algesheimer, R. (2024). On the importance of congruence between personal and work values; How value incongruence affects job satisfaction: A multiple mediation model. *International Journal of Wellbeing*, *14*(3), 1–18. [https\://doi.org/10.5502/ijw.v14i3.2905](https://doi.org/10.5502/ijw.v14i3.2905)
- jyn. (2026). *Open Source is about design work*. Jyn.dev. Retrieved 15 December 2026, from https\://jyn.dev/open-source-is-about-interface-design/
- Karasek, R. A. (1979). Job demands, job decision latitude, and mental strain: Implications for job redesign. *Administrative Science Quarterly*, *24*(2), 285–308. [https\://doi.org/10.2307/2392498](https://doi.org/10.2307/2392498)
- Khan, I. A., Brinkman, W. P. & Hierons, R. M. (2011) Do moods affect programmers’ debug performance?. *Cognition, Technology and Work,* *13*, 245–258. [https\://doi.org/10.1007/s10111-010-0164-1](https://doi.org/10.1007/s10111-010-0164-1)
- Lee, M. C. C., Sim, B. Y. H., & Tuckey, M. R. (2024). Comparing effects of toxic leadership and team social support on job insecurity, role ambiguity, work engagement, and job performance: A multilevel mediational perspective. *Asia Pacific Management Review*, *29*(1), 115-126, [https\://doi.org/10.1016/j.apmrv.2023.09.002](https://doi.org/10.1016/j.apmrv.2023.09.002)
- Leiter, M. P, & Maslach, C. (1999). Six areas of worklife: A model of the organizational context of burnout. Journal of Health and Human Services Administration, 21(4), 472-489. [https\://pubmed.ncbi.nlm.nih.gov/10621016/](https://pubmed.ncbi.nlm.nih.gov/10621016/)
- Maslach, C., Schaufeli, W.B, & Leiter, M.P. (2001). Job Burnout. *Annual Review of Psychology* *52*, 397–422. [https\://doi-org.eux.idm.oclc.org/10.1146/annurev.psych.52.1.397](https://doi-org.eux.idm.oclc.org/10.1146/annurev.psych.52.1.397)
- Maslach, C. (2003). Job Burnout: New Directions in Research and Intervention. Current Directions in Psychological Science, 12(5), 189–192. [https\://doi.org/10.1111/1467-8721.01258](https://doi.org/10.1111/1467-8721.01258)
- McSkimming, B. M., Mackay, S., & Decker, A. (2023). Identification of Threshold Concepts for Intermediate Computer Science Students. *2023 IEEE Frontiers in Education Conference (FIE)*, 1–5. [https\://doi.org/10.1109/FIE58773.2023.10343211](https://doi.org/10.1109/FIE58773.2023.10343211)
- Meyer, J., & Land, R. (2006). Overcoming barriers to student understanding: Threshold concepts and troublesome knowledge. *Routledge*.
- Montes, C. M., & Khojah, R. (2025). Emotional strain and frustration in LLM interactions in software engineering. In Proceedings of the 29th International Conference on Evaluation and Assessment in Software Engineering (EASE '25), *Association for Computing Machinery*, 193–204. [https\://doi-org.eux.idm.oclc.org/10.1145/3756681.3756951](https://doi-org.eux.idm.oclc.org/10.1145/3756681.3756951)
- Neve, H., Hanks, S., Heath, M. & Smith, W. (2020). ‘Today’s shook me up a lot inside…it’s definitely changed me’: Emotional responses and transformative learning through working with disadvantaged communities. *Education for Primary Care, 31*(6), 358–364. [https\://doi-org.eux.idm.oclc.org/10.1080/14739879.2020.1819170](https://doi-org.eux.idm.oclc.org/10.1080/14739879.2020.1819170)
- Nguyen, C. T. (2026). *The Score*. Penguin. [https\://www\.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975](https://www.penguin.co.uk/books/457380/the-score-by-nguyen-c-thi/9780241653975)
- Palmer, L., Ferrari, M. A., & Clark, L. (2024). The near-miss effect in online slot machine gambling: A series of conceptual replications. *Psychology of Addictive Behaviors, 38*(6), 716–727. [https\://doi.org/10.1037/adb0000999](https://doi.org/10.1037/adb0000999)
- Petriglieri, J. L. (2011). Under threat: Responses to and the consequences of threats to individuals’ identities. *The Academy of Management Review*, *36*(4), 641–662. [https\://doi.org/10.5465/amr.2009.0087](https://doi.org/10.5465/amr.2009.0087)
- Schmidt, S., Roesler, U., Kusserow, T., & Rau, R. (2014). Uncertainty in the workplace: Examining role ambiguity and role conflict, and their link to depression—a meta-analysis. *European Journal of Work and Organizational Psychology*, *23*(1), 91–106. [https\://doi-org.eux.idm.oclc.org/10.1080/1359432X.2012.711523](https://doi-org.eux.idm.oclc.org/10.1080/1359432X.2012.711523)
- Skakon, J., Nielsen, K., Borg, V., & Guzman, J. (2010). Are leaders’ well-being, behaviours and style associated with the affective well-being of their employees? A systematic review of three decades of research. *Work & Stress*, *24*(2), 107–139. [https\://doi.org/10.1080/02678373.2010.495262](https://doi.org/10.1080/02678373.2010.495262)
- Smith, J., & Firth, J. (2011). Qualitative data analysis: The framework approach. *Nurse Researcher*, *18*(2), 52–62. [https\://doi.org/10.7748/nr2011.01.18.2.52.c8284](https://doi.org/10.7748/nr2011.01.18.2.52.c8284)
- Sterud, T., Lunde, L. K., Berg, R., Proper, K. I., & Aanesen, F. (2025) Mental health effects of unemployment and re-employment: A systematic review and meta-analysis of longitudinal studies. *Occupational and Environmental Medicine*, *82*(7), 343–353. [https\://doi.org/10.1136/oemed-2025-110194](https://doi.org/10.1136/oemed-2025-110194)
- Touré-Tillery, M., & Fishbach, A. (2014). How to measure motivation: A guide for the experimental social psychologist. *Social and Personality Psychology Compass*, *8*, 328–341. [https\://doi-org.eux.idm.oclc.org/10.1111/spc3.12110](https://doi-org.eux.idm.oclc.org/10.1111/spc3.12110)

---

## Index

- **ADHD**
  - 3.6. Attention and Focus: AI and ADHD
- **Agency**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - Discussion: AI Coding and Industry Culture
- **AI buck-passing**
  - 3.1. Feeling the Pressure: AI buck-passing
  - Discussion: AI Coding and Psychology
- **AI psychosis**
  - 3.6. Attention and Focus: Prompt Addiction
  - 3.7. Instability and Insecurity: losing control
  - Discussion: AI Coding and Psychology
- **AI brainfry**
  - 3.6. Attention and Focus: Cognitive Overload, Multitasking and Task Switching
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Autism**
  - 3.4. Identity, Meaning and Value: AI Identity Threat
- **Autonomy**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - 3.7. Instability and Insecurity: Losing Control
  - Discussion: AI Coding and Industry Culture
- **Cognitive demand**
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’
  - 3.3. The Changing Nature of Free Time: The Puzzle of Agent Downtime
  - 3.6. Attention and Focus: Cognitive Overload
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Fear of Missing Out (FOMO)**
  - 3.1. Feeling the Pressure: Pressure to use AI
  - Discussion: AI Coding and Industry Culture
- **Flow state**
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’;* *3.5. Working with Less Friction: Friction and Motivation
  - 3.6. Attention and Focus: Cognitive Overload
- **Imposter syndrome**
  - 3.1. Feeling the Pressure: Pressure to be Productive
  - 3.4. Identity, Meaning and Value: AI Identity Threat
- **Job insecurity**
  - 3.7. Instability and Insecurity: Job Insecurity
  - Discussion: AI Coding and Industry Culture
- **Near-miss effect**
  - 3.6. Attention and Focus: Prompt Addiction
- **Outcome-driven motivation**
  - 3.5. Working With Less Friction: Friction and Motivation
  - Discussion: AI Coding and Identity
- **Prompt addiction**
  - 3.6. Attention and Focus: Prompt Addiction, AI and ADHD
  - Discussion: AI Coding and Psychology
- **Productivity culture**
  - 3.1. Feeling the Pressure: In the Grip of Productivity Culture,  Pressure to be Productive, AI Buck-Passing
  - 3.2. The Changing Nature of Work: ‘I’m Tired, Boss’
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.4. Identity, Meaning and Values: A Value Shift in the Tech Industry
  - 3.5. Working with Less Friction: Friction and Learning
  - 3.6. Attention and Focus: Multi-tasking and Task-Switching
  - 3.7. Instability and Insecurity: Job Insecurity, Losing Control
  - Discussion: AI Coding and Industry Culture
- **Process-driven motivation**
  - 3.5. Working With Less Friction: Friction and Motivation
  - Discussion: AI Coding and Identity
- **Role ambiguity**
  - 3.7. Instability and Insecurity: Losing Control
- **Role conflict**
  - 3.1. Feeling the Pressure: Role Conflict
  - Discussion: AI Coding and Industry Culture
- **Self-esteem/self-worth**
  - 3.1. Feeling the Pressure: Pressure to be Productive
  - 3.4. Identity, Meaning and Value: AI Identity Threat
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Identity
- **Task switching**
  - 3.3. The Changing Nature of Free Time: The Puzzle of Agent Downtime
  - 3.6. Attention and Focus: Multitasking and Task Switching
  - Discussion: AI Coding and Psychology
- **Threshold concepts**
  - 3.5. Working with Less Friction: Friction and Learning
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Token anxiety**
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.7. Instability and Insecurity: AI Pricing Insecurity
  - Discussion: AI Coding and Industry Culture
- **Transformative learning**
  - 3.5. Working with Less Friction: Friction and Learning
  - Discussion: AI Coding and Industry Culture
  - Discussion: AI Coding and Psychology
- **Tyranny of possibility**
  - 3.3. The Changing Nature of Free Time: The Tyranny of Possibility
  - 3.6. Attention and Focus: Prompt Addiction
- **Value capture**
  - Discussion: AI Coding and Industry Culture
- **Value misalignment**
  - 3.4. Identity, Meaning and Values: A Value Shift in the Tech Industry
  - 3.7. Instability and Insecurity: Ethics and Existential Concerns
  - Discussion: AI Coding and Industry Culture
- **Variable ratio of reinforcement**
  - 3.6. Attention and Focus: Prompt Addiction
  - Discussion: AI Coding and Psychology

---

## Appendix: AI Coding and Mental Health Survey Questions

1. How often do you find yourself continuing to prompt or 'just one more prompt'-ing past when you meant to stop? (1. never \- 5\. daily)
2. How much genuine enjoyment or flow do you get from coding now compared to before you started using AI heavily? (1. less \- 5\. more)
3. How often do you feel you should be producing more because AI makes it possible, even when you don't want to? (1. never \- 5\. daily)
4. Do you feel your actual coding skills are sharpening, holding steady, or diminishing?❗Note❗1 is sharpening, 5 is diminishing. (1. sharpening \- 5\. diminishing)
5. Has your sleep changed since you started using AI heavily for coding? (later bedtimes, racing thoughts on waking) (1. no changes \- 5\. significant changes)
6. How many coding agents are you typically running at once? \* (1. one \- 5\. five or more)
7. Other thoughts (optional)

