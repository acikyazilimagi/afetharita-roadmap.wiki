## Introduction

This onboarding document is designed to help you quickly understand what the project is about, how we build the product, how we manage tickets and issues, how we communicate, and where you can find important documents.
Project Description

Afet Harita is an open-source community project that aims to help disaster victims by consolidating data for help on a map. The app is optimized for use on mobile devices, even in poor network conditions, and provides a map with detailed case locations and heatmaps. It provides information on rescue needs, relief aid requests, and confirmed cases in the field. The app also has a filter for time durations, such as last 30 minutes, last 60 minutes, and last 24 hours.
Our target audience is disaster victims, their relatives, civil society organizations, and citizens. We believe that by working together, we can make a difference in the lives of those affected by disasters.

## Communication

We use Discord as our main communication platform. To join the open source community, you should have already joined the [Discord Server](https://discord.gg/itdepremyardim) first. This is the place where you can ask questions, discuss issues with other team members, and stay up to date on the latest developments.
On the Discord, you can find various channels for the project, such as product, front-end, and back-end channels. We encourage you to use these channels to discuss your work, ask questions, and collaborate with the team.
In addition to text-based communication, we also use voice channels for meetings, quick discussions, and sync-ups. This helps to keep the team connected and ensures that everyone is up-to-date on the latest developments.

If you thinking you need some permissions for specific role (i.e. if you do not see the relevant product channel, be sure to ask for the product permission via [#rol-al](https://discord.com/channels/1072074800622739476/1072245731160772768) channel.  
Here are the list of some popular Discord channels for the Afet Harita:

Channel Name & Link | Derscription
-- | --
#duyurular | Official announcments (both post and 15m Town Halls)
#rol-al | Bot powered permission request channel
#afet-harita-product-core | Core PM channel for Afet Harita product managers
#afet-harita-product | Afet Harita's channel for general product information. The same name also applies to a voice channel that the product team uses as their primary meeting channel.
#frontend | You can find and discuss any frontend specific topic in the channel
#afetharita-backend | You can find and discuss any backend specific topic in the channel
#tasarim-ux-ui | You can find and discuss any UI/UX specific topic in the channel

## Ticket/Issue Management

To manage tickets and issues, we use GitHub Issues. When you encounter a bug, have a feature request, or want to propose an improvement, you can open a new issue in the GitHub repository. When you open an issue, be sure to include a clear and concise description of the problem, along with any relevant information, such as screenshots, code snippets, and error messages.
Our team uses GitHub Projects to keep track of the progress of each issue and ensure that nothing falls through the cracks. If you are assigned to an issue, it's your responsibility to update the issue with your progress and let the team know when it's ready for review.
You can the below table to access relevant repositories under the [Açık Kaynak](https://github.com/acikkaynak) GitHub organization:

<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-548ba7b6-7fff-b33c-7d41-44680323d5ff">

Repo Name & Link | Description
-- | --
deprem-yardim-frontend | Main Front-end Repo & Issues & Boards
deprem-yardim-backend | Main Back-end Repo & Issues & Boards
afetharita-roadmap | Product Tasks & Product Docs, & Meeting Notes

</div>

### Issue Types

There are six types of issues in the [afetharita-roadmap](https://github.com/acikkaynak/afetharita-roadmap) project, which is the main repo for product management.

<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-a79495a3-7fff-89af-90bc-b8d85d022b90">

Issue Type | Description
-- | --
Action | Management actions for PMs
Epic | Captures large, complex work across multiple user stories
Initiative | High-level strategic goals and desired impact
Task | Individual actions under user stories
User Story | Desired outcomes for specific stakeholders
Report a security vulnerability | To report any security concerns and/or vulnerabilities

</div>

Each issue type has its own issue template which should be respected by the reporter to ensure the optimal standards by providing the required detail in the template.


## Issue Workflow

<img width="4917" alt="issue workflow" src="https://user-images.githubusercontent.com/3420568/218775300-e35ae959-cde3-4df9-a8f9-a0cbe797e60e.png">

**Open**: This status is applied when a new issue is created and is still being evaluated by the check force team. The check force team reviews issues with the Open status and ensures that they meet our standards. They then remove the `unchecked` label from the issue. The product manager is also responsible for reviewing and approving Open issues by checking and validating the issue and adding the `Approved` label.

**In Progress**: When the PM approves an issue, it is assigned to an engineering team member and moved to the In Progress status. The engineering team member is responsible for making the necessary changes and updating the issue with their progress.

**Testing**: Once the development team has completed their work on an issue, they add the `Waiting Testing` label, and the test team moves the issue to the Testing status. The test team is responsible for reviewing and testing the development work. Once they have completed their testing, they change the label to Tested.

**Release Candidate**: If the test team finds that the development work meets our standards, they approve the issue and it is moved to the Release Candidate status.

**Ready for Production**: Release Candidate status indicates that the issue has been deemed ready for release by the development team. 

**Done**: Finally, when the issue is ready to be deployed to production, it is moved to the Done status.

It is important to follow this workflow to ensure that our issues are properly tracked and managed and that we maintain high standards for our product development. If you have any questions or concerns, please don't hesitate to reach out to your team.

## Design
The product design team uses Figma as our main design tool. You can easily find both Desktop & Mobile designs in the below Figma links.
 
https://www.figma.com/file/sctw6xtcdoFOfmE0gC97Ft/Afet-Harita---Afetharita.com?node-id=134%3A9010&t=uKRDgyHvTyTuB8iN-0

## Documentation

At Afet Harita, we believe that having clear and comprehensive documentation is crucial for the communication and success of our products and the efficiency of our teams. That's why we use GitHub's Wiki pages as our primary source of documentation.

The Wiki pages are easily accessible and regularly updated, ensuring that our product managers have access to the latest information and guidelines at all times. In the Wiki pages, product managers can find information on various topics such as product features, design specifications, development best practices, and more. The pages are well-organized and easy to navigate, making it easy for product managers to find what they need.

We also encourage product managers to contribute to the Wiki pages by updating them with any new information they have or by adding new pages as needed. By doing so, they can help improve the overall quality of our documentation and make it a more valuable resource for the team.

https://github.com/acikkaynak/afetharita-roadmap/wiki 