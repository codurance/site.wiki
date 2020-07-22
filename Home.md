# Notes on the website development

## UI design system

### What we're aiming for

It's good if the information for a UI design system comes from UI designers. 

Take a look at [our styleguide](https://zeroheight.com/4a8d92689/p/528079-codurance-styleguide) on **[Zero Height](https://zeroheight.com/)** for some of the work done. Sections like [colours](https://zeroheight.com/4a8d92689/p/16e2b2-colours) and [typography](https://zeroheight.com/4a8d92689/p/177fc3-typography) relate to the website UI.

To build a relationship with our designers, get invited to projects like [this one](https://assets.adobe.com/id/urn:aaid:sc:EU:3e8d2e9d-d53f-454c-8bf6-1cf932c28805?view=difile) on **[Adobe XD](https://www.adobe.com/uk/products/xd.html)** and generally just speak to the designers about the design system.

(The sass file with the typography is located in `src/assets/custom/css/_sass/_typography.scss`, for colours `src/assets/custom/css/_sass/_colors.scss`, and for spacing `src/assets/custom/css/_sass/_lateral-spacing.scss`.)

#### Contact the designers

- **in person**
- on **Slack** ([#design-requests](https://codurance.slack.com/archives/CQSK052P8) channel)
- via **Trello** ([Design Requests](https://trello.com/b/z80JOpLp/design-requests) board) or 
- through whatever tools we're using at the time.

### Approach

If we are using the same source of truth (withever one the designers are using) for how the UI should look then we can apply [the Boy Scout Rule](https://medium.com/@biratkirat/step-8-the-boy-scout-rule-robert-c-martin-uncle-bob-9ac839778385) to take little steps closer towards a consistent design system.

### Break points

At the time of writing we have many, many separate media queries all using different breakpoint spread around our SCSS and CSS files. This is because of reasons and history.

With this pull request [#1723](https://github.com/codurance/site/pull/1723) we have the option to start using a consistent set of breakpoints:

- **small** – upto 767px
- **medium** – 768px to 1023px
- **large** – 1024px to 1199px
- **extra-large** – above 1200px

If in doubt about replacing an existing breakpoint with one of these, speak to the designers.

If supplied with a new design and unsure which breakpoints to use, speak to the designers.

[See the description of this pull request for more info](https://github.com/codurance/site/pull/1723)
