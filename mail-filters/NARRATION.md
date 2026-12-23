# Narration, with timestamps

## 1. [0:00] Welcome: Mail filters that ask us to confirm we are human

Welcome. This film explains one problem, and how graph8 now solves it. We go slowly, step by step. First the problem. Then what we measured. Then how these mail filters work. Then why graph8 does not press the button for you, and where that decision is written. Then the solution, part by part. Then what you see on the screens, a contact's journey, the limits, the next idea, the numbers for production, and where the work stands today.

## 2. [0:30] The problem: What Hamza asked about

On the twenty second of December, Hamza from the Nutanix campaigns asked for help. graph8 sends a sequence email to a prospect. But the prospect never sees it. Instead, a mail filter at the prospect's company writes back to us: confirm you are human, then your email will be delivered.

## 3. [0:51] The problem: Nobody noticed, and the emails kept going

Nobody on our side noticed that message. So graph8 kept sending the next emails of the sequence. The filter held those too. The prospect got nothing, and the sequence looked like it was working when it was not.

## 4. [1:06] The problem: The question

Hamza's question was simple. Can graph8 handle this by itself? No person should have to do anything. Nothing should get stuck. And the prospect should still be reached.

## 5. [1:18] What we measured: We read the real numbers first

Before building anything, we read production data for the Nutanix organization, from the nineteenth of October to the seventh of December. We only read, we changed nothing. Here is what we found.

## 6. [1:32] What we measured: Every one of these companies uses one of three filters

We looked at the 27 companies that sent a request and whose mail setup we could read. All 27 use one of three known filters. graph8 already knew 194 companies behind these filters, across all customers. Not one of them was marked as a blocking filter.

## 7. [1:52] What we measured: The rule existed. The filters were missing from its list.

This is the key finding. graph8 already has a rule that skips companies whose mail filter blocks automated email. That rule is on by default, and it was on in all five live Nutanix sequences. But these three filters were missing from its list. So the rule never fired. And the filter writes back fast: for 39 of the 40 people, within 30 minutes of our first email. So graph8 can know before the first email that it will be held.

## 8. [2:24] How the filters work: Three filters, one idea

Three filters cause this. Mailinblack, a French anti-spam product. XEFI, which is Mailinblack sold under another name. And security-mail.net. They all work the same way: hold every email from a new sender, and ask that sender to confirm they are human.

## 9. [2:45] How the filters work: What happens to our email

Step one: our email arrives at the company and goes into a waiting list, called pending. Step two: the filter emails our sender a check with a link. Step three: the link opens a page that asks a person to confirm, often with a puzzle. Step four: if a person confirms, the held email is delivered and the sender is allowed from then on. Step five: if nobody confirms, the email stays in the waiting list. The prospect can also release it from their own side.

## 10. [3:17] How the filters work: One more fact

The filter never tells us whether the email was released later. We only ever see the request. Keep that in mind, it matters later.

## 11. [3:27] What we can and cannot do: Three wishes, and one honest answer

Hamza wanted three things: fully automatic, nothing stuck, and the prospect still reached. We agree with all three. But one part needs an honest answer. The held email itself cannot be delivered by graph8. Only two things can release it: a person passes the filter's check, or the prospect releases it from their side. So the next question is: why not let a machine pass the check?

## 12. [3:53] Why graph8 does not click: The button a machine must not press

This page is the filter's check. It asks: is a human there? If a machine answers yes, graph8 tells the prospect's company something that is not true, in our customer's name. That is the first reason graph8 does not press it.

## 13. [4:10] Why graph8 does not click: Three more reasons

Second: the company set up that filter to stop automated senders. Pressing its button with a machine is exactly what the filter exists to prevent. Third: the filter vendor can block our customer's sending address or whole domain, at every company that uses the filter. One held email is not worth that. Fourth: deliverability guidance about this filter says the same. Automation should stop before the link. Never click challenge links, never solve the puzzle, never submit the confirmation.

