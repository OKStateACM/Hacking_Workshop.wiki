<div id="what"></div>

### What is Hacking?

The words "hack" and "hacker" have meant many things to many people. For instance, the [Jargon File](http://www.catb.org/~esr/jargon/html/online-preface.html), a self-proclaimed "comprehensive compendium of hacker slang illuminating many aspects of hackish tradition, folklore, and humor," [gives eight definitions](http://www.catb.org/~esr/jargon/html/H/hacker.html) for the word "hacker" alone:

> 1. A person who enjoys exploring the details of programmable systems and how to stretch their capabilities, as opposed to most users, who prefer to learn only the minimum necessary. [RFC1392](https://tools.ietf.org/html/rfc1392), the *Internet Users' Glossary*, usefully amplifies this as: A person who delights in having an intimate understanding of the internal workings of a system, computers and computer networks in particular.
>
> 2. One who programs enthusiastically (even obsessively) or who enjoys programming rather than just theorizing about programming.
>
> 3. A person capable of appreciating [hack value](http://www.catb.org/~esr/jargon/html/H/hack-value.html).
>
> 4. A person who is good at programming quickly.
>
> 5. An expert at a particular program, or one who frequently does work using it or on it; as in ‘a Unix hacker’. (Definitions 1 through 5 are correlated, and people who fit them congregate.)
>
> 6. An expert or enthusiast of any kind. One might be an astronomy hacker, for example.
>
> 7. One who enjoys the intellectual challenge of creatively overcoming or circumventing limitations.
>
> 8. [deprecated] A malicious meddler who tries to discover sensitive information by poking around. Hence password hacker, network hacker. The correct term for this sense is cracker.

Most of these definitions describe a general enthusiasm towards computers and programming, or skills in those fields. Other uses of the word "hack" refer to cleverly throwing together a solution that gets the job done. It's these kinds of definitions that put the "hack" in "hackathon," for instance.

Despite the insistence of the Jargon Files and many others in hacking communities that the "malicious meddler" definition of "hacker" is deprecated or outright false, it's this definition that seems to be most popular in the media and laypeople.

***

<div id="terminology"></div>

### The Terminology of Hacking

- **Hacker -** computer/programming enthusiast; [one who uses a computer to gain unauthorized access to data, or to carry out malicious attacks](https://en.wiktionary.org/wiki/hacker#English)

- **Hack -** to throw together a solution that gets the job done; [to identify and exploit weaknesses in computer systems and/or computer networks](http://www.guru99.com/what-is-hacking-an-introduction.html)

- **Ethical/white-hat hacker -** [a well-meaning hacker who hacks for a good cause or to aid a company, organization, or government without causing harm](https://en.wiktionary.org/wiki/white_hat)

- **Cracker/black-hat hacker -** a criminal hacker

- **Script kiddie/skiddie/skid -** [a non-skilled person who gains access to computer systems using already made tools](http://www.guru99.com/what-is-hacking-an-introduction.html)

- **Hacktivist - ** [a hacker who use hacking to send social, religious, and political etc. messages](http://www.guru99.com/what-is-hacking-an-introduction.html)

***

<div id="ethical"></div>

### Ethical Hacking

- International Council of Electronic Commerce Consultants - [Certified Ethical Hacker certification](https://www.eccouncil.org/programs/certified-ethical-hacker-ceh/)

- Use the same tips, tricks, and tools as hackers to discover vulnerabilities and plug them before they become an issue.

- Cybersecurity professionals have to defend against all possible vulnerabilities -- malicious agents only have to find one.

- What does it mean to hack *ethically*?

<div id="process"></div>

- [The penetration testing process](https://www.sans.org/reading-room/whitepapers/auditing/conducting-penetration-test-organization-67)

    1. [**Planning and Preparation:**](http://www.pentest-standard.org/index.php/Pre-engagement) First and foremost, make sure you have approval to pen test. You and your target should understand the *scope* of the pen test -- which systems are to be tested when and how, the risks of such testing, and how vulnerabilities are to be disclosed. Additionally, [who within the organization you're pen testing should know about the pen testing in advance?](https://en.wikipedia.org/wiki/Hawthorne_effect)

    2. [**Information Gathering and Analysis:**](http://www.pentest-standard.org/index.php/Intelligence_Gathering) <q cite="http://www.pentest-standard.org/index.php/Intelligence_Gathering#What_it_is">Intelligence Gathering is performing reconnaissance against a target to gather as much information as possible to be utilized when penetrating the target during the vulnerability assessment and exploitation phases. The more information you are able to gather during this phase, the more vectors of attack you may be able to use in the future.</q>

        - *Passive reconnaissance* -- Gathering information about your target using only publicly available resources. While performing passive recon, you may identify people associated with your target, the technologies or third-party resources your target uses, or content of interest (access points such as web portals or admin panels; error pages; login credentials; log files; client-side code...).

            - *[How to perform passive recon](http://www.securitysift.com/passive-reconnaissance/)*

        - *Active reconnaissance* -- Gathering information about the system you're targeting by directly engaging with it. Often, this takes the form of [mapping network infrastructure using tools like Nmap](https://null-byte.wonderhowto.com/how-to/hack-like-pro-conduct-active-reconnaissance-and-dos-attacks-with-nmap-0146950/) -- this helps you figure out which ports may be open to connect to, which operating systems are running on a network, which packet filters or firewalls are in use, and more.

    3. [**Vulnerability detection:**](http://www.pentest-standard.org/index.php/Vulnerability_Analysis) Now that you understand the system you're targeting, you can find and test exploits specific to that system. For instance, if you know which version of an operating system is running on a network, you can find exploits and vulnerabilities specific to that version. If you know that a site is tied to a SQL database, you can recognize that it may be susceptible to SQL injection, for instance. *Test the vulnerabilities and see whether they're present.*

        - Some automated vulnerability analysis tools exist, as well, such as [Nessus](http://www.nessus.org).

    4. [**Analysis and reporting:**](http://www.pentest-standard.org/index.php/Reporting) Now that you have found vulnerabilities in a system, you need to report those vulnerabilities to your target. This report should detail the pen testing process followed, an analysis of the critical vulnerabilities that were uncovered, then the less critical vulnerabilities, all information uncovered during pen testing, and suggestions for resolving the uncovered vulnerabilities.

    5. [**Cleaning up:**](http://www.pentest-standard.org/index.php/Post_Exploitation) This is the [CYA](https://en.wiktionary.org/wiki/CYA#English) phase. Inform the target of the changes you made (such as user accounts you created or hosts you compromised) so that they may be undone. Purge your records of sensitive data like user information.
