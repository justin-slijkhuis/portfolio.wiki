# Architecture

As seen in the picture below, I came up with four different architectures which I tweaked a bit to solve the issues I found. This document describes each architecture and will end with a conclusion as to why architecture 3.3 was chosen.

![Architecture drawio](https://github.com/user-attachments/assets/e4a00961-c269-4a7c-b7b9-944d1097263f)

## Frontend Framework and Database

Before we start, some decision were made that aren't really shown in the architecture. One is that the websites are going to be build using Qwik. Qwik is a newer JavaScript framework made by old React developers that is build for speed. Since I have set some high performance standards, this framework is the best choice compared to all the other frameworks. Downside is that the community will not be able to help that much since it is a newer framework.

The other decision is that I will use PostgreSQL. The reason for this is mainly that I really started liking it after using it for a little while. I wanted to use a SQL database since I need the data to be both consistent and related to each other. A NoSQL database like Neo4J would be a good choice for the relations, but a bad choice for keeping data consistent. Neo4J is also way more expensive and harder to host than PostgreSQL. PostgreSQL comes with a ton of features and is very optimized meaning it can be quite quick.

## Shared decisions

Some decisions are shared between the architectures. For example, you don't see any caching in the architecture. This is because caching isn't needed here. The website isn't expected to have a lot of traffic and the data is expected to change a lot. Besides, I am trying to keep the database as close to the website as possible so caching isn't going to be as helpful as other big websites.

## Architecture 1.0

The first architecture is just a website with a database. The portfolio and CMS would be the same Qwik website which is very helpful for building the post part of the CMS. Yet this does make it harder to apply good security since the security needs to be applied to certain URLs instead of the entire website. Since the two are connected, issues in the CMS part could also cause issues in the Portfolio part which might even result in the Portfolio being completely unavailable. This is not a good thing since the portfolio part should always be available.

![Architecture 1 0 drawio](https://github.com/user-attachments/assets/f2286de4-2705-4b93-b4e2-da55983159df)

## Architecture 2.0

The second architecture introduces an API. The reason for this is that it moves the security from the website to the API. This makes it easier to go against SQL injections. It also makes it easy to make sure that I am the only one able to use the CMS. So this solves the security issues. This does introduce other issues like slowing down the website a bit, requiring more time to finish the product, costs go up and there is now a dependency on the API. If the API crashes, then the portfolio does not work. So now either the API or the CMS could crash the Portfolio which is not what I want.

![Architecture 2 0 drawio](https://github.com/user-attachments/assets/c364b706-1d12-4146-b1fc-a25f2e32450d)

To solve some of the issues of 2.0, I made 2.1 which uses GraphQL instead of REST. This is because GraphQL is optimized for retrieving data which is mainly what the Portfolio part does. This would make the website faster and the API less of a bottleneck. Yet this would increase cost even more since GraphQL requires more resources.

![Architecture 2 1 drawio](https://github.com/user-attachments/assets/74e75bb2-45b9-4953-8e23-d98c1a84b2ad)

## Architecture 3.0

The third architecture splits the website into two different websites. One for the portfolio and one for the CMS. This way the portfolio can't break if the CMS ends up crashing. It also allows me to apply the security to the entire CMS website which is located on a subdomain. It is also impossible for the CMS to slow down the portfolio which it was able to before if I were to ever make a coding mistake. Yet the 3.0 version makes implementing the post part of the CMS harder since it does not have the same components unless I copy paste it.

![Architecture 3 0 drawio](https://github.com/user-attachments/assets/b6b579b4-ca4b-4076-b6c7-a41ab0a14bd0)

To fix the issue of 3.0, I made 3.1 which introduces a component library. Both websites import the component library. Changes to the component library will be applied to both websites. However, both do need to install the update which means they could go out of sync. It also adds more complexity to building the websites.

![Architecture 3 1 drawio](https://github.com/user-attachments/assets/b9c93150-86b3-4e5a-b741-5d5c314fb875)

So version 3.2 was made to fix those issues. It introduces a component library server. This is basically a Qwik website which only contains components. Using module federation, both websites can retrieve the components from the component library server. This way they are always in sync. Yet it does increase complexity and cost even more.

![Architecture 3 2 drawio](https://github.com/user-attachments/assets/edc8f488-118a-41a3-88a8-16c81fe4b6ff)

So lastly there is version 3.3 which is quite the same as 3.2. The difference is that the portfolio website acts as the component library server. So the CMS website retrieves the components from the portfolio website using module federation. This way there is no need to host another website which reduces costs and complexity. Yet using module federation is experimental in my book, so this would require another prototype to see if it works.

![Architecture 3 3 drawio](https://github.com/user-attachments/assets/14c1e554-1c20-498b-abcd-9c7988d56da3)

## Architecture 4.0

Then lastly there is architecture 4.0 which is a combination of arhictecture 3.3 and 2.1. It is basically everything described in version 3.3 except for the fact it doesn't directly communicate with the database, but with GraphQL instead. This makes the project more secure. It also makes it easier to scale which could come in handy in the future for the post section. The downside is that it increases cost and complexity even more. It also introduces a dependency on the API which could break the portfolio if the API ever becomes unavailable.

The architecture also includes a Redis database which is used for rate limiting to ensure the API doesn't get spammed. This is a very important feature since someone could try and break the API by sending a lot of requests. This would make the API slow down and eventually crash. Yet Redis is quite overkill. It is only good for when the API needs to scale horizontally, yet I think I can come far enough by scaling it vertically. And even if horizontal scaling is needed, then something like Kubernetes with the Istio Service Mesh could do the job of rate limiting.

So this architecture introduces more cost, more complexity, a dependency that can break the website, gives the ability for others to easily retrieve data about me and for what reason? Of course there are benefits like less security risks and horizontal scaling. Yet security wise it just makes it easier to implement the right security, so I would still need to implement the same security. Horizontal scaling also doesn't seem needed, especially not now.

![Architecture 4 0 drawio](https://github.com/user-attachments/assets/e6bd1118-27b0-4707-b129-4689006bf5d4)

## Conclusion

In the end the decision is to use version 3.3. This means that I will be building the Portfolio and the CMS as two separate websites. Both websites will communicate directly with the database. Security will be build inside the website. For the CMS I can implement checks like IP and device. For the Portfolio website I need to protect against aspects like SQL injection, rate limiting, etc.

The next step is to build a prototype to test module federation in Qwik. This could be a challenge since Qwik does not use Webpack by default, but instead uses Vite. So I need to find a way to get module federation working in Vite while having zero knowledge as to how to implement module federation.