## 14. [4:44] Why graph8 does not click: Where this decision is written, so it stays visible

This was decided before the build, and it is written down in five places. The approved requirements have a section called What this does not do. The approved preview video ends with the words: the held email is not delivered, because graph8 does not answer the filter's check. The issue and every pull request carry the rule: graph8 never requests the address in the filter's link. In the code, no path opens a link found in an email; the part that handles a request never even receives the link. And the written guide that goes with this film repeats it.

## 15. [5:22] The solution: One sentence, four parts

Here is the solution in one sentence. graph8 knows before sending that a company's filter will hold the email, does not send it, and reaches the person another way. All by itself. It has four parts. Part one: know before sending. Part two: reach them another way. Part three: catch a request that still arrives. Part four: the screens. Each part is one pull request, so each can be checked on its own.

## 16. [5:52] Part 1: Know before sending: The three filters join the list

Part one. The three filters are added to graph8's shared list of blocking filters. The existing rule then skips the email, exactly as it already does for other blocking filters. A company counts as filtered when any of its mail servers belongs to one of these filters. Some companies have a Microsoft 365 server and a filter server. The filter wins.

## 17. [6:18] Part 1: Know before sending: The 209 known companies are checked again, once

graph8 already stores the mail servers of many companies. The 209 companies behind these filters are checked again, once, so they are right from day one. The check runs in small pieces, resumes if interrupted, and never overwrites a newer result.

## 18. [6:36] Part 1: Know before sending: A company graph8 has never seen is looked up before the first email

What about a company graph8 has never looked up? Before its first email, graph8 asks the public mail records itself. The old lookup service was switched off on the twenty ninth of November, so graph8 now does this on its own. It takes milliseconds. If there is no answer within one hour, the email goes out as it does today, and part three catches a request if one arrives. There is also a kill switch, in case the lookup ever misbehaves.

## 19. [7:08] Part 2: Reach them another way: One decision, three outcomes

Part two. When graph8 knows the email would be held, one decision runs for the contact. If the sequence has a later step that is not an email, such as LinkedIn, a call, SMS or WhatsApp, every email step is skipped and the next step runs at its normal time. If the sequence has only emails and a follow-up sequence is chosen in Settings, the contact moves there. Otherwise the contact finishes, with the reason Mail filter blocks email.

## 20. [7:40] Part 2: Reach them another way: Moving uses the existing action, with its checks

The move uses the existing action called Move to another sequence, with its duplicate, opt-out and exclusion checks. A contact is moved at most once for this reason, across all sequences, so two sequences can never pass the contact back and forth. And a contact that a person or a workflow paused stays paused. The same decision runs when it resumes.

## 21. [8:05] Part 2: Reach them another way: Nothing can get stuck

There is no waiting room, no queue and no task. Every state has a way out. Waiting for the lookup: tried at zero, twenty and forty minutes, then sent as today. A database down while deciding: retried every twenty minutes, three times, then finished. Paused: the person or the scheduled resume, then the same decision. Waiting on LinkedIn or a call: the existing rules for those steps. A crash between the move and its record: a thirty minute hold lets the same move resume instead of repeating.

## 22. [8:41] Part 3: Catch a request that still arrives: Two proofs, never a guess

Part three. Sometimes a request still comes in, for example for a company graph8 could not look up in time. A fixed rule decides, never an AI model. A message counts only when both proofs are there. First, the filter sent it: its own sending address, or, for the filter that writes in the prospect's name, its own relay server together with a pass for the sender's domain. Second, it links to the filter's check page. A normal reply that only says human or captcha, or links to an unknown site, is never a request.

## 23. [9:18] Part 3: Catch a request that still arrives: Machine mail, with a tag

The request is stored as machine mail. It never counts as a reply, never gets a draft or an automatic answer, and never marks the contact as replied. The thread gets the built-in tag Mail filter. And graph8 never opens the link.

