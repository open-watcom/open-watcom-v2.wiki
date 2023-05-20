# Motivation

## History

Watcom was open sourced by Sybase, with the help of SciTech Software, [back in 2002](https://web.archive.org/web/20020701033816/http://www.openwatcom.org/news/status_content.html). Open Watcom is released under the [Sybase Open Watcom Public License version 1.0](https://web.archive.org/web/20030204132104/http://www.openwatcom.org/license_info/open_watcom_lic.html).

## The problem

Unfortunately this license is problematic. The good news is it is considered to be [Open Source](https://opensource.org/license/sybase-php/). The bad news is it is not considered to be Free Software by either the [Free Software Foundation](https://www.gnu.org/licenses/license-list.html#Watcom), [Debian](https://lists.debian.org/debian-legal/2006/07/msg00007.html), or [Fedora](https://fedoraproject.org/wiki/Licensing:Main#Bad_Licenses). This is very unusual: usually Open Source code is Free Software, and vice versa, with the difference between Open Source and Free Software being philosophical.

This can be viewed as a legal or philosophical problem. It is also, immediately, a ‘practical’ problem. To flip it round to a positive: if Linux distributions like Debian and Fedora were to ship Open Watcom, it would increase the number of potential users and contributors.

The major specific problem with the license is the definition of Deploy in clause 1.4. The definition is overly broad and prohibits some private use (without publishing your changes). Moreover, clause 2.2(c) is at the very least annoying, by requiring you to distribute source code for up to twelve months after you stop distributing binaries. This is even if you offered the source code side-by-side with the binaries, back when you distributed the binaries. This is, again, a practical annoyance.

Finally, it has long been recognised that open source [license proliferation](https://opensource.org/proliferation-report/) is bad, due to redundant choice, and unnecessary incompatibilities.

## Prior art

There is prior art for relicensing large open source projects. Both [Mozilla](https://www-archive.mozilla.org/mpl/relicensing-faq.html) (Firefox etc.) and [OpenSSL](https://www.openssl.org/blog/blog/2017/03/22/license/) were relicensed.

Relicensing projects can take years. The basic procedure is that all historical contributors (copyright holders) are tracked down, and contacted. This can be difficult if email addresses were never given, or no longer work. Each contributor is politely asked to relicense their contributions.

If the contributor approves, great.

If not, there are a few options, which aren’t always ideal. The default option is to remove the code. The code can be rewritten, in an original way; the downside being this takes time, especially if somebody contributed a large, or many, changes. Sometimes you might get lucky, in that their contribution has already been removed, or rewritten, with the passage of time. Finally, trivial, few line, bug fixes or typo fixes probably do not meet the [threshold of originality](https://guides.lib.umich.edu/copyrightbasics/copyrightability) for copyright, and so permission may not be required. For example, contributing to GNU Emacs requires assigning your copyright to the Free Software Foundation, but this is generally not required for [contributing fewer than fifteen lines](https://www.gnu.org/software/emacs/manual/html_node/emacs/Copyright-Assignment.html) of code.

# Relicensing

## Non-approaches

SAP bought Sybase in 2010. As such, SAP, and only SAP, can create new versions of the Sybase Open Watcom Public License.

It had initially been hoped that SAP could simply put out a formal statement to “clarify” the license. However, the licence has sufficiently many issues that a [clarification would not be sufficient](https://lists.debian.org/debian-legal/2016/08/msg00001.html).

It had then be hoped that SAP could release a new version of the license. This license would have the issues fixed, perhaps by relabelling an existing common free and open source license. Then, under clause 7 of the license, you could choose to use Open Watcom under the new license. The good news is SAP are willing to help. The bad news is SAP (very reasonably) think that they [can only relicense their own code](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-919153), and specifically not code that others have since contributed to Open Watcom. This is disappointing, but we stress that SAP are being reasonable and moreover helpful, so the situation is annoying but it’s nobody’s fault.

## Required approach

SAP are willing to [relicense their own contributions under the Apache License, v2.0](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-919153). This is still huge, because Sybase/SAP’s code is the original basis for Open Watcom. There is talk of SAP granting addition permissions, possibly the GCC Runtime Library Exception, or maybe more likely the LLVM Exceptions, which reduce the burdens on compiler users when linking against standard library code.

Similarly to the [aforementioned](#prior-art) Mozilla or OpenSSL relicensing, we then need to contact existing contributors, to ask for their permission to relicense their code. As before, the ideal scenario is we can get in touch, and they agree to relicensing.

There is a slight complication, which affects people driving this relicensing project, as opposed to the existing contributors. Namely, SAP (from a legal perspective) would prefer to work from the original Open Watcom v1.0 code, and then re-evolve it, as opposed to starting from the current Open Watcom v1.9/v2.0 code. This makes it all the more helpful to get permission for relicensing. Else, yes, we can remove code (by never adding it in the first place!), or rewrite code; unfortunately, either option makes applying *other* historical changes more complicated, from the perspective of version control conflicts.

## v1.9 versus v2.0

Hopefully relicensing would be embraced by, and beneficial to, both communities. The arguments in favour, such as shipping in mainstream Linux distributions apply equally, both for v1.9 and v2.0.

Version 2.0 was of course forked from v1.9. Hence permission for relicensing (or failing that, having to rewrite lots and lots of code, etc...) is required of v1.x contributors, to be able to relicense v2.0. As said, relicensing v1.9 should also be beneficial on its own merits, for v1.9.

## v1.9 contributors

Full Name, Abbrev.          | nick           | last known e-mail, other contact                  | contributions | contacted + personal approval or notes
--------------------------- | -------------- | ------------------------------------------------- | ------------- | ------------------------------------- 
Michal Necasek              | MichalN        | mnecasek_at_yahoo_point_com, also #watcom on OFTC | 3742          | <ul><li>[x] `TODO`<br />@sskras waiting for the explicit answer on IRC (to screenshot the IRC log)
Jiri Malak                  | @jmalak        | malak_point_jiri_at_gmail_point_com               | 3401          | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-711156)
David Golub                 |                | golubdr_at_gmail_point_com                        | 1355          |
Bart Oldeman                | @bartoldeman   |                                                   | 776           | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-2036638)
Paul S. Person              |                |                                                   | 769           |
Frank Beythien              |                |                                                   | 310           |
Peter C. Chapin             | @pchapin       | PChapin_at_vtc_point_vsc_point_edu                | 242           | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-4832531)
Carl Young                  |                | carlyoung_at_keycomm_point_co_point_uk            | 228           | <ul><li>[ ] `2023-05-20` @sskras sent Carl an e-mail to confirm the address
Leif Ekblad                 | @rdos314       | leif_at_rdos_point_net                            | 167           | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-1039622)
Kendall Bennett             |                |                                                   | 157           |
Dr. Lawrence W. Haynes      |                | (email found via Open Watcom usenet archives)     | 145           | <ul><li>[x] `2023-05-15` emailed by `iainnicol`: responded "I'm all in favor of making the license conditions more free than they are. You certainly have my permission."
Walter Guy-Briscoe? WalterB |                | wbriscoe_at_demon_point_co_point_uk (FQDN's dead) | 135           | <ul><li>[ ] `2023-05-15` @sskras contacted potential account on Twitter and FB on -- unsure if these are correct guesses.  No response as of `2023-05-19`.
Mat Nieuwenhoven            |                |                                                   | 121           |
Christof Meerwald           |                | cmeerw_at_web_point_de                            | 93            |
Bartosz Polednia            |                | bartosz_at_chill_point_com_point_pl               | 72            | <ul><li>[x] `2022-01` was contacted by `MichalN`; Bartosz confirms he approved relicensing then
Roman Trunov                |                |                                                   | 64            |
Hans-Bernhard Broeker       |                |                                                   | 63            |
Vesa Jaaskelainen           |                | vesa_point_jaaskelainen_at_vaisala_point_com      | 63            | <ul><li>[ ] `2023-05-19` e-mail address discovered.  Also should be his SF profile: https://sourceforge.net/u/chaac/profile/
ErnestK                     |                |                                                   | 59            |
Roald Ribe                  |                |                                                   | 46            |
PeterS                      |                |                                                   | 43            |
Jack Troughton, JackT       | @stratvox      |                                                   | 40            | <ul><li>[x] [approval](https://github.com/open-watcom/open-watcom-v2/discussions/271#discussioncomment-2091617)
CharlesL                    |                |                                                   | 30            |
Jim Shaw                    |                | jimshaw_at_iinet_point_net_point_au               | 30            |
Daniel Cletheroe            |                | Daniel_point_Cletheroe_at_gmail_point_com         | 28            | <ul><li>[x] `2022` was contacted by `MichalN`; Daniel approves the change: "Yes sounds good"
Steven Levine               |                |                                                   | 26            |
Jim Buckeyne                |                | jbuckeyne_at_greater_point_net                    | 25            |
Hartmuth Gutsche            |                | hgutsche_at_xplornet_point_com                    | 16            |
Wilton Helm                 |                |                                                   | 16            |
Alexander Kobets            |                | akobets_at_mail_point_ru                          | 15            |
Philipp Diethelm            |                | dip_at_646_point_ch                               | 11            |
Dmitry V. Uvarov            |                | dmitri_point_uvarov_at_gmail_point_com            | 10            |
Jack Schueler               |                |                                                   | 8             |
Bryce Simonds               |                | kfiresun_at_gmail_point_com                       | 5             |
Jan van Wijk                |                |                                                   | 5             |
Johannes Diedrich           |                | JDiedrich_at_t-online_point_de                    | 5             |
StephanL                    |                |                                                   | 5             |
SteveA                      |                |                                                   | 5             |
Gregg Young                 |                | ygk_at_qwest_point_net                            | 4             |
StephenH                    |                |                                                   | 4             |
JavierG                     |                |                                                   | 3             |
Ken Blackburn               |                | KenBlackburn_at_us_point_nc_point_rr_point_com    | 3             |
Lynn McGuire                |                |                                                   | 3             |
Norbert Matzke              |                |                                                   | 3             |
script_daemon               |                |                                                   | 3             |
AxelH                       |                |                                                   | 2             |
DmitryM                     |                |                                                   | 2             |
Mark Overholser, MarkO      |                | watcom_at_markoverholser_point_com                | 2             |
Bob Piskac                  |                | bob_at_pbsoftware_point_com                       | 1             |
David Azarewicz             |                | david_at_88watts_point_net                        | 1             |
Dave Milici, DavidM         |                | davemilici_at_sbcglobal_point_net                 | 1             | <ul><li>[x] tracked by `MichalN`; Dave is positive to relicense

## v2.0-specific contributors

TODO, similar to above