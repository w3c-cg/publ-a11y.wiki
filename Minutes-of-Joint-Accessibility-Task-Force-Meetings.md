
## Joint Accessibility TF meeting (PMWG + Publishing CG), held on December 3, 2026

Present: Avneesh Singh, Dale Rogers, George K., Josh Griggs, Jonas L., Gregorio P., Ken

Chair: Avneesh Singh

Scribe: Dale Rogers

Meeting Minutes

Topic 1. Add SC 3.2.5 to the scripting list
https://github.com/w3c/epub-specs/issues/3105

Gregorio P.: Yes, please.

Matt G.: should we add scripting to the SC 3.2 table?

Avneesh: No objections

Matt G.: will create a PR.

Topic 2. Does the page list need audio synchronization?
https://github.com/w3c/epub-specs/issues/3047

Matt G.: regarding the navigation document: Does the NAVDOC require audio navigation, or simply a table of contents?

Discussion

George K.: There should be associated audio with the NAVDOC document. The reading system's UI will handle page numbers or navigation.

Jonas L.: Does synchronized audio work in the table of contents in reading systems?

Avneesh Singh: This was never a priority in the EPUB world.

George K.: We can open an issue in EPUB to inform people that this can be done. The capability is already supported in the EPUB specification.

Matt G.: Push it to EPUB 3.5.

Gregorio P.: The Go To Page feature does not work in all reading systems.

Jonas L.: I see our app, it has page list, but I do not think people would like to traverse hundred pages.\

Matt G.: I think I can capture it well now. Table of contents need to have playback and it is optional for page list.

Topic 3. Updates on Fixed Layout and extended descriptions semantics

Avneesh Singh: Any updates?

Gregorio P.: No new PRs.

Avneesh Singh: Thank you, everyone.

Original raw minutes:

https://www.w3.org/2026/12/03-publishing-a11y-minutes.html


## Joint Accessibility TF meeting (PMWG + Publishing CG), held on November 19, 2026

Present: Avneesh Singh, Bill K., Gautier Chomel, George K., Gregorio P., Matt G., Simon M., Jonas.

Chair: Avneesh Singh

Scribe: Gregorio P.

Meeting Minutes

Topic 1. Next steps for extended descriptions semantics

https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md

Avneesh Singh: Did the APA meet to discuss extended description semantics?

Gregorio P.: I was not at the last meeting.

Gautier Chomel: Me neither.

Avneesh Singh: We can ping them and check whether we can meet to move forward.

Gautier Chomel: I can confirm that it was not on the agenda of the last meeting. However, Sync Media was an agenda item.

Avneesh Singh: They want to join the Sync Media CG. I will ask Marisa if she is keeping an eye on Sync Media APA discussion.

Topic 2. Next steps for Fixed Layout accessibility

Gregorio P.: There are no open PRs.

At TPAC, Wendy told us that she would review the entire text and then publish it.

George K.: I created this document to identify what we will need in EPUB 3.5 and in the Community Group for EPUB FXL, comics, and manga.

We have text-based fixed layout. At the same time, people are referring to comics and manga as fixed layout.

I think we should be able to identify in the metadata whether a publication is text-based fixed layout or image-based fixed layout, so that ingestion platforms can obtain this information.

In the next charter, we can work on text-based fixed layout to enable the creation of a reflowable version of the book. This could be done automatically or by the author providing the reflowable version.

Hadrien said that it is tricky to create a reflowable version on the fly. Perhaps it would be simpler if the author provided it.

Bill K.: In a publishing workflow, I think it is feasible to create a reflowable version from a fixed-layout publication.

Gregorio P.: I am not sure this will work in the publishing workflow. Usually, reflow is done after the layout has been typeset.

Regarding the metadata, I think we can use metadata that we already have.

Gautier Chomel: I agree about the workflow. We see reflowable ebooks being created from fixed-layout publications during post-production.

Creating a reflowable version of a fixed-layout publication on the fly is feasible, using the technology used for text-to-speech. Instead of sending the text to the text-to-speech engine, it is displayed.

