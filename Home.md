**Welcome to the portfolio wiki! 👋**

Here you can read all about requirements, architecture, designs and more. The in-depth documentation and quick access links can be found on the sidebar on the right.

Below is a summary of all pages. If you wish to read things more in depth, then you can navigate to the page that is specified at the bottom of each section as 'Wiki Page'.

***

## 1. Functional Requirements

The functional requirements are stored in a public Trello Workspace that can be accessed using the link below. The Trello Workspace consists of 10 boards that act as group for requirements. This makes finding and reading these requirements much easier.

[Click here to navigate to the Trello Workspace](https://trello.com/w/portfoliorequirements)

Each board has different lanes that prioritize requirements and keep track of their progress. Both the boards and the cards use MoSCoW prioritization. That combined with the number in the board name specifies the order in which the requirements should be implemented and when a release is possible.

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/1.-Functional-Requirements)

## 2. ISO 25010 Requirements

The non-functional requirements of this project mainly focus on:
* Accessibility
* Performance/Scalability
* Availability/Capacity/Recoverability
* Security/Integrity/Confidentiality
* User Experience/User Engagement

The idea is to have a portfolio that is accessible to many different users to show my knowledge of WCAG. The website needs to be performant, since speed is something I find very important in the things I build. Since it is a portfolio website, it would be weird for it being offline, so it needs to be very available. The functional requirements also focus on a CMS which needs to be secure to ensure someone doesn't change details about me. Then lastly I need to make sure users have a good experience and that the target groups can use my portfolio without issues.

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/2.-ISO-25010-Requirements)

## 3. Architecture Design

A total of 8 architectures have been designed that all focus on the non-functional requirements and the ability to implement the functional requirements. In the end architecture 3.3 was chosen which consists of a single PostgreSQL database that is used by two separate websites. One website is the portfolio which uses the database to display the different projects, experiences, roles, etc. The other website is the CMS which can edit the projects, experiences, roles, etc. The CMS will use module federation to ensure I can implement the visual editor for the posts section. It will retrieve all components from the portfolio and allow them to be used in the CMS.

Advantages of this architecture are mainly in the fact that the CMS is unable to crash the portfolio if any issues arise. This ensures the portfolio stays available no matter what happens in the CMS. It is also cheaper than some of the other architectures that use an API to communicate with the database. Lastly it has improved security since the CMS will run on a different domain that allows the entire website to have the same security like IP or location validation.

![Architecture 3 3 simplified drawio](https://github.com/user-attachments/assets/ca862b17-bf76-46e3-afce-59c702bd1ec5)

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/3.-Architecture-Design)

## 4. Architecture Prototype

[Click here to navigate to the architecture prototype code](https://github.com/justin-slijkhuis/portfolio/tree/development/prototypes/architecture)

There is one thing I needed to validate in the architecture and that is module federation. I had never used module federation before and all I knew is that it was only supported by WebPack while the Qwik framework uses Vite. So I found an NPM package that implements module federation for Vite. Yet I came across an error where Node ESM does not allow importing with the HTTP protocol.

I did some research, tried a ton of fixes, but nothing really worked. So since module federation is not part of the must haves, I decided to let it go for now. However, I did open a discussion on the NPM package GitHub that can be found [here](https://github.com/originjs/vite-plugin-federation/discussions/669). I also asked help on StackOverflow which can be found [here](https://stackoverflow.com/questions/79375328/protocol-http-is-not-support-by-the-default-esm-loader).

After a few comments on the [staging ground](https://stackoverflow.com/staging-ground/79372614), someone came with a different NPM package for achieving the same result. I tried it and came across a new issue which uses require instead of import which ESM does not like. This is added to the StackOverflow page to see if anyone knows what to do.

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/4.-Architecture-Prototype)

## 5. Database Designs

All the database designs are kept as simple as possible by splitting it up per section and per MoSCoW prioritization. These designs brought up some questions and new ideas for the portfolio which have been added to the Trello functional requirements. There is no short conclusion for these designs. So in case you want to see them, then navigate to the database designs page.

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/5.-Database-Designs)

## 6. Posts Prototype

[Click here to navigate to the posts prototype code](https://github.com/justin-slijkhuis/portfolio/tree/development/prototypes/posts)

One of the things that needed a bit of research was how to store posts to be able to display them to the user and how I would edit these posts using the visual editor. As mentioned before, this isn't a must have, so I kept it really simple. The prototype consisted of testing a Qwik functionality which is unable to do what I need to achieve and then I continued with a few extra attempts to see how the post would be stored.

Eventually the result was to store the post using JSON. The JSON would consist of keys that specify the component, the properties and a recursive list of children. The Portfolio will use the JSON to render the post page. The CMS will generate the JSON based on the specified components and selected options.

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/6.-Posts-Prototype)

## 7. UI Design

To be done...

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/7.-UI-Design)

## 8. Front-end Implementation

To be done...

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/8.-Front%E2%80%90end-Implementation)

## 9. Hostrin

To be done...

[Wiki Page](https://github.com/justin-slijkhuis/portfolio/wiki/9.-Hosting)