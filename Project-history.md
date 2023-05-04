The history of the Hammurabi Project:

> I started working on this idea back in 2004, when I was a 3L in law school. A friend came to me with a legal question and I realized that even though we live in the information age, it's still really hard to figure out what the law is and how it applies to your situation. I started investigating technologies that could help make legal information more accessible, and I came across [expert systems](https://en.wikipedia.org/wiki/Expert_system). I had an idea for an expert system shell specific to law and my father, a longtime programmer, wrote the first version in 2005. But I was an annoying client and he told me that I'd better go figure out how to take it from there.
>
> So I did, and I expanded on what he built and turned it into a website called Law Underground. The goal was to get people to model legal rules using propositional logic, and then connect all of the rules together into a massive expert system. Cory Doctorow mentioned it on [Boing Boing in 2006](https://boingboing.net/2006/09/11/lawbot-open-expert-s.html), which led to a surge of traffic that fizzled out due to my lack of preparation. I renamed the project Jureeka in 2007. Here's a screenshot circa 2009:
>
>![](https://blog.law.cornell.edu/voxpop/files/2010/06/jureeka_screenshot1.jpg)
>
> In 2007, I stopped practicing law and became a technology consultant, building business rule systems primarily for government agencies. Here are a [couple](https://www.irs.gov/help/ita) of [examples](https://www.coveredca.com/). This real world experience eventually made me realize that propositional logic was not going to cut it and that a more sophisticated representation of the law was required.
>
> So I started devising a domain specific language for legal rules, deciding that rule authors would have to write code and that the project would have to be open source. My initial experiment was in Perl (2011). I then reimplemented it in C# and branded it the [Hammurabi Project](https://github.com/mpoulshock/hammurabi), named after one of the world's first written legal codes. In that version, rules could be written in a shorthand that transpiled to C# (the way CoffeScript transpiles to JavaScript).
>
> In 2013, I wrote an amateurish DSL that resembled Mathematica but was parsed by and executed in C#. I called this [Akkadian](https://github.com/mpoulshock/Akkadian), named after the language that the historic Code of Hammurabi was written in.
>
> Then in 2015, I fell in love with what is now called the Wolfram Language and decided to reimplement the project in it. That effort [can be found here](https://github.com/mpoulshock/HammurabiProject). I also did derivative projects related to [data protection](https://github.com/mpoulshock/DataPrivacyComplianceAPI) and [drone compliance](https://github.com/mpoulshock/hammurabi_for_drones), also in the Wolfram Language.
>
> Then I got burnt out and took a few years off. I had been focused on this concept almost single-mindedly for over a decade and had failed to attract other developers, to create any kind of institutional structure, or to come up with a viable business model. Someone asked to interview me for their book about failure (I declined). At that point, I was forty, and I had had enough.
>
> But the idea wouldn't leave me alone. It's just hauntingly beautiful. So now I'm back with a Python implementation. There are more legal hackers than there were even five years ago, by three or four orders of magnitude. So maybe it will work this time. At a minimum, I've learned a lot over the years and don't want to hoard that knowledge to myself. 
>
> Or maybe I just don't learn.

-- [Michael Poulshock](https://www.linkedin.com/in/mpoulshock/) 