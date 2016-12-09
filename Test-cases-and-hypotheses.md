## Introduction

Our team began our first sprint researching the problem space surrounding information sharing; this included reviewing the Privacy Act of 1974, looking into Computer Matching Agreements (CMAs) between agencies, re-familiarizing ourselves with previously conducted Federal Front Door research, and surveying examples of privacy-/security-related interface copy from different organizations. 

Having conducted this initial research, we created a list of ideal test cases — types of agencies who might benefit from (and be interested in testing) our pilot — and a list of research questions and hypotheses.

As we gather more information and (in)validate these initial hypotheses, we’ll update this document, marking previous hypotheses as deprecated and listing deprecation dates.
 
## Ideal test cases

After investigating agencies with complementary benefits (for example, the IRS and the Department of Education), we came up with this list of attributes defining our ideal test cases:

1. A good test case involves data that is somewhat burdensome to replicate — data that people will not simply have memorized, or have at their fingertips.
2. A good test case involves data that is used directly in some determination that an agency makes — for example, the disbursement of benefits. 
3. A good test case involves something that users view as a single task — for example, filling out a single application for a service or benefit.
4. A good test case probably doesn't involve law enforcement data, because a lot of the Privacy Act exceptions and exemptions fall under this category. 
5. A good test case involves data that users wouldn't share with just anyone — for example, a Social Security number, annual income, veteran status, and so on.
6. A good test case involves data that has an accepted canonical source agency in government.
7. Finally, a good test case is one in which users would experience a concrete benefit from sharing their information. In addition, this benefit must be one users couldn’t have realized easily had information sharing not been available. 

We also put together a list of what would have to be true in order to move from this Alpha phase to investing in a Beta phase using real data:

1. What we design would have to be legal according to the Privacy Act of 1974 and its amendment, the Computer Matching and Privacy Protection Act of 1988.  
2. Agencies would have to be willing to share and accept data from each other. 
3. Evidence from the large number of active interagency Computer Matching Agreements, mostly for purposes of validating benefit eligibility of one kind or another, seems to show the core question here is already validated. 
4. Ideally, we’d like to see agencies be willing to refine their data requests so that only those fields that are actually needed are retrieved and transferred as information is shared. (Note: While we don’t consider this a prerequisite for moving from Alpha to Beta, we’d love to see this happen before the Alpha phase concludes.) 
5. The public would have to be willing, in principle, to authorize the sharing of data. 
6. We would have to understand or have a plausible hypothesis for the role of GSA in information sharing between non-GSA agencies. 
7. Agency systems would have to have the capability to match information at the individual record level, securely, and in real time. In addition, they’d need to be able to support the minimal data retrieval principle outlined in item 4. 
8. We would have to create a clear, fair, and safe design that would enable the public to make choices about data sharing authorization in real time.
9. Users would have to experience a concrete benefit from sharing their information — a benefit that would not have been realized easily if sharing of information was not available. Realistically, we won’t be able to test this concept until the beta phase. During the alpha phase (as a precursor), we can test whether the requirement of information sharing to access a certain benefit causes users to abandon the application process. 

## Initial hypotheses

During our initial research phase, we also came up with lists of research questions pertaining to users and agencies, as well as initial hypotheses. We expect our hypotheses will shift with each round of prototype testing, and we’ll add to this document as we refine these hypotheses and develop new ones.

One additional point to note: As we conduct research and formulate new questions to investigate, we must always consider the needs of the broadest possible user base. We recognize that some users will be more comfortable than others with the concept of information sharing, and our goal is to design and test prototypes that appeal to users at all comfort levels. 

### Questions regarding users

* What is the typical user’s baseline level of knowledge re: permissions and privacy settings?
 * How much contextual information will we need to provide?
 * How much technical detail should we include?
 * At what point (content volume) do readers drop off due to disinterest or overwhelm?
* What are our users’ attitudes toward information sharing among federal agencies? 
 * How can we increase users’ comfort level to build trust with users?
 * How can we avoid coercion, especially in instances where a certain agency is the only provider of a service?
* How can we create narrative rhythm in our prototypes?
 * What narrative are we trying to convey via our prototypes?
* What tone should our copy take?
 * How much should our tone deviate from 18F’s standard tone, or should it?
* How should we balance efficiency benefits (for example, not having to enter information over and over again) with security tradeoffs?
* How can we communicate to our users that the agency sites are valid (official)?

### Hypotheses related to users

* Most users have a comparatively limited knowledge of privacy settings, permissions, and the ins and outs of information sharing; for this reason, we’ll need to provide a moderate amount of contextualizing information.
* Although users may recognize the benefits of information sharing between agencies, they still have some apprehensions about the process and may need to be “sold” on the idea; therefore, we’ll need to do a good amount of work highlighting the benefits of sharing and building trust with our users (revised 11/23/16). 
* Despite having hesitations about agencies sharing information, most users are unlikely to read large blocks of body copy; to accommodate this, we should strive to keep body copy short and communicate main ideas through precisely worded headings (revised 11/23/16).
* Most users are hesitant to share personal information and are concerned about their information being inappropriately shared and stored; for this reason, we should use a more formal, official, and straightforward tone (more serious than 18F’s standard conversational tone). This isn’t to say that our tone shouldn’t be friendly; rather, it should be official, friendly, and reassuring.

### Additional hypotheses (added 12/9/16)

After completing our first round of testing, the team came up with additional user-focused hypotheses based on our research findings. These hypotheses informed our second round of research:

* Users would feel more confident with data sharing if they had more information about the data that is being shared, how it will be used, and how it will be stored (or discarded).
* Users will be more likely to engage in data sharing to unlock additional government services when there is no additional information required beyond the information they’ve already provided.

### Questions regarding agencies

* What drivers would encourage agencies to share information with one another? What factors would absolutely quelch agencies’ motivation to share information?
* What information about our work would agencies need prior to signing on?
 * What level of tech literacy/contextual knowledge do agency stakeholders have?
 * What fears and apprehensions do agency stakeholders have?
 * In what format (for example, one sheet, deck, etc.) would agency stakeholders like to receive information?
* What tone should our informational materials take?
* Who are the key decision makers?
* What do current CMAs cover? Do any of them cover real-time transfer of individual records? Would they? 
 * Would 18F/TTS be able to speed up the CMA process? If so, what would that entail?

### Hypotheses related to agencies 

* Agencies are territorial about their data and discount the validity of others’ data; therefore, they’ll need a lot of convincing to become open to sharing info with other agencies.
 * This may be already invalidated — there are quite a few active Computer Matching Agreements between agencies. 
* Data Integrity Boards (heavily mentioned in the guidance on the Computer Matching Act) will be critical for data sharing. 
* The IRS Data Retrieval Tool for FAFSA may be a reusable model — we need to investigate how it works on the technical side.
