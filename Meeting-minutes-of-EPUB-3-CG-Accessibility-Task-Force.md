## Minutes of EPUB 3 CG Accessibility TF meeting held on, January 24, 2020, at 14 UTC

Present:
Avneesh, wendyreid, mgarrish, gpellegrino, George, tzviya, Bill_Kasdorf, Luis, Perez, Madeleine

Action Items:

Editors of definitions and Rationales document (Madeleine, George, Charles, Gregorio and Avneesh) to improve the document as per the discussions.

Chair: Avneesh

Scribe: gpellegrino

Topic: Finalize the definitions and rationales for the principles document.

Avneesh: first task is to work on definition of rationals that is on wiki.
Avneesh: https://github.com/w3c/publ-a11y/wiki/Definitions-and-rationales-for-Accessibility-Metadata

Avneesh: we can move to the definitions wiki and it would be good to edit them live

Madeleine: I can do live editing. For writing definitions assigned to me I used old documents
... screen-reader friendly: description on the Wiki
... it's not really formal

Avneesh: do we want to make it more formal?

George: I think it is clear

Tzviya: I think part of the question is who is the audience
... will it go to Schema.org?

Avneesh: the audience are online bookstores (Ingram or Amazon)
... that want to display metadata on their websites

Tzviya: Will we pass this document to other groups in W3C (e.g. WAI)

George: also libraries will use it

Bill_Kasdorf: I'm in Disability Services Office project, I think that less formal and more simple stuff is really useful to DSO

Avneesh: accessibility groups in W3C have an issue with the language they use. One discussion topic of Silver was to simplify the language.

Madeleine: I think it should be less formal

Avneesh: for now let's keep it more user friendly
... it's more guidance, then a standard specification

Madeleine: Rationale: Most available digital books include their content in true text and can report that they are screen reader friendly. Exceptions would include books where critical content is included only in images, such as graphs, charts, or equations presented as images, and books with a fixed appearance created by having an image of each page instead of true text.

Bill_Kasdorf: is it only about books or about resources in general?

Madeleine: the document is about "EPUBs" but we can use publication
... all the instances of "book" will be replaced with "publication"
... next is audiobook

Bill_Kasdorf: at the end of the definition why "it is not required to use the book"?

Madeleine: for example with images

Avneesh: the definition of audiobooks we decided was "significant content can be listened"

Tzviya: An Audiobook is a collection of audio resources grouped together by a reading order, metadata, and resources, all contained in a manifest.

Tzviya: is it intended to cover audiobooks with the new specs in the W3C? or synchronized media?
... general assumption is it will not include images
... are we talking of all versions of audio or pre-packaged media?

Bill_Kasdorf: For me the primary mode of consumption is audio, it is not a supplement to a book

Madeleine: I will take out the work "entirely"

Avneesh: ok, good

Madeleine: rationale for audiobook

George: instead of "text" should we have "publication"?

Madeleine: yes, I will replace it

Avneesh: Next: accessibility summary
... do we want be specific with teachers?

Madeleine: maybe that part can be in the rational instead of the definition

tzviya: I thinks it is better in the rationale

mgarrish: instead of teachers we can use "educators"

Madeleine: rationale
... I prefer "Must be before" instead of "can be made before"
... do we want to put "educators" in the rationale?

George: I think the definition will be used by Search Engines developers, maybe they will never see rationale

Bill_Kasdorf: do we want in the AccessibilitySummary to include what it is not accessible?

Avneesh: it is a different document: AccessibilitySummary document on how to write a good summary. For educators, we can keep it in both rationals and definition, so that people who skip reading one of the two do not miss out. 

Madeleine: EPUB Accessibility Conformance definition

Avneesh: It is accurate but quite complex.
... may we have it more focused definition?

tzviya: is it correct? the value of the field will be "WCAG A/AA/AAA"?

Avneesh: right, or can be another specification

tzviya: what is the values of this definition can take?

mgarrish: it is always a URI: WCAG, EPUB Accessibility Guidelines, or other specifications

Madeleine: in the previous document we said that if it is a known URI (WCAG or EPUB Accessibility Guidelines), the UI should report the LABEL and not the URI

tzviya: I agree with George, it is easy to abuse of this metadata
... if we make it flexible to point to any URI, it will be future proof

