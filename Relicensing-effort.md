# Motivation

## History

Watcom was open sourced by Sybase, with the help of SciTech Software, [back in 2002](https://web.archive.org/web/20020701033816/http://www.openwatcom.org/news/status_content.html). Open Watcom is released under the [Sybase Open Watcom Public License version 1.0](https://web.archive.org/web/20030204132104/http://www.openwatcom.org/license_info/open_watcom_lic.html).

## The problem

Unfortunately this license is problematic. The good news is it is considered to be [Open Source](https://opensource.org/license/sybase-php/). The bad news is it is not considered to be Free Software by either the [Free Software Foundation](https://www.gnu.org/licenses/license-list.html#Watcom), [Debian](https://lists.debian.org/debian-legal/2006/07/msg00007.html), or [Fedora](https://docs.fedoraproject.org/en-US/legal/not-allowed-licenses/). This is very unusual: usually Open Source code is Free Software, and vice versa, with the difference between Open Source and Free Software being philosophical.

This can be viewed as a legal or philosophical problem. It is also, immediately, a ‘practical’ problem. To flip it round to a positive: if Linux distributions like Debian and Fedora were to ship Open Watcom, it would increase the number of potential users and contributors.

The major specific problem with the license is the definition of Deploy in clause 1.4. The definition is overly broad and prohibits some private use (without publishing your changes). Moreover, clause 2.2(c) is at the very least annoying, by requiring you to distribute source code for up to twelve months after you stop distributing binaries. This is even if you offered the source code side-by-side with the binaries, back when you distributed the binaries. This is, again, a practical annoyance.

Finally, it has long been recognised that open source [license proliferation](https://opensource.org/proliferation-report/) is bad, due to redundant choice, and unnecessary incompatibilities. (To be fair to the history of the project: the license which we are relicensing to *didn’t exist* back when Open Watcom was open sourced. And it is only relatively recently that the free and open source communities have coalesced around a limited number of licenses.) 

## Prior art

There is prior art for relicensing large open source projects. Both [Mozilla](https://www-archive.mozilla.org/mpl/relicensing-faq.html) (Firefox etc.) and [OpenSSL](https://www.openssl.org/blog/blog/2017/03/22/license/) were relicensed. [MAME](https://github.com/mamedev/mame/issues/562) as well.

Relicensing projects can take years. The basic procedure is that all historical contributors (copyright holders) are tracked down, and contacted. This can be difficult if email addresses were never given, or no longer work. Each contributor is politely asked to relicense their contributions.

If the contributor approves, great.

If not, there are a few options, which aren’t always ideal. The default option is to remove the code. The code can be rewritten, in an original way; the downside being this takes time, especially if somebody contributed a large, or many, changes. Sometimes you might get lucky, in that their contribution has already been removed, or rewritten, with the passage of time. Finally, trivial, few line, bug fixes or typo fixes probably do not meet the [threshold of originality](https://guides.lib.umich.edu/copyrightbasics/copyrightability) for copyright, and so permission may not be required. For example, contributing to GNU Emacs requires assigning your copyright to the Free Software Foundation, but this is generally not required for [contributing fewer than fifteen lines](https://www.gnu.org/software/emacs/manual/html_node/emacs/Copyright-Assignment.html) of code.

# Relicensing

## Non-approaches

SAP bought Sybase in 2010. As such, SAP, and only SAP, can create new versions of the Sybase Open Watcom Public License.

It had initially been hoped that SAP could simply put out a formal statement to “clarify” the license. However, the license has sufficiently many issues that a [clarification would not be sufficient](https://lists.debian.org/debian-legal/2016/08/msg00001.html).

It had then be hoped that SAP could release a new version of the license. This license would have the issues fixed, perhaps by relabelling an existing common free and open source license. Then, under clause 7 of the license, you could choose to use Open Watcom under the new license. The good news is SAP are willing to help. The bad news is SAP (very reasonably) think that they [can only relicense their own code](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-919153), and specifically not code that others have since contributed to Open Watcom. This is disappointing, but we stress that SAP are being reasonable and moreover helpful, so the situation is annoying but it’s nobody’s fault.

## Required approach

SAP are willing to [relicense their own contributions under the Apache License, v2.0](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-919153). This is still huge, because Sybase/SAP’s code is the original basis for Open Watcom. SAP will likely grant addition permissions, ~~possibly the GCC Runtime Library Exception, or maybe more likely~~ probably the LLVM Exceptions. These additional permissions will reduce the burdens on compiler users when linking against standard library code.

Similarly to the [aforementioned](#prior-art) Mozilla or OpenSSL relicensing, we then need to contact existing contributors, to ask for their permission to relicense their code. As before, the ideal scenario is we can get in touch, and they agree to relicensing.

There is a slight complication, which affects people driving this relicensing project, as opposed to the existing contributors. Namely, SAP (from a legal perspective) would prefer to work from the original Open Watcom v1.0 code, and then re-evolve it, as opposed to starting from the current Open Watcom v1.9/v2.0 code. This makes it all the more helpful to get permission for relicensing. Else, yes, we can remove code (by never adding it in the first place!), or rewrite code; unfortunately, either option makes applying *other* historical changes more complicated, from the perspective of version control conflicts.

## v1.9 versus v2.0

Hopefully relicensing would be embraced by, and beneficial to, both communities. The arguments in favour, such as shipping in mainstream Linux distributions apply equally, both for v1.9 and v2.0.

Version 2.0 was of course forked from v1.9. Hence permission for relicensing (or failing that, having to rewrite lots and lots of code, etc...) is required of v1.x contributors, to be able to relicense v2.0. As said, relicensing v1.9 should also be beneficial on its own merits, for v1.9.

## v1.9 contributors

Michal Necasek (the maintainer of v1.9) has with the help of other people, contacted most contributors to Open Watcom v1.9.

The great news is almost all contributors have been tracked down, and are open to relicensing. There are just a few exceptions. We would love to track these people down, and convince them:

* Bob Piskac—commented out some code. We could revert that commit, and then ifdef 0 or delete the following methods: WWindow::updateAutosize and WWindow::moved and WWindow::resized. Nonetheless, Bob explicitly relicensing wouldn't hurt, if we can contact him. @sskras has emailed a potential email address (May 2023).
* Gregg Young—29 commits to Perforce (v1.9 and branches of), so permission would be useful. (Four of those commits are included in v2.0, so I don't know whether those 25 other commits made it into the main v1.9 branch. Was previously contacted but permission was unclear. @iainnicol is following up (May 2023) to seek permission.
* Ken Blackburn—made two trivial commits (too small to be copyrightable), and one big accidental commit which isn't required. Nonetheless, explicit permission wouldn't hurt, if we can contact him. @sskras has emailed a potential email address (May 2023).
* Victor Tikhonov—code is in a branch of Open Watcom 1.9 (but not Open Watcom v1.9 itself, nor 2.0). So not essential, but for completeness and future proofing, permission wouldn't hurt. Has previously been contacted by MichalN. @iainnicol is following up (May 2023) to seek permission.

## v2.0 contributors

In the table below, we note where people are v1.9 contributors. This isn't to make drama regarding the fork. It is simply because their permission was already required for relicensing v1.9 (and relicensing v1.9 is conversely is required for relicensing v2.0).

People who contributed to v2.0 only were specifically asked about their willingness to relicense under Apache 2.0 *plus the LLVM Exceptions*. Earlier on in the process, there was some uncertainty as to what additional permissions to the Apache license would be granted. But by the time v2.0-specific contributors were approached, there was reasonable certainty that the extra permissions would be the LLVM Exceptions. Regardless, several contributors are pretty relaxed about which specific new (free and open source) license is chosen.

 No. commits | Name                      | Contact/approval status                                                                                                                  
-------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------
 14089       | Jiri Malak                | See Jiří Malák, on next line                                                                                                             
 356         | Jiří Malák                | <ul><li>[x] v1.9 contributor (and v2 maintainer)                                                                                                   
 137         | Jeffrey Armstrong         | <ul><li>[ ] @iainnicol messaged on GitHub                                                                                                                                          
 62          | rdos314                   | See Leif Ekblad, on next line                                                                                                            
 62          | Leif Ekblad               | <ul><li>[x] v1.9 contributor, and [restated approval](https://github.com/open-watcom/open-watcom-v2/discussions/271?sort=new#discussioncomment-1039622)                                                                                                                      
 38          | Michal Necasek            | <ul><li>[x] v1.9 contributor                                                                                                                       
 22          | bmanga                    | See Bruno Manganelli                                                                                                                     
 21          | unknown                   | <ul><li>[x] 20 of these have email addresses jmala@; see Jiří Malák. One is an RDOS related commit confirmed to be by Leif Ekblad; see said row. 
 14          | Peter C. Chapin           | <ul><li>[x] v1.9 contributor (and v2 maintainer)                                                                                                   
 14          | Bruno Manganelli          | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Thanks for the email and the effort you guys are putting behind the re-licensing. [...] I am happy to re-license my contributions under whatever license has been chosen.”                                                                                                                                         
 10          | Peter Chapin              | See Peter C. Chapin                                                                                                                      
 7           | Sam Izzo                  | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “No problem, I'm fine with that. Thanks for your efforts!”                                                                                                                                        
 7           | beketata                  | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 6           | sezero                    | See Ozkan Sezer                                                                                                                                         
 6           | seyko                     | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 6           | Alexander Misel           | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 5           | Tim Hentenaar             | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “I can say that I'm more than happy to consent to my contributions being relicensed under a less restrictive license, hopefully without any undue encumberment.”                                                                                                                                          
 5           | Jeff Armstrong            | See Jeffrey Armstrong                                                                                                                                         
 4           | Wohlstand                 | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “There are SUPER news, I waited this moment for a while! [...] Yes, I agree, and I want license being changed into something more libre to allow legal mixture with a lot of nifty things!”. Also [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-5960101).                                                                                                                                         
 4           | Stas Sergeev              | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 4           | Jonathan Campbell         | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 4           | Jens Staal                | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Yes I am definitely open for relicensing. Good luck!”                                                                                                                                         
 3           | Wayne LaBelle             | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Sounds good to me. I approve re-licencing my contributions. [...] Thanks!”                                                                                                                                         
 3           | Cameron Cawley            | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 3           | Andrei Warkentin          | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Thanks for the write up and all the context. I am easygoing [...]. So I'd be okay with whatever you folks choose to do. Even if the license chosen is something other than what you've listed.”                                                                                                                                        
 2           | Javier Gutiérrez Chamorro | <ul><li>[x] v1.9 contributor, and regardless [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271?sort=new#discussioncomment-5956876)                         
 2           | Charlie Root              | ??????? email bounced. Charlie Root is common FreeBSD alias. Was this one of the normal contributors??? It was a direct commit not a pull request, so maybe it was Jiří Malák or Peter C. Chapin.                                                                                                                                         
 1           | Yvan Janssens             | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | yamori813                 | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Tomasz Konojacki          | <ul><li>[ ] @iainnicol emailed a more recent email address.                                                                                                                                         
 1           | Th3T3chn0G1t              | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/pull/1089#issuecomment-1556050523)
 1           | Steven Levine             | <ul><li>[x] v1.9 contributor                                                                                                                       
 1           | Stefan                    | <ul><li>[x] GitHub username @GateLinker. @iainnicol contacted on Mastodon. Response on 2023-05-21: “Yes, I'm open for everything that helps the open-watcom project. And thanks for your efforts in preparing this step. I totally agree, that relicensing is an improvement for the project and the community.”                                                                                                                                        
 1           | Shiz                      | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Sure, relicensing to Apache 2.0 (with or without LLVM exceptions) is no problem at all for me.”                                                                                                                                         
 1           | Paweł Stankowski          | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Sure, I'd be happy to relicense my contribution to Open Watcom.”                                                                                                                                         
 1           | Ozkan Sezer               | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “My contributions are minor, but yes I am open to relicensing them.”                                                                                                                                         
 1           | OW Contributors           | Almost there. This is a (very large!) subset of Open Watcom v1.9 commits, squashed together, so essentially requires permission from all v1.9 contributors
 1           | Javier                    | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Hello, thanks a lot for this effort. [...] there's no more code of mine left in any Open Watcom branch. Therefore the following is not required. But just in case: I license all my contributions to Open Watcom V2 under the terms of the Apache Software License, version 2.0, with the LLVM exception.”                                                                                                                                         
 1           | James Kruth               | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “I'd be happy to allow my contribution to be relicensed!”                                                                                                                                         
 1           | Jake S. Del Mastro        | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Detlef Riekenberg         | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Detlef                    | See Detlef Riekenberg (same email address so isn't a coincidence)                                                                                                                                         
 1           | Delilah Hoare             | <ul><li>[ ] @iainnicol emailed a more recent email address.                                                                                                                                         
 1           | David Griffith            | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Davide Pisanò             | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Sure, no problem, do what's best for the project.”                                                                                                                                         
 1           | Count_MHM                 | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-5960566)                                                                                                                             
 1           | Christoph Neidahl         | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “I've been checking in on the license situation & relicensing effort every now and then, glad this is starting to come to a close! [...] I'm fine with my contributions being relicensed under that license [Apache 2.0 plus LLVM Exceptions].”                                                                                                                                         
 1           | Christian Groessler       | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Bad Sector                | <ul><li>[x] @iainnicol emailed the address in the git log. Response on 2023-05-21: “Yes, i am fine with relicensing the code i contributed to Open Watcom.”                                                                                                                                         
 1           | Azarien                   | <ul><li>[ ] @iainnicol messaged on GitHub                                                                                                                                         
 1           | Anders Carlsson           | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                          
 1           | Alexander Udovichenko     | <ul><li>[ ] @iainnicol emailed the address in the git log.                                                                                                                                         
