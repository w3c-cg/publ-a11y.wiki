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