Avneesh: do we want "EPUB Accessibility Conformance" as the static label or want to make it future proof by removing EPUB, i.e. instead of EPUB accessibility conformance: WCAG AA, we should have Accessibility Conformance: EPUB Accessibility (WCAG AA)?

Madeleine: in EPUB Accessibility Guidelines you get more than in the WCAG (metadata, etc.)

Avneesh: I think we should remove "EPUB" name to make this document more future proof. In future these guidelines can be used for WP based audio books, web publications and more.

mgarrish: I like the idea to generalize it, so we can make some changes in the future release

Madeleine: +1 for removing "EPUB"

tzviya: where will we remove "EPUB"?

Madeleine: only from the label

tzviya: ok

Avneesh: we can make this change, George can refine the definition

George: all this conformance in W3C can be very controversial
... with the European Accessibility Act it will be applied to all types of publications

Avneesh: George can also fix the rationale

Madeleine: Certified By definition
... do we want to remove "EPUB"?

Avneesh: sure

Bill_Kasdorf: I would say created or published, because usably vendors created them

Madeleine: rationale
... do we want to generalize without pointing to a specific specification?

Avneesh: ok
Bill_Kasdorf: the metadata can be outside the publication

Madeleine: ok so "when the metadata about the publication"...

Avneesh: word "declare" maybe is better than "indicate"

Madeleine: Certifier Credential: description

tzviya: we should uniform the structure of the definition

Madeleine: rationale
... I think it is fine
... I would remove "and conforms to the Accessibility 1.0 specification"

crowd: yeah!

Madeleine: Certifier Report definition
... we can make it similar to the previous ones
... URL or URI?
... is a report or a list of features?

George: it can be any type of report

Mgarrish: URL is more known than URI.

Madeleine: than there is the note "Let’s consider together whether to keep this comment or not"
... about "This is very important as accessibility metadata can be generated by anyone, while an authoritative web page ensures the quality of the work done. "
... we may remove "Third-party"

gpellegrino: it is more about authentication of the certification

Madeleine: what about "verify the accuracy of the metadata"?

Avneesh: it is more about authentication
... of the certification

George: the report can be very detail, or very short

George: scribe+
Tzviya: scribe+ George

George: We are going past the top of the hour. Several people had to drop off.

Avneesh: Should we book another call to finish the wiki, for “Inaccessible” metadata  related discussion I would like to have bigger group.

Tzviya: We can finish up to hazards today.

George: finished certifier report

George: moving to hazards

<George> We finished the hazards. The updates are on wiki page.

Avneesh: Based on availability of group member present, we can keep tentative time of next call as 14 UTC on Jan 31, which is the same time as today. And we can keep 15 UTC as second option. I will ask Gregorio and Charles about their – End of minutes—
Link to original minutes:

http://www.w3.org/2020/01/24-epub3cg-a11y-minutes.html

## Minutes of EPUB 3 CG Accessibility TF meeting held on December 9, 2019, at 16 UTC
Present: Avneesh, George, Julian_Calderazi, gpellegrino, wendyreid, laudrain, romain, laurent_, marisa

Chair: Avneesh
Scribe: wendyreid

Avneesh: The previous meeting for this document was a few month ago
... we got a lot of direction and action items from the meeting
... Gregorio and Charles have made many edits and substantial progress
... so we think it is in time to have another meeting to discuss it
... some other distributors are implementing, and Julian has implemented it

Julian_Calderazi: We implemented it on copyright pages, not on a website.

Topic: Update for the changes made since the previous call:

Avneesh: Gregorio and Charles, can you provide an update?

gpellegrino: Charles and I have split the document into three documents

Avneesh: https://w3c.github.io/publ-a11y/UX-Guide-Metadata/

gpellegrino: the first one is the principles, how to display accessibility metadata
... two techniques, one on ONIX and one on Schema metadata
... techniques for implementers with links back to the principles
... what we need to do in the CG is to elaborate the text on the different forms of metadata
... some of the sections are only titles, no explanation or text
... we need short descriptions for each
... the techniques are ok, please review, but the principles need the most work

Avneesh: From the high level view, the document is designed in two layers, the principles apply to whatever metadata format you use
... the secondary layer is techniques, which would be updated more frequently
... it currently supports ONIX and Schema, but could be expanded to MARC or others
... could we get an update from Madeline for harmonizing schema.org accessibility metadata and ONIX?

Topic: Update for harmonization of schema.org metadata with ONIX accessibility metadata.