## 24. [9:34] Part 3: Catch a request that still arrives: Find the contact, only when exactly one fits

Next, graph8 looks for the contact: by the prospect's address in the request, otherwise by our mailbox, the subject we sent and the company's domain. It acts only when exactly one contact fits. No match, or more than one: nothing changes for any contact. The company is remembered as filtered for this organization only. Nothing read in one customer's inbox is ever shared with another.

## 25. [10:03] Part 3: Catch a request that still arrives: Then the same decision runs

The emails to that contact stop, and the same decision as in part two runs: the next step that is not an email, or the follow-up sequence, or finished with a readable reason. The same request handled twice changes nothing the second time.

## 26. [10:20] Part 3: Catch a request that still arrives: Three protections found in review

Careful review added three protections. One: a specially crafted long email cannot freeze the mail worker; the text patterns are bounded and the text read is capped. Two: the older AI reply feature never answers the filter; it reads the conversation without the request, so a person's real reply is what gets drafted. Three: a person's unanswered reply keeps its place; a request that arrives after it does not hide it from Replies needed, and does not make the system think the reply was superseded.

## 27. [10:55] Part 4: The screens: Sequence Settings

Part four, the screens. In a sequence's Settings tab, under Deliverability routing, there is a new choice: When a mail filter blocks email. Finish the contact, which is the default, or Move to another sequence, with a sequence picker. It is set once, and it is used when the sequence has only email steps. Where the handling is off for the organization, the choice is hidden.

## 28. [11:21] Part 4: The screens: Contacts tab and Overview

In the Contacts tab, a contact that carried on stays In progress, and its tooltip says Email skipped: mail filter. A contact that finished reads Mail filter blocks email. No filter brand is ever shown. The Overview gets a card called Mail filter: for example, twelve people, nine continued on LinkedIn, two moved to another sequence, one finished. It is hidden when nobody was affected.

## 29. [11:51] Part 4: The screens: Inbox, staff console, and the other apps

In the Inbox, a request carries the tag Mail filter, like Out of office. It has no draft and no AI reply buttons, it is not on All activity, and it stays in the email list with its tag. In the staff console there is a third rollout list, Mail filter handling, with the organizations where parts two and three are on in production. The mobile, macOS and Windows Work apps hide the tag from the inbox timeline the same way as the web. Nobody has to click anything on any of these screens. They only show what already happened.

## 30. [12:28] A contact's journey: Journey A: the company is already known to use a filter

Let us follow a contact. Journey A. The contact's turn comes for email step one. graph8 checks the company's stored mail servers. One of them is a known filter. The email is not sent; the step is recorded as skipped, mail filter. The sequence has a LinkedIn step later, so the contact waits for that step's normal time, and then it runs. In the Contacts tab: In progress, with the tooltip Email skipped: mail filter. In the Overview: counted under continued on LinkedIn.

## 31. [13:03] A contact's journey: Journey B: unknown company, and a request arrives anyway

Journey B. The company was never looked up. graph8 looks it up in milliseconds. Say the lookup finds nothing special, so the email is sent. Within minutes, the filter writes back. The Inbox rule proves it, sender plus link. The message is stored as machine mail with the tag Mail filter. graph8 finds exactly one matching contact, remembers the company as filtered for this organization, skips the contact's remaining emails, and moves or finishes the contact. If the same request is processed again, nothing changes.

## 32. [13:40] A contact's journey: Journey C: a person replied, then a request arrived

Journey C. The prospect wrote a real reply earlier, and nobody has answered it yet. Then a filter's request lands on the same thread. The request is still machine mail, and the sequencer still hears about it. But no tag is put on the thread, because the tag would hide the person's reply from Replies needed. Any AI draft is written to the person's reply, never to the request.

## 33. [14:07] What it does not do: Honest limits

Now the honest limits. It does not get the held email delivered; only the prospect's side can release it, or a person can pass the check. It does not answer the check, by any method. Mailboxes connected over the older IMAP method store no headers, so the filter that writes in the prospect's name is not recognized there. And a request that lands after a person's unanswered reply gets no Mail filter tag, by design, as in journey C.

