# CES REPORT
## The issue

In the second [issue chosen by our group](https://github.com/empathyco/x/issues/381) the goal is to separate the logic of highlighting the common part of a suggestion when searching for a product from its base component called ```Base Suggestion ``` for the [Empathy.co](https://empathy.co/) UI Components library called Interface X.


To complete this issue, the task at hand seemed simple, however, due to several communication and comprehension problems, it became quite a challenge. The creation of the component was simple enough, however, the behaviour is not yet used in the available UI functionalities when running and as such the group was only able to test the work done by looking at the codebase in a functional way.

### How important is it?

The issue although simple, reveals itself to be quite important in terms of understandability and good code practices. Since the highlighting feature is used by several other components, moving it to a separate component lessens code duplication and allows for better readability and customizability when creating UI's with the Empathy Interface. This obviously makes the issue important for its creator's at empathy.

On a personal level, the issue was as important as the previous ones in the sense that another contribution to an open-source repository was a great experience to have. However, the more present problems that came up with this issue made it more frustrating to develop.

### What is it good for?

As previously described, the issue allows for better readability and customizability when using Interface X to create UI's as well as removes duplicate code necessities for the next developers to create new components.

## Requirements

- As an Interface X developer I want to separate the logic for highlighting a suggestion into a new component so that I can reuse it without having to duplicate code
- As a user I want to have my suggestions highlight the common part of what it's written so that I can more easily find the one I am looking for



#### Designing the fix

In order to design the fix the same architecture must be followed.The idea is to create a ```highlight``` that coexists with the ``` base-suggestion``` component.
With the knowledge gained from the last issue, this is the thought process that the group followed (schematized in an Activity Diagram) for how should the components work. This was not validated by Empathy so it is wise to take this information with a grain of salt.


![issue2ActivityDiagram](https://user-images.githubusercontent.com/92992717/170298422-a9147fd4-5330-486f-b424-89858b8a7fb1.svg)

### Source code files
The different source files create/changed in order to implement this issue are as follows:
- ```packages\x-components\src\components\suggestions\base-suggestion.vue```
 - ```packages\x-components\src\components\highlight\highlight.vue```
  - ```packages\x-components\src\components\highlight\index.ts```

### Fix source code

To fix this issue we started by analyzing the codebase of the ```base-suggestion``` component.
The purpose of this analysis was to understand what methods needed to be extracted from the ```base-suggestion``` component in order to implement the ```highlight``` component.
From the analysis made, a conclusion was made regarding the methods that needed to be moved to the ```highlight``` component.
The following methods were selected:
 - ```hasMatchingQuery```
 - ```queryHTML```
 - ```splitAt```

These were the components that had a relation between the suggestion and the highlight functionality.

Moving on to the refactoring itself, the first step was to create a new component (```highlight.vue```) that would be the ```highlight``` component.

```typescript
protected get hasMatchingQuery(): boolean {
      return !!this.toHighlight && normalizeString(this.toHighlight).includes(this.toHighlight);
}

protected get queryHTML(): string {
      if (this.hasMatchingQuery) {
        const matcherIndex = normalizeString(this.highlight).indexOf(this.toHighlight);

        const [beginning, matching, end] = this.splitAt(
          this.toHighlight,
          matcherIndex,
          this.toHighlight.length
        );

        const attrsMatching = 'data-test="matching-part" class="x-suggestion__matching-part"';
        return `${beginning}<span ${attrsMatching}>${matching}</span>${end}`;
      }

      return sanitize(this.toHighlight);
    }

    protected splitAt(label: string, start: number, skip: number): [string, string, string] {
      const startPart = label.substr(0, start);
      const matchingPart = label.substr(start, skip);
      const endPart = label.substr(start + skip);
      return [sanitize(startPart), sanitize(matchingPart), sanitize(endPart)];
    }
```
After grouping the different methods ported from the ```BaseSuggestion``` component we need to pass some parameters to the ```highlight``` component.
Two props are defined:
 - ```toHighlight```
 - ```highlight```

```typescript
@Prop({ required: true })
    protected toHighlight!: string;

@Prop({ required: true })
    protected highlight!: string;
```

These two parameters are responsible for holding the full string and the trimmed portion to be highlighted respectively.

After that the component is now responsible just for the higlighting of the ```toHighlight``` string and thus achieving the purpose of the issue.


## Submit the fix

As for submitting the fix previously described, we submitted a [pull request](https://github.com/empathyco/x/pull/506) following the appropriate guidelines set by empathy.co and are hoping to get it reviewed and approved soon (as of writting this report, the request is still pending review) in order to be able to both contribute to an open-source repository as well as to make sure that our fix was up to the standards of such a great company and product.

With this issue however there was a problem. Our group only realized that we had to deliver two issues on a later date, not having requested the assignment of the issue earlier, which lead to a lack of communication with Empathy. Although we take full accountability for this mistake, we were able to successfully perform the task at hand (once again from the functional perspective) thanks to the work previously done in the first issue. However, the lack of UI testing makes the group believe that further work might be necessary.



- Bruno Rodrigues (up202103390)
- Tomás Dias (up202103396)
