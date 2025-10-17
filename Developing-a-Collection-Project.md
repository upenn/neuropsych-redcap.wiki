## Development vs Production Status

There are two types of development status:

1. A REDCap technical designation of a project being in "Development" or "Production" mode.
2. The BIT designation of a project being in development or ready for collection.

**Data should not be collected if a project is in either development status.**

### REDCap Development vs Production Mode

REDCap indicates whether a project is in "Development" or "Production" in the upper-left under "Project Home and Design". Data should never be collected if the project is in "Development".

When a project is in Development, REDCap allows instant editing to any fields, instruments, or events and any data entered will not be protected from potentially destructive changes. For example, if you delete a field in Development mode any data that existed in that field will now be deleted.

When a project is moved to Production mode any changes to fields or instruments are done in Draft Mode and not on the live version of the project. This protects the data and allows you to see the effect your changes will have in the Online Designer (e.g. deleted fields that contain data, changing the existing coding).

Because we generally develop new projects using existing collection instruments we develop in Production mode. This is done to protect the existing instruments and track changes. It also minimizes inadvertent changes – it is very easy to accidentally rearrange instruments or move fields.

### BIT Development vs Collection Status

BIT "development" vs "collection" status is separate from the REDCap technical distinction. Any project we consider in development is tagged with `#devel` in the project name. Since we generally develop projects in the REDCap "Production" mode this is the development status that needs to be cleared before collecting data. When the BIT team is satisfied all development and testing is complete we will update the `#devel` tag to `#collection` or appropriate designation (e.g. `#consents` for consent projects).

## Building the Project

template

### Adding Clinical Scales

#### Using Existing Scales

Many scales have already been programmed and are available to use. To use existing scales please reference the Neuropsych Self-report Questionnaires and Neuropsych Interview Scales and create a list with the "Neuropsych Scale Name".

If a scale does not have a Neuropsych Scale Name it may be in use but is not integrated and ready to use. For those scales, list the "Scale Full Name" and the "Scale Protocols".

#### Programming New Scales

For new scales that are not already available we need three things:

1. PDF of the source scale
2. DOI of the paper
3. NDAR link

TK example sheet

#### Licensing

For scales that require licensing the agreements must be in place _before_ using an existing scale or programming a new scale.


### Schedule of Administration

You will need to build a schedule that details which instruments are collected at which events. For "flat" collection with only one timepoint or event this will still need to be created to show the order of administration.

TK example schedule sheet

## Testing the Project

### Self-testing

Step through the instruments and events yourself to verify the instruments themselves are correct and administer as expected. For longitudinal projects verify the correct instruments appear at the correct events.

For instruments that are administered as self-report surveys to the participant. It's important to verify them as a participant would see them using the survey links.

Your test record should look as one would from a participant who fully completed the study.


### Test With a Test Subject

Administer the collection to a test participant same as you would to a real participant. In addition to being an additional check on the instruments themselves it will help clarify the administration before using on a participant such as issues with instructions.

Same as above, your test record(s) should look the same as a participant who fully completed the study.


### Testing The Data

Once you have a full set of test data check the data to make sure it appears as expected. Important to go over with your investigator at this stage to make sure the collected data will usable. Check for coding issues, expected variables are entered, etc.

## Before Using For Collection

