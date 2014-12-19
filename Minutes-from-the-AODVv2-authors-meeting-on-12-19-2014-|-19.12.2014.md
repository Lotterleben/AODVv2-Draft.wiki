## Attendees
- john
- charlie
- lotte

## issues

- charlie - I took the entire issue tracker and put it into a spreadsheet. Isolated the aodvv2 issues. Now, i'll want to go through the issues that are closed and mark them as closed. They were marked as closed before, but the system crashed and all data was lost. I recovered the info & comments from the Mailing List. Putt all of this text into the ``AODVv2_Issues.txt` file. Now: resolve them and send emails out saying which issues have been resolved.
- charlie - have you seen the email I just sent out?
- all - yes
- charlie - #58: I think it's fine, already did that. There are some cases where OrigNode & targNode are proper trminology, but usually, OrigAddr and TargAddr are usually better
- charlie - #59: routes can be either broken or expired; usage of invalid most of the times means either broken or expired but not both, I checked and corrected things.
- charlie - A long time ago, OrigNode was specified in the msg header, that's still left in some places. advantages: packets are smaller. disadvantages: gets in the way of address compression. for IPv6 it's better in the addrblock, IPVv4; I don't know. Let's just take it out of the header.
- lotte: I agree
- john: Yes, let's take it out
- charlie - concerning broken & expired; I'll point out the difference for now. If there turns out not to be an algorithmic difference, we can merge the states.
- charlie - concerning timed routes: I dont believe this should be a state. A timed route can expire, but never idle(?). It's better to have it as a flag in the table and not a state.
- lotte - IIRC, timed was somewhat underspecified please let's specify that while we're at it
- charlie - sure, just point out where there's room for improvement.
- charlie - #63: surprising that no one caught that one before, easy to change, done.
- john - is there any trace of this RFC5444's designer's guide?
- lotte - nope, thomas seems to have returned from a 3 week work thing-
- charlie - what about your RFC5444, work, lotte?
- lotte - working on it, will send an email + diff once it's in a decent state
- charlie - should we put out a new doc before christmas or wait until the issues are resolved?
- john - we can't solve everything, let's publish it. send a note to stan and adrian pushing for rfc5444 explanation?
- charlie - i think i know a lot about rfc5444, and we can't expect much help from the 5444 guys by now.

[Lotte: What followed was a discussion which exceeded my typing speed... I'll try to summarize it; again, if I misrepresented anything, please feel free to correct it.]

- charlie - was of the opinion that having a mandatory, strict interface (like RFC5444) which has to be used by all routing protocols, is highly atypical for the IETF. He says he studied RFC5444 closely and that his packet formats conform to the structure which was specified in RFC5444. He says we do have a clear picture of the packet format by now, and should not let a third party delay us any further (by waiting for the RFC5444 explanation document).
- john - Says the problem is that the API we're supposed to write against has never been properly defined. Even OLSR doesn't have a clear structure there, it sort of just does things. He hasn't worked with any RFC5444 parser, so he can't rely on intuition from hands-on experience either– he needs the explanatory document to be able to continue his work. Additionally, we won't be the last people with this particular problem– anyone that wants to write a protocol which *has* to use RFC5444 needs to know exactly what to do. The specification of a new protocol using RFC5444 should be doable even if its original authors are not available for whatever reason.
- lotte - Says she comes from a different background (obviously also lacking experience), but from her point of view, having RFC4555 as an interface actually seems very comfortable. She has no doubt that charlie's understanding of RFC5444 is solid, but the problem are not the details of RFC5444 packets (i.e. which bit goes where), but that  AODVv2 at its current state cobbles together its own RFC5444 packets, instead of being written against an API. She is of the opinion that we had this discussion multiple times already, indicating a lack of clarity, and therefor seconds john's points.

- charlie - I want to put out a document with our current best effort to do RFC5444, and then we'll go from there. I want to indicate our progress to justing, whose comments were very helpful.
- john - I'm in favor of putting out a draft that shows progress. if you don't publish everyone thinks you're not doing anything. if you do, you're getting feedback that you're doing it wrong, but it's better than no feedback
- lotte - agree with the christmas deadline, but would like to discuss & submit my rfc5444 efforts to the ML separately.
- charlie - some of the issues haven't been raised on the ML, be careful with them. Do try to read through the feedback file! I'm going to try to add most of it to the issue tracker so I can identify what the last state was. But on the more sensitive stuff, We'll have to discuss it before publishing. next steps:
	1. restore prev state
	2. put discussion from the ML on the tracker
	3. resolve unresolved issues; identify (proposed) resolutions, discuss internally, then put onto ML

- john & lotte - ACK
- charlie - can we stay in touch via email until we meet again?
- john - cant see aodvv2-discuss mails, please send it to my gmail address
- charlie - okay, we'll cc you in our emails
- john - cant get to github while out of the office
- charlie - ok, we'll cc you on that as well

## TODO
- lotte: look for timed underspecification

## next meeting

fr, 9th of january, 2015