However, what we see is a case of garbage in, garbage out: if the FXL is well done, it works; if it is poorly done, it will not work.

Therefore, perhaps in Thorium Mobile, we will enable this only when there is metadata about the accessibility features of the fixed-layout publication, such as reading order, semantics, etc.

George K.: I am not sure that publishers will create the metadata correctly. I will push for this in the EPUB 3.5 charter.

Gregorio P.: Should this be at the specification level or in a best practices note?

George K.: As best practices.

Avneesh Singh: Since it is not normative, I do not think we have to put it in the charter.

George K.: The charter is approved by AC representatives and by the management. This is relevant.

Avneesh Singh: We can include it in EPUB Accessibility Techniques or in a separate note.

Gautier Chomel: I think publishers are using Amazon-specific metadata to declare that a Fixed Layout publication is a comic. Perhaps we can use some Dublin Core metadata.

George K.: We are seeing two approaches to manga accessibility.

In one case, the publisher provides a page as a single image. We can add some additional information to the images to describe them better.

Bill K.: By saying they are images, do you mean a full-page image composed of several constituent images?

George K.: Or we can transform the file into a "normal" EPUB.

Bill K.: Or is each panel a separate image?

George K.: In the first case, we would need region-based navigation from panel to panel, with both textual and audio presentations of each region.

The region navigation should zoom in on a panel and highlight it.

With all this, we can have an accessible experience.

Bill K.: +1 to what George just said.

George K.: Every page is an image with multiple panels.

By "normal" EPUB, I mean that each panel is a single image in a reflowable EPUB.

Using AI, we can extract information about the characters from the images, such as age, mood, etc.

We are seeing AI do a pretty good job of creating audio presentations for this content and synchronizing the audio and text.

Gregorio P.: I think that for text-based fixed layout, we have a pretty good understanding, but the industry is not there yet. We do not have authoring tools and reading systems.

For image-based fixed layout, I think we can investigate it as R&D in the Community Group or the DAISY Community Group.

George K.: I agree.

Avneesh Singh: I think George can extract the requirements from the document to help the PMWG shape the specification. The remaining work can go to the DAISY Comics Working Group.

Bill K.: Text-based fixed-layout publications are very different from comics and manga, such as cookbooks, art books, etc.

Topic 3. PMWG Charter

Gregorio P.: I have opened an issue about educational use cases in EPUB, but Ivan closed it, saying that it was a topic for the CG.

George K: The charter will go for AC vote now.

Avneesh Singh: In such a case charter cannot be amended further. We can incubate in Publishing CG a11y and then propose it to PMWG.

Raw original minutes:

https://www.w3.org/2026/11/19-publishing-a11y-minutes.html

## Joint Accessibility TF meeting (PMWG + Publishing CG), held on November 5, 2026

Present: Avneesh Singh, Gautier Chomel, George K., Gregorio P., Josh Griggs, Jonas Lillqvist, Marisa

Regrets: Charles L.

Chair: Avneesh Singh

Scribe: Gautier Chomel

Meeting minutes

Next steps for work items

Avneesh Singh: We had great discussions at TPAC. We now need to discuss the path forward.

Avneesh Singh: Regarding extended descriptions, there is a question about whether the two-way link relation is needed only for publishing.

George K.: If I go to a link with a role of extended description, I have the information that this is an extended description and that it is a link. This describes a link to an extended description, not the extended description itself.

George K.: If we withdraw the bidirectional semantics, it may make the path easier.
… I still think the bidirectional approach is better.

Gregorio P.: I was thinking that Wikipedia, for example, may be using extended descriptions.

Gautier Chomel: I am sure that an extended description in another HTML resource is also a Web use case. Think about journal publishing platforms. They have a similar process and similar needs to those we have in EPUB.

Avneesh Singh: Let's try to find some contacts and collect more use cases.

George K.: Regarding the XML vocabulary JATS, I don't think they have anything like extended descriptions.
… I understand that journals are stored in databases.

