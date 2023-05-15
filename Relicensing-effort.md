# Motivation

## History

Watcom was open sourced by Sybase, with the help of SciTech Software, [back in 2002](https://web.archive.org/web/20020701033816/http://www.openwatcom.org/news/status_content.html). Open Watcom is released under the [Sybase Open Watcom Public License version 1.0](https://web.archive.org/web/20030204132104/http://www.openwatcom.org/license_info/open_watcom_lic.html).

## The Problem

Unfortunately this license is problematic. The good news is it is considered to be [Open Source](https://opensource.org/license/sybase-php/). The bad news is it is not considered to be Free Software by either the [Free Software Foundation](https://www.gnu.org/licenses/license-list.html#Watcom), [Debian](https://lists.debian.org/debian-legal/2006/07/msg00007.html), or [Fedora](https://fedoraproject.org/wiki/Licensing:Main#Bad_Licenses). This is very unusual: usually Open Source code is Free Software, and vice versa, with the difference between Open Source and Free Software being philosophical.

This can be viewed as a legal or philosophical problem. It is also, immediately, a ‘practical’ problem. To flip it round to a positive: if Linux distributions like Debian and Fedora were to ship Open Watcom, it would increase the number of potential users and contributors.

The major specific problem with the license is the definition of Deploy in clause 1.4. The definition is overly broad and prohibits some private use (without publishing your changes). Moreover, clause 2.2(c) is at the very least annoying, by requiring you to distribute source code for up to twelve months after you stop distributing binaries. This is even if you offered the source code side-by-side with the binaries, back when you distributed the binaries. This is, again, a practical annoyance.

Finally, it has long been recognised that open source [license proliferation](https://opensource.org/proliferation-report/) is bad, due to redundant choice, and unnecessary incompatibilities.

## Prior art

There is prior art for relicensing large open source projects. Both [Mozilla](https://www-archive.mozilla.org/mpl/relicensing-faq.html) (Firefox etc.) and [OpenSSL](https://www.openssl.org/blog/blog/2017/03/22/license/) were relicensed.

Relicensing projects can take years. The basic procedure is that all historical contributors (copyright holders) are tracked down, and contacted. This can be difficult if email addresses were never given, or no longer work. Each contributor is politely asked to relicense their contributions.

If the contributor approves, great.

If not, there are a few options, which aren’t always ideal. The default option is to remove the code. The code can be rewritten, in an original way; the downside being this takes time, especially if somebody contributed a large, or many, changes. Sometimes you might get lucky, in that their contribution has already been removed, or rewritten, with the passage of time. Finally, trivial, few line, bug fixes or typo fixes probably do not meet the [threshold of originality](https://guides.lib.umich.edu/copyrightbasics/copyrightability) for copyright, and so permission may not be required. For example, contributing to GNU Emacs requires assigning your copyright to the Free Software Foundation, but this is generally not required for [contributing fewer than fifteen lines](https://www.gnu.org/software/emacs/manual/html_node/emacs/Copyright-Assignment.html) of code.