Madeleine: The update is that I've been working with Editeur on the schema and ONIX harmonization, there have been some additions to ONIX
... I have a note out to meet with Graham, and I can provide an update once we've met
... there are a few that won't be implemented, that are features of reading systems not metadata
... there are some where, for example "screen reader friendly" but ONIX requires a number of fields and makes it more complicated
... the crosswalk page is complicated in trying to explain that
... I hope to have something clearer in ONIX
... those are some areas I am hoping to see improvement

Gpellegrino: http://www.a11ymetadata.org/the-specification/metadata-crosswalk/

laudrain: I wanted to mention, with Gregorio, we sent to Graham some new codes we wanted to add to ONIX
... I have not heard back about our request

Zakim: laudrain, you wanted to ask julien for web site url

laudrain: we wanted to add codes about tables, content navigation, contracts, complex image descriptions
... we can share that here
... we hope it can be added to ONIX soon
... I had a question about the cross walk, the missing hazard features in ONIX
... is that in review?

Madeleine: The flashing hazard was agreed to be a good addition
... one of the latest versions of ONIX might have it
... I think that the less common hazards (motion simulation and sound) are not included yet
... the most likely outcome is that the flashing hazard will be adopted

laudrain: There's a proposal circulating, we will add it

Avneesh: This is a work in progress, it's a progressive change to the documents

Madeleine: Separating them like this is helpful

Avneesh: Nice to see progress

George: I was in Washington DC last week, we are continuing to try to find someone in MARC.
... they're meeting soon and we'll try to advocate for this
... when we get someone from a different metadata group
... what do we expect them to do?
... create a crosswalk from Schema to their standard?
... once they do that, they can use the UX guide to inform the changes
... is that the work mode we expect?

Madeleine: Yes, the cross walk gives you the basics of where to look
... but the principles and techniques are really useful for implementers
... the community is the best source

George: They would then develop their own techniques

Madeleine: I think so

laudrain: My impression is that MARC is completely new to accessibility and will look at our documents
... there has been some conversion from ONIX to MARC in France
... first they have to consider where and how to add the accessibility metadata to their own standard
... they'll look at the source (ONIX from publishers) and adapt from there
... it's a bit too soon to describe the process

Madeleine: If they don't have it yet, it will be a longer process to add it

George: I believe they have added an accessibility section in the last year, referencing Schema
... but we need a representative from them

laudrain: It would be useful to give me the information before the meeting in January
... if you have any information, I can also do my own research

Avneesh: The outcomes that George mentioned are correct, the crosswalk is what we need, and the priority of metadata item that should be included in cross walk is provided by the principles document. 
... let's move on to the next topic

Topic: Further improvements to the documents:

Avneesh: What are the improvements?
... we have some fundamental pieces there already
... I see the improvements in two parts, the technical improvements
... are there corrections required
... the second level is language/definitions improvement
... I hope many of us have gone through the document

Madeleine: I'm pleased to hear that there's more text to be added
... I'm wondering if there is a good place to draw that text from
... Schema doesn't have the best definitions, but W3C might?
... W3 Web Schemas
... there are some short descriptions, but I don't know if they're suitable
... the accessibility summary has a description we can use
... do we want a definition or an explanation

gpellegrino: I think that the goal in the principles is why this information is useful for the end users
... we don't explain how to represent it
... we need to explain some terms like "screen reader friendly"

Madeleine: I thought we had done that

George: I agree with Gregorio that we find out what we need from schema in terms of definitions and terms, but I am not sure where everything goes
... schema.org is the authoritative place for the information
... once we have it, we have everyone review and sign off
... the question is do we need to have writing assignments and due dates for everyone?

Avneesh: One part is the definitions, do you want contributions in a wiki and then add it to the principles page?

gpellegrino: Something like that, or a shared spreadsheet is useful

Avneesh: Github has the wiki, which we can use

gpellegrino: That's fine

Avneesh: We can work on it in the wiki and then move on to the formal page
... should we open issues in the github issue tracker to log anything we find

Avneesh: https://github.com/w3c/publ-a11y/issues

gpellegrino: I would think that would help

Avneesh: I have provided the link for the tracker
... this is how we can move ahead
... the next question is about editing, Gregorio and Charles are you ok to continue or do you need help?

gpellegrino: I am ok, this is my first time editing a W3C document

Avneesh: Would anyone like to help edit?