Gautier Chomel: TEI is also a format. To my knowledge, they do not have anything like extended descriptions so far, but I have heard that this is a problem for them.

Subtopic: FXL accessibility

Avneesh Singh: The techniques are the main topic now. We should think about the next steps and peripheral actions to take, notably regarding how a Reading System should reflow FXL.

Gregorio P.: The techniques are about to be formally published. Remember that they address only one type of FXL, the HTML-based type.
… Those can eventually be reflowed.

Gregorio P.: The FXL publications made of SVG, and those using HTML only to frame an image, are two other types of fixed-layout publications. For these two types, we have no means of making them accessible. Some work has certainly been done, but we are still missing important use cases.

George K.: Yes, FXL is too broad a category for this. We should perhaps use another way of separating the different types, notably because comics and manga are very different from cookbooks. I wonder if it is possible to work more on reflow techniques for fixed-layout publications that are not based on images or SVG. I also wonder if there are validation tools that can help us here. That would be a very interesting approach.
… I suggest separating the types and finding a way to identify which ones can be made reflowable.

Gregorio P.: Sure, all properly created HTML-based FXL publications can be reflowed, but remember: garbage in, garbage out. A combination of metadata, such as reading order and structure, may allow a Reading System to identify which publications can be reflowed.

Avneesh Singh: We need some research. Looking at the work plan, we should first finish and publish the existing document, and then think about the next steps.

Marisa: There is nothing specific today in ACE, but I agree that leveraging some available information is possible. We would need a collection of good and bad EPUBs.

Gautier Chomel: Regarding Reading System reflow based on Read Aloud, there is definitely a need to research how Reading Systems are working.

Gregorio P.: I agree that we need to research and document good practices for serialization to ensure that all Reading Systems provide the same experience, at least in how the content flows.
… Nothing here can help with manga images. The Japanese experiment would need a Media Overlay capable of synchronizing a voice and an image, or text and an image.

George K.: Comics also have a different navigation approach: panel by panel. This is a reading order that needs to be specified. We have region-based navigation, but I think panel-by-panel navigation is new and important for users to understand what is happening on the page.

Gregorio P.: The image is a page, and the panel is a fragment. We need to synchronize audio with fragments.

Avneesh Singh: Maybe we need a liaison with the Sync Media CG.

Marisa: Yes. Looking at the specification, I think Media Overlays will still apply, but we may want to add some things. Audio and image only is still an accessibility gap.
… The Sync Media CG will try to deliver something that is ready to become a specification.

Gregorio P.: +1 to Marisa.

Gautier Chomel: I see two use cases: synchronizing text and image versus synchronizing audio and image. Should these be addressed using two different technologies, or can one technology address both?

Marisa: I don't think we want to address non-timed media in the same way that we address timed media.

George K.: We have an example on Bookshare. Each panel is an image with alternative text. There is a script to identify speakers, with metadata attached to each speaker. This allows audio to be generated.
… I fear that text would be too verbose for braille readers, but it can be used to generate audio.

Gregorio P.: One thing to explore is how, given a single image, such as a rasterized page, an author can attach alternative text to a part of that image. I think this already exists, and we should investigate it: multiple alternative texts applied to a single image.

Topic 2. Do we need to propose anything for the PMWG charter?

Avneesh Singh: Does this discussion mean we have to bring something to the charter?

https://github.com/w3c/publ-maintenance-wg-charter/blob/main/index.html

Marisa: The timeline is short.

Avneesh: Marisa can open issue from Sync Media CG perspective.

Gregorio: I can respond from Accessibility TF prespective.

Gregorio P.: Linking a fixed-layout version to a reflowable version is one thing I consider important. This is currently done without any guidelines.

Avneesh: It can be proposed in Charter, or we can open an issue so that it keeps in our mind when we visit specifications work.

Avneesh Singh: There will be no meeting next week. We will meet again on November 19.discuss.

Original raw minutes:

https://www.w3.org/2026/11/05-publishing-a11y-minutes.html

## Joint Accessibility TF meeting (PMWG + Publishing CG), held on October 15, 2026

Present: Avneesh Singh, Gautier Chomel, George K., Gregorio P., Jonas Lillqvist, Marisa DeMeglio, Matt G., Jim Saiya

Chair: Avneesh Singh

Scribe: Gautier Chomel

Meeting minutes

Follow-up of October 8 meeting with APA and preparation for TPAC

Avneesh Singh: We started from extended descriptions semantics explainer and APA need to go through the updated document and then get back to us. APA was quite interested in sync media. Marisa will follow up with them.

Avneesh Singh: The other topic of interest is AI for accessibility.

George K.: I don't think there is anything we need to do regarding extended descriptions. They have everything they need, and we are waiting for them to examine the document in depth.

Avneesh Singh: I agree. We should send a reminder next week to make sure we can discuss this at TPAC.

Sync media:

Marisa DeMeglio: I wrote some emails, and we are comparing use cases from publishing with those from other fields. We have more than 40 requirements based on those use cases, and we are looking at extracting more.

Marisa DeMeglio: The 2023 document mentioned in the minutes lists mainly production requirements and low-level details, such as synchronization thresholds and caption rates. By its nature, sign language cannot be synchronized at the word level; it has to be synchronized at the meaning level.

Marisa DeMeglio: There is more to discuss about this document. That is the next step.

George K.: Here is information on Makaton: With Makaton, signs are used with speech, in spoken word order. This helps provide extra clues about what someone is saying. Using signs can help people who have no speech or whose speech is unclear. Using printed or drawn symbols can help people who have limited speech and those who cannot sign or prefer not to sign.

George K.: For those who have experienced the frustration of being unable to communicate meaningfully or effectively, Makaton really can help. Makaton takes away that frustration and enables individuals to connect with other people and the world around them. This opens up all kinds of possibilities.

AI metadata:

Avneesh Singh: There is a legal requirement, and we need to do something.

Jonas Lillqvist: I looked at the EU document. It is not quite clear to me that there is a requirement that would apply to e-books and their metadata. As far as I can see, it applies to deepfakes. It requires clear and perceivable labels in the content, and I am not sure metadata is sufficient.

Gautier Chomel: I think we need a document to understand this, something like an initial explainer. I am happy to start one.

Matt G.: I see this as general metadata, not accessibility metadata. It touches on our work, but it is not our issue.

Avneesh Singh: This came up because T&F raised the use case, and they are facing it now. AI is being used in publishing for image descriptions.

Gregorio P.: My colleagues say that AI for alt text and AI for translation are not within the scope of this EU directive. I am not sure publishers are considering this.

Avneesh Singh: How can we gain a better understanding of this?

Gregorio P.: Maybe Laurent has insights from the TDM group.

Avneesh Singh: Is it a good idea to have this discussion, but first prepare a short explainer?

Matt G.: I would bring the issue to the Business Group.

Avneesh Singh: Yes, we did. They are aware of it and we are waiting for their recommendation.

Matt G.: I am looking for an industry-driven direction to follow up on this. It should not be our responsibility alone.

George K.: I believe Microsoft Word adds an "AI-generated" text that the user can delete when reviewing the content.

George K.: Also, AI is at the beginning of its development, and there will be more changes in the near future. We should not be in too much of a hurry.

Avneesh Singh: I suggest taking no action for now and inviting the CG and BG to discuss this so that we can get industry insights.

Gautier Chomel: Okay, I will prepare an agenda for the CG that includes resuming the discussions so far.

Jim Saiya: On the previous topic of AI, at Pearson, our policy is to mark anything where AI has been involved, at least in the metadata, but not in the content. We do this in ONIX and would be happy to replicate it in EPUB.

Avneesh Singh: The next meeting is near TPAC travels, so we will cancel it if we do not have topics to discuss.
Original raw minutes:

https://www.w3.org/2026/10/15-publishing-a11y-minutes.html



