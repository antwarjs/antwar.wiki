# Theming

The building blocks of Antwar themes are React components. They serve as templates for posts and pages.


## Required files
There are a few required file in an Antwar theme.

- **Body(.js/.jsx/.coffee)**   
A react component that will be put directly in the body tag and which should render content that all routes of your sites have in common. This component is responsible for rendering its children.

- **Post(.js/.jsx/.coffee)**   
The base component for all blog posts in your site. This file is responsible for rendering the content of the blog post.

- **Blog(.js/.jsx/.coffee)**   
The landing page for your blog. Usually lists all (or recent) blog posts.

## Optional files

A theme can contain any files, but there are a few that antwar core looks for.

- **themeFunctions(.js/.coffee)**   
Functions that hook into component generation. For example if you want to control how url:s are generated or how the content is parsed before it's passed to the components. (Full docs on these functions coming soon).