Julian_Calderazi: I'll join

George: I can help with writing descriptions
... managing the github docket is not something I'm familiar with

Avneesh: Others can do the commits

Madeleine: I am happy to help if you need another editor, but I'm also happy to help with the writing!

Avneesh: Julian has also volunteered
... what should be the deadline?
... for the first draft

gpellegrino: We need all of the descriptions

Madeleine: is there a submission deadline?

Avneesh: No, there is no external deadline
... the first draft will be all of the definitions and main pieces, small things can be in pending status
... we are also close to the end of the year holidays
... is end of February a reasonable timeline?

Madeleine: End of January for writing submission to be completed

Julian_Calderazi: +1 for end of Feb

Avneesh: We can start the wiki page for the definitions. I can create this wiki page with names of editors assigned.

George: Will the wiki list the missing definitions

Avneesh: Yes, this list in the principles document, we need those defined
... we have a good list of action items
... anything else we want to highlight?
... I have the list, but I will open github issue things
... the main landing page with the techniques
... when you click the links, it opens another pages where we have links for two different set of techniques
... perhaps we should have link to principles, link to schema.org techniques and link to ONIX techniques on the same page.
... other issue is for conformance, right now it is tied to EPUB Accessibility specs (with levels WCAG A, AA, AAA), but what if something is not conforming to EPUB accessibility but to WCAG or something else
... would the better way be to change the placement of the requirement
... it's currently EPUB Accessibility: WCAG etc.

George: Thinking about our future move to becoming more generic for publishing
... we'll probably have to do this for the EU directive
... you might have non-EPUB publications
... it seems like there are EPUB-specific requirements
... that are independent of WCAG
... conformsTo EPUB Accessibility specs, but not WCAG

laudrain: I agree that it could be confusing to have the multiple requirements
... we have this document called EPUB Accessibility that is not just for EPUB
... it's a big question
... I am afraid now that we've started with the ISO process, can we change the name?

Avneesh: Difficult to change the name
... changing might be possible, but we're starting the ISO final ballot now... it would require redrafting

laudrain: I don't want to change the name, but would it help to make the change you're suggesting?

Avneesh: This came from what George mentioned with not all documents being EPUB (web publications, audiobooks, etc)
... it would be helpful to not be so tied up in EPUB3
... one more issue was in ONIX
... when we talk about hazards, it does not say anything about it not being included in ONIX

gpellegrino: Please raise it in the tracker

Avneesh: These were the main issues
... do we want to have another call in January, February?
... is it a good idea to have a call in late Jan or early Feb
... or more frequent calls?

Madeleine: It would be useful to have a working group call for the contributors
... or we can just comment on each other's work
... might be helpful to get together

Avneesh: Perhaps a call in mid-January then
... after everyone returns from the break
... I will send a doodle poll
... anything else?

George: I just want to know when I'm assigned a thing, when you send out the list of definitions, do we have a template
... description followed by rationale, make it standard

Avneesh: I'll create the page

George: Who will write what?

Madeleine: There are 10, 3 people could handle 3-4

George: Unless there's one someone doesn't understand

Avneesh: I can assign them on the wiki page
... all editors are qualified to work on them
... I'll do a random assignment

George: Avneesh is going to send out links to the wiki with work assignments

Avneesh: There's some missing pieces, these need to be fixed

Madeleine: Even just to say it's not available

George: I'm still unclear about the relationship between the principles document and the official information on Schema.org

Charles: when you mention schema you mean W3C's wiki on hazards and things
... we have control over that, Matt and I can edit it
... if there's things missing or need clarification, we can do that

Madeleine: I think we were hoping to take definitions from that page
... but it would be good to share back

Avneesh: When we wrote EPUB Accessibility, we made a lot of improvements to the wiki page based on that as well

Charles: I updated that page when we did that work
... it's not complete
... weren't we also trying to come up with a more formal document?
... the w3c wiki with definitions, there was some objection to it just being a wiki
... it should maybe a note

Avneesh: There was no decision, but it's a concern if the links were normative
... informative links are fine
... for now it is ok
... but in the long term it should be formalized

George: When something is added to schema there is a process?

laudrain: Yes, there's a mailing list

George: We met with Dan Brickley, to get anything into schema you need to go through him/the process

laudrain: You contact the mailing list and there is discussion and it's published if there's no objection

Charles: That's for terms and all of that, we have control over the values