## Joint Accessibility TF meeting (PMWG + Publishing CG), held on September 17, 2026

Present: Avneesh Singh, Charles L., Gautier Chomel, George K., Josh Griggs, Jonas Lillqvist, Matt G., Jim Saiya

Regrets: Gregorio P.

Chair: Avneesh Singh

Scribe: Charles L.

Meeting minutes

Topic 1. Pull request for extended descriptions explainer is merged.

[https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md](https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md)

Avneesh Singh: Gautier merged this PR. I found it good.
… Is there anything else on this? Otherwise, I will send an email to Matthew, APA co-chair. It addresses all their questions.
… It should be good. We list all the issues in one section.

Gautier Chomel: I opened one issue for each bullet point. I closed them. The correct link is:

[https://github.com/w3c/publ-a11y-extended-desc/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%22APA%20Feedback%22](https://github.com/w3c/publ-a11y-extended-desc/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%22APA%20Feedback%22)

Topic 2. FXL accessibility documents

Avneesh Singh: Anything?

[https://github.com/w3c/epub-specs/tree/main/wg-notes/fxl-a11y-tech](https://github.com/w3c/epub-specs/tree/main/wg-notes/fxl-a11y-tech)

Charles L.: My PR was accepted and merged.

Avneesh Singh: Gregorio can review and comment.

Topic 3. Feedback from Publishing Steering Committee and Publishing Business Group for discoverability metadata and inline metadata for AI-generated accessibility content, in light of EU transparency requirements

[https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)

Avneesh Singh: We had an action item to have a discussion with the Steering Committee and Business Group and report back.

George K.: Business Group: There is a general issue with publishing identifying the use of AI and, from the EU perspective, when it is first used. We brought up the use of AI in image descriptions. Our task force will develop some best practices around this.
… This should be a CG Report.
… There is a call to action when our partners ask for help, i.e., DAISY being asked by T&F. Do we need machine-readable metadata?

Avneesh Singh: I think it is very important to have AI metadata (machine readable).

Avneesh Singh: Publishing Steering Committee — it was brought up. AI in ONIX is being looked at.
… Next steps: invite folks to this meeting?
… Gregorio mentioned that in Europe the EU is starting to write some guidelines.

George K.: We may influence what they come up with.

Matt G.: For EPUB, it could be just a proposal. If it is accessibility metadata, we could do it also as a Note and integrate it later.
… Who will be responsible may be a concern.
… If it is an EPUB thing or an accessibility thing, it should be easy to implement.

Avneesh Singh: Yes, we should focus on WG note first, we can always add it to the Recommendation Track; separate discussion. Should it be in accessibilityFeatures, or should we have EPUB-specific metadata?

Charles L.: There may be EPUB-level AI metadata needed. Could be a chartering thing.

Matt G.: Web content may also need AI metadata. So this might be a more universal concern. We should bring this to APA's attention.

Avneesh Singh: I agree it should be in the charter and add some use cases. Socialize with APA, and accessibility guidelines.
… Metadata formats: we have things in Schema.org, ONIX, and EPUB.
… Let's start working on the use cases. Can someone create the issue?

George K.: Once the issue is created, we should also send it to our MARC friends as well.

Avneesh Singh: In the CG repository, we need a new issue concerning AI metadata.
… Information should be in the publication and in the metadata. Metadata is a broader scope.

George K.: In the Reading Systems call, I took the transcript and emailed it to everyone. I could take that and find a reference to the language in the EAA.

Avneesh Singh: Gregorio might have that.

George K.: I will start the issue and others can add to it. Once we have this issue, we will create some accessibility use cases around it.

Avneesh Singh: Use cases could be added to the issue itself.

Topic 4. Any other business

Avneesh Singh: We may take next week off due to a W3C Annual Consortium Member meeting. We will decide on Tuesday if we have some very pressing agenda items.

Original raw minutes:

https://www.w3.org/2026/09/17-publishing-a11y-minutes.html

## Joint Accessibility TF meeting (PMWG + Publishing CG), held on September 10, 2026

Present: Avneesh Singh, Charles L., Dale Rogers, Gautier Chomel, George K., Gregorio P., Josh Griggs, Jonas Lillqvist, Sagiv, James Y.

Chair: Avneesh Singh

Scribe: Charles L.

Meeting minutes

Topic 1: Pull request for extended descriptions explainer, addressing APA feedback:

Avneesh Singh: [https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md](https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md)

Avneesh Singh: [https://github.com/w3c/publ-a11y-extended-desc/issues/19](https://github.com/w3c/publ-a11y-extended-desc/issues/19)

Avneesh Singh: We discussed feedback from APA. Gautier has prepared a PR to address the concerns raised by APA.

Gautier Chomel: The PR adds additional information about aria-flowto and aria-describedby.

Avneesh Singh: George, Charles, and one more person have reviewed the PR.

Gautier Chomel: The PR clarifies aria-describedby and its support by assistive technologies.
… It also explains how the content is flattened, including the backlink.

Avneesh Singh: Let's give everyone some days to review and approve the PR before merging it.

Gautier Chomel: I added the new text in the issue itself.
… I also added a note on aria-details support.
… I added information about RDF rel types and aria-controls pointing to an image.
… I added additional information to clarify why these approaches are not desirable.
… I suggest adding a new section explaining what is in scope and out of scope.
… I am not sure about the level of assistive technology support for aria-flowto. It cannot be used as a replacement for a link.

Jonas Lillqvist: Supplementary metadata, supplementary content, perhaps? It is not just a string of text.

Gautier Chomel: I agree with you. We need to change that language.

George K.: Is it going into both the document and the issue, or only the issue?

Gautier Chomel: Both.

Avneesh Singh: Let's also add links to the issues that have been opened.

Gautier Chomel: [https://github.com/w3c/publ-a11y-extended-desc/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22APA%20Feedback%22](https://github.com/w3c/publ-a11y-extended-desc/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22APA%20Feedback%22)

Avneesh Singh: Let's wait two or three days before merging, to give everyone enough time to review.

Gregorio P.: Should we leave the issues open?

Avneesh Singh: Yes.
… Merging the PR is okay.

Gregorio P.: As soon as we are ready, we can reply to APA that we are ready for their review.
… Replying to everyone on the email is fine.

George K.: We will merge the PR that addresses the questions, leave the issues we created from their email open, and refer to those issues. We can close them after APA has reviewed everything.

Gautier Chomel: Should I merge the PR? I fixed the issue Jonas brought up.

Avneesh Singh: Let's wait until Tuesday and then merge it if there are no further comments by then.

Topic 2: FXL accessibility documents:

Avneesh Singh: Is there anything to discuss?

Avneesh Singh: [https://github.com/w3c/epub-specs/tree/main/wg-notes/fxl-a11y-tech](https://github.com/w3c/epub-specs/tree/main/wg-notes/fxl-a11y-tech)

Gregorio P.: If we look at EPUBs with interactivity, 95% are in fixed layout.
… So this is definitely an issue. Some big players do not allow interactivity, such as JavaScript, so most fixed-layout EPUBs are not interactive.
… Given these two things, using JavaScript in an accessible way could be a huge rabbit hole that we could get caught up in. There are accessibility techniques for the Web, so removing it completely seems problematic.

Avneesh Singh: I agree this is the right approach, but it is a can of worms to explain accessible interactivity. We can just provide a couple of sentences and links to WCAG and ARIA techniques for this.
… Matt G. also mentioned this, and we should not try to define everything. This was the approach in the DAISY Knowledge Base.

Gregorio P.: I will reread the document from the beginning once it is stable.

Avneesh Singh: Once Charles's new update is added and merged, Gregorio can do a full review.

Gregorio P.: There are two PRs open waiting for Ivan and Matt's reviews.

Avneesh Singh: Add a comment to those open PRs asking whether they are okay to merge.

Topic 3: Discoverability and inline metadata for AI-generated accessibility content in light of EU transparency requirements:

Avneesh Singh: [https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)

James Y.: The EAA states that when you use AI, you need to declare it in an obvious manner at the first instance of use, at least as interpreted by T&F.
… Alt text is where it gets difficult, as it would appear in the alt attribute. If I use AI-generated content in every alt text, what is the best practice here?
… We need to provide guidance for publishers.

Avneesh Singh: What are European publishers doing now?

Gregorio P.: We are just not looking at it, as it only got enacted in August.

Avneesh Singh: The accessibilitySummary could provide this information, but this is not machine-readable.
… We need to consider this.

Jim: Is Schema.org doing anything about this?

Gregorio P.: This is very new. Some guidelines should arrive in the next couple of months from the European Commission. We should ask the Publishing Business Group.
… AI voices and synchronization for Media Overlays could also be relevant.

Avneesh Singh: Christina is co-chair of the Business Group, and there is a meeting coming up.

Charles L.: We may need to add new metadata to EPUB and look into ONIX to see what they might be doing. Is this something to get into EPUB 3.4, or should it be added to the new charter for the next version?

George K.: Reviewed by AI versus generated by AI.

Avneesh Singh: If humans are in the loop, then this AI requirement for metadata may not be needed.
… George, you can send a note to Graham, as their next meeting is coming up.
… An EPUB 3.5 vocabulary might be an idea, added to EPUB metadata.

James Y.: If a human assumes responsibility, then the AI flag is not needed, but the original content written by AI should still be retained.

Gregorio P.: I will send a note to Christina to bring this up with the Business Group.

Avneesh Singh: It is just come out so we will get some clarity from the EU in near future. Is there any other action that we need to take now?

George K.: James, can you repeat what you mean about publishers retaining it?

James Y.: Publishers should retain the information that AI was originally used. AI-generated content that is subsequently reviewed by a human should not lose that detail. The best practice should be to always record it. In real world practice human review may not always mean effective human review

Original raw minutes:
https://www.w3.org/2026/09/10-publishing-a11y-minutes.html


## Joint Accessibility TF meeting (PMWG + Publishing CG), held on September 3, 2026

Present: Avneesh Singh, Charles L., Dale Rogers, George K., Gregorio P., Josh Griggs, Jonas Lillqvist, J. Saiya, Gautier Chomel

Chair: Avneesh Singh

Scribe: Charles L., Gregorio P.

Topic 1: Next steps for FXL accessibility documents

Avneesh Singh: https://w3c.github.io/epub-specs/wg-notes/fxl-a11y-tech/

Charles L: We had a meeting with Wendy this week to understand if we can help with editing the document. Gautier and I are working to help.
… There are sections in the document where some content is needed.
… Wendy made a PR with some content.
… I am working on some other sections, mainly pointing to EPUB Accessibility 1.2, where there is nothing specific for FXL publications.
… The idea is to finalize the document.

Gregorio P.: I think that with joint effort we can reach a good status to present it as a draft.

Topic 2: Feedback from APA participants for extended descriptions explainer

Avneesh Singh: Some months ago, we sent this document as a proposal to APA.
… Now we have received some feedback. I have listed the feedback in the agenda email. First feedback is about the missing mention of aria-describedby.
I think we can mention it.

Gautier Chomel: We have a section in the document where we can add it.

George K.: They mentioned aria-details.

Gregorio P.: Right. In the "Recommended technique: identify a link or extended description with aria-details" section, we have a paragraph with the limitations.

George K.: There is an NVDA extension, but the user experience is not that good, and it is not well supported by other screen readers.

Avneesh Singh: We should add this lack of support to the document. Do we mention RDFa and rel?

Gautier Chomel: Yes, both
… We mention that it will require an ingestion phase.
… We also need to mention aria-flow.

Avneesh Singh: 2.4. Could the solution for search and agents be different to that for AT?

Gregorio P.: https://github.com/w3c/publ-a11y-extended-desc/blob/main/README.md

Gregorio P.: If we transform the email into a GitHub issue, this might be a good way to proceed.

Avneesh Singh: Yes, fine.

Gautier Chomel: We have an implementation showing how it can work in reading systems, in Thorium Reader for iOS.

Avneesh Singh: Is it a beta version?
Gautier Chomel: Yes.

Jonas Lillqvist: I have tested the aside techniques with aria-describedby and aria-details, with NVDA and Thorium.
… Nordic Special Libraries use aria-describedby to link an image with the extended description.
… When you read in a linear way with NVDA, the screen reader does nothing.
… But if you navigate by images, you get the description.
… But in a flattened way, without any structure.
… With aria-details, the fact that the image has details is announced during continuous reading, as well as when navigating by images.
… Then you have to use the keyboard shortcut, and you get the description, but without the semantics.

George K.: Are you using any NVDA extensions?

Jonas Lillqvist: No, it is native.

Gregorio P.: Did you test it with other ATs?

Jonas Lillqvist: No.

Avneesh Singh: In JAWS, I don't think there is a shortcut, it mainly announces “has details”.
… In our techniques for publishers, aria-details points to the link.
… How can we respond? Do we need some clarification?
… For the search related point 2.4, Maybe we can ask them to explain better.

Avneesh Singh: Maybe Gautier can make a proposal to edit the document and improve it based on their feedback.

Gregorio P.: Next is ARIA-Controls. aria-controls is usually for UI. You say the button controls the popup; it must be on the same page, and one element controls the other's visibility.
… For interactive UI.

Topic 3: Where should we keep the minutes of joint meetings?

Avneesh Singh: We have merged the two task forces of the two groups (PCG and PMWG).
… We have to discuss how to manage the minutes and the IRC channel.
… Publishing the PCG minutes is simpler, but the PMWG minutes go on the PMWG repo and the link is displayed on the main page.

J. Saiya: The wiki page in the GitHub repository is getting quite long. If we continue to use that, the page should be split somehow.

George K.: I think the PCG has more visibility.

Gautier Chomel: Both sets of minutes are public. PMWG gives more visibility to the Working Group.

Avneesh Singh: Maybe we can use the PCG minutes in the wiki, and then link from the PMWG minutes to the PCG minutes.

… For the IRC, maybe we can use a new channel, like #pa11y.

J. Saiya: Maybe something with "tf", such as #pub-tf-a11y.

Dale Rogers: Are the IRC and repository independent from the charter?

Avneesh Singh: The CG does not have a charter. The TF is quite independent.

J. Saiya: #pub-a11y-tf is a possibility.

Avneesh Singh: The only case when we may have some issues with the two TFs in a joint meeting is when we may vote on a specific document of PMWG.
… In that case, only PMWG members can vote.

Gautier Chomel: I suggest aligning the GitHub name with the IRC channel.
Gautier Chomel: #publ-a11y

J. Saiya: The name of the repository is publ-a11y?
… The more that we can unify the names, the better, in my opinion.

Avneesh Singh: pub-a11y

Avneesh Singh: Okay, let's use #pub-a11y.

Dale Rogers: +1

Avneesh Singh: Right now we have #publishingcg for CG IRC. For making it meaningful should we use #publishing-a11y

Gautier Chomel: I think #publishing-a11y is clearer.

Avneesh Singh: Okay for #publishing-a11y.

J. Saiya: +1 for #publishing-a11y.

Charles L.: Is someone going to TPAC?

Gautier Chomel: I will.

Avneesh Singh: Me too.

Original raw minutes:
https://www.w3.org/2026/09/03-pmwg-a11y-minutes.html
## Minutes of Previous Meetings
* [Minutes of Publishing Maintenance WG Accessibility Task Force](https://w3c.github.io/pm-wg/minutes/
)
* [Minutes of Publishing CG Accessibility Task Force](https://github.com/w3c/publ-a11y/wiki/Minutes-of-Publishing-CG-Accessibility-Task-Force-)