## 34. [14:37] What it does not do: Two more limits we know

Two more. The stored mail headers keep only the last value per name. A sender who writes a fake authentication passed header after our server's could get a company wrongly remembered as filtered, for that one customer. Reading every header value is a follow-up, and this is one reason the production list stays empty until it is closed. And other processes may use the organization's memory of a filtered company up to one minute late, so one email due in that minute can still go out. A new filter, by the way, is one line in the list.

## 35. [15:13] The next idea: How the held email can still get delivered

Hamza's second wish was that the prospect still gets the email. There is an honest way to do that automatically. graph8 asks the prospect on LinkedIn to release it. The first email is sent once. The filter writes back, so now graph8 knows the email is really held. graph8 sends a short LinkedIn message, or the note of a connection request: I sent you a short email today and your mail filter is holding it, because we have not written before. If it is useful to you, you can release it from the filter's waiting list.

## 36. [15:47] The next idea: Why this is the right way, and its status

The person the email is for makes the decision, and nothing on our side pretends to be a human. One request per person, ever. The same LinkedIn limits, hours and opt-outs as any LinkedIn step. No AI, no credits. It fits what we measured: the filter writes back within minutes, and every affected Nutanix contact has a LinkedIn profile. This idea is designed but not built. Like every feature, it needs a preview video and approvals first.

## 37. [16:20] Production: What would change on production

Nothing is on production. Everything goes to qa first, then it is tested on the real qa screens with screenshots. Before any production step, we counted how many contacts the change would affect. Seventy two active contacts sit at the 209 companies known to use one of the three filters, across six customers; thirty two of them are Nutanix contacts. The bigger effect is the lookup of never-seen companies: about ninety two thousand active contacts are at companies graph8 has never looked up, and a sample says about seven percent of those companies are behind a blocking filter graph8 already skips when it knows about it. That is about six thousand seven hundred and fifty contacts, mostly behind Proofpoint and Barracuda. Those emails would have been held or filtered anyway.

## 38. [17:13] Production: Who decides

In production, part one changes who gets email for every customer, because the filter list is shared. Parts two and three are off until an organization is put on the list Mail filter handling in the staff console. The production switch-on is Talha's decision, with these numbers in front of him.

## 39. [17:33] Where the work stands: Status on 24 December 2026

Where the work stands today. The approved requirements, part one and part two are on qa. Part three is in review; every finding of the reviewer was fixed and tested. Part four is approved and goes to qa right after part three. The same three filters are also ready for the infrastructure rule table, to be merged on Talha's word. Next: qa deployment, the whole flow tested end to end on the real qa screens with screenshots, and then the decision on production.

## 40. [18:06] Where the work stands: What the Nutanix team does, once

One thing for the Nutanix team. The five live Nutanix sequences have only email steps. For these contacts to be reached another way, the team does one of two things, once. Add a LinkedIn step to the sequence, with a connected LinkedIn account. Or, in the sequence's Settings, choose Move to another sequence and pick the follow-up sequence. Inbox verdicts must also be on for the organization; they are on for Nutanix. Without one of these, the affected contacts finish with the reason Mail filter blocks email instead of being reached.

## 41. [18:44] Recap: Everything in one minute

To recap. The problem: mail filters at some companies hold our emails and ask us to confirm we are human; graph8 kept sending, and nobody noticed. The measurement: all 27 requesting companies use one of three filters that were missing from graph8's list. The decision: graph8 does not press the filter's button, because that would be a false statement, it gets around their security, and it could get our customer blocked. The solution, with no person involved: know before sending, reach them another way, catch a request that still arrives, and show it on the screens. The next idea: ask the prospect on LinkedIn to release the email. And the production switch-on is Talha's decision, with the numbers in front of him. Thank you.

Total length 19:31, 41 parts.