Madeleine: For schema, the web will pick values, but we make our own to be clear

George: Great

Avneesh: thanks everyone!

Original unedited minutes:
https://www.w3.org/2019/12/09-epub3cg-a11y-minutes.html


## Minutes of EPUB 3 CG Accessibility TF meeting held on September 4, 2019, at 16 UTC

Present: Avneesh, gpellegrino, George, Naomi, Bill_Kasdorf,CharlesL, romain, mattg, Madeleine, Amy, JulieBlair

Chair: Avneesh

Scribe: George, CharlesL

Contents

Topic 1:  Introduction of new member:

Madeleine has worked on Access For All, which helped to populate schema.org. She is a metadata expert.

Topic 2: Background and problem statement:

Avneesh: There was a need for presentation of accessibility metadata in a user friendly way.
VitalSource started displaying schema.org accessibility metadata and it was clear from the experience that a user friendly presentation was needed. LIA brought to us the need to include ONIX.
After which we created a task force of Madeleine and Graham for working to harmonize Schema.org and ONIX.
There are also other metadata standards, such as Bibframe and MARC.
This brought forward the need to separate this original document in two layers.
One for principles and one for techniques.
We can update the techniques as more metadata standards become relevant.

Views?

CharlesL1: https://github.com/benetech/UX-Guide-EPUB-A11y-Metadata

gpellegrino +1 to this approach :)

CharlesL1 Here is the link to the new W3C github new home for this work

CharlesL1 https://github.com/w3c/publ-a11y/tree/master/UX-Guide-Metadata

Bill_Kasdorf +1 This is really relevant to something I'm working on right now for client

Avneesh: How do we formulate the principles and the techniques.

Gregorio: the first part of the original document explains what screen reader friendly means.
It explains the high level principles.
In the high level principles, we explain what we need from the metadata.
In the techniques document we explain how to extract this information from metadata.

Avneesh: Should we have different techniques documents for the various metadata types?

Matt: we should encapsulate for each metadata type , but on the other hand you could have the merger.

Bill: One compromise is to put on primary an appendix for others.
It is common for a publisher will work on all three, schema.org, ONIX and MARC.

Charles: To Bill's point. Who is the intended audience? Is it libraries, vendors?
If you are talking about a technique, we hadthe various approaches grouped together. However, because ONIX is so big it blew up in trying to do it.

Bill: Charles point is a goodone.

Charles: answering Bill's points, a simple concept in schema.org might require multiple items inONIX.

Bill: the different metadata idemsare very different.

Gregorio: We can separate the principles referenced them separately.

Bill_Kasdorf: +1 to whatMatt just said about the need to explain the formats

Bill_Kasdorf Good luck explaining MARC. . . .
providing an example Matt; Add on to the idea if it is not simply then it becomes too complex to explain what ONIX or schema is doing.

Avneesh: Do we think Ace or SMART would use these documents?

GEORGE: agree with matt, we are nothere to document ONIX / Schema.

gpellegrino +1 to George

GEORGE: , having a consistent firstpart and then having a technique for schema, and another forONIX / MARC/Bibfram then keep it simple separate and we areproviding an easy to use example of what this can be, and weare providing a user friendly translation of this.

Bill_Kasdorf +1 toGeorge


Matt: SMART would place reference to principles.

Avneesh: So, Ace or SMART would reference the principles 

Romain: We do not need to worryabout the publication process, because this is a note.
We could publish as one document or we could split it.

Avneesh: Let's start with two techniques documents. one for ONIX and one for Schema.org.

George: Not confirmed, but MARCmay be referencing schema.org.

RESOLUTION: We will start with 2 techniques document ONIX and Schema.org

Madeleine will help Charles for schema.org, and Gregorio will takeONIX.

Matt has done a great job in setting it up. so it may be a lot of copy and pasting. Matt can create another techniques document for ONIX.

Bill: Is the principles whatCharles put in? Yes.

Avneesh: Lets start from here. Once The document is split in principles and techniques then we will go into further refinements.

Bill: What would be most useful are the principles. Can I send the link out?

Topic: Timeline and how we work:

Avneesh: Charles and Gregorio, what does your timeline look like?

Charles and Gregorio: We can do draft 1 before TPAC.

Avneesh: Great. And after TPAC we will do a pole for our next call.

Original minutes:
https://www.w3.org/2019/09/04-epub3cg-a11y-minutes.html

