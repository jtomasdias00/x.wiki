# CES REPORT
## The issue

In the [issue chosen by our group](https://github.com/empathyco/x/issues/385) the goal is to create an animated placeholder component that acts when hovering over a search box for the [Empathy.co](https://empathy.co/) UI Components library called Interface X.
Empathy is a company that develops products for retail oriented web services both for front and backend operations clustered in what is called the empathy Platform. This paltform is actually used by some companies with extensive active user bases like Carrefour, Pull&Bear, and Kroger.

The proposed solution to the problem involved the creation of a new component that would complement an existing one with the animated text. The necessary customizations available in this component were said to be the following:
- The text of the messages have to be configurable
- The number of different texts is configurable
- The animation can happen on hover
- The animation can happen before the hover

With this issue we also uncovered an overlying problem with Empathy's project which lead to Windows PC's not being able to run their product. This would have been disastrous if it kept in their production level code on the main branch of the repository. Although not an official contribution (since empathy did in fact the code), bug reporting was done in conformoty with the requested data from Empathy and was resolved quickly, as evidenced in [this pull request](https://github.com/empathyco/x/pull/493)

### How alive is the project?

Empathy itself was founded in 2012, however we assume that this project must have started in July 16 2019 due to the fact that it is the date of the first commit action performed on the repository available to the common external contributor. The graph below shows the contributions done to the repository in each month and shows that the repository has been active with a decent number of commits being made each month by a plethora  of contributors, mostly from the company itself with some external ones. With 7 open issues at the time of writting this, 15 ongoing pull requests, 44 stars on github we can say that the project is of a medium size, which is to be expected due to the niche area where it is included.

For further evidence of the livelyhood of this project it is important to note the existence of [contributing guidelines](https://github.com/empathyco/x/blob/main/.github/CONTRIBUTING.md) created in order to streamline both the external development as well as pull request activity and reduce the amount of questions asked by outsiders looking to help.

![Graph](https://user-images.githubusercontent.com/92992717/170297517-5e19d827-4cf5-49b9-a34b-adedb0aea431.jpg)

### How important is it?

The importance of both this project and issue is debatable. The dependability of several organization on this platform is undeniably a big factor on the relevance of the issue, however the fact that the issue itself is a simple animation can make it seem like a small contribution in a gigantic codebase. Still, accessability-wise it makes up for a more user-friendly experience in the search bar, as well as a visually pleasant detail on a webpage. As such the plan was to follow, to the best of the group capabilities, the guidelines and suggestuions made by the repository owners and issue creators.

As for importance on a personal level to the group members, this was their first contribution to an open-source repository meaning that a lot of knowledge was to be gained from this experience, and choosing an easier issue to tackle was important due to the already difficult task of understanding a huge corporative codebase.

### What is it good for?

As previously described, the issue allows for better accessibility and visual improvements on the current Interface X search component, making it a great addition in terms of user experience.

### What are the technologies involved?

The technologies used for this project range from Typescript to Vue, React, Gherkin and by extension of these also HTML, CSS and JavaScript. For this issue, the main ones where the Vue framework and by extension, HTML, CSS and JavaScript. For version control we used Git and as a package manager for the Interface X project it is used NPM. It is also important to note the available documentation of the Empathy Platform at [https://docs.empathy.co/](https://docs.empathy.co/)

### Is the project in a development phase or maintenance/evolution phase?

We assume that the project is still in the development stage - because the main contributors did not yet implement some modules, and there are still some open issues. But, the number of commits is declining. So we assume that the project is in the development phase, but it is slowing down - a common issue with open-source projects, sometimes, they can freeze for a while.

Although not entirely clear based solely on the available information on the company and product, it is possible to assume that Interface X is already a part of the offered services by Empathy, which would mean that it has passed the development phase, but very active on its current maintenance/evolution phase, wanting to phase out new features to their clients.

### Community

Community-Wise we can see that most of the current community is based on the Github repository. Communication is mostly done through comments on the issues and is usually not slow, having replies at most taken 3 days and on the best scenario having been instantaneous.

## Requirements

The requirements proposed for this issue are the following:

- A a user, i want to be able to see the animated text on hover over the search box, so that the user can see the text that is being displayed
- As a developer, i want to be able to configure the text that is being displayed, so that i can customize the text that is being displayed
- As a developer, i want to be able to configure the number of different texts that are being displayed, so that i can customize the number of different texts that are being displayed

## Design

Since this issue is focused on developing a new component for the ```search-box``` module, it is important to understand how the ```x-components``` architecture work.

![x-architecture](https://user-images.githubusercontent.com/92992717/170297653-088208db-cb9c-4b24-849f-4e9a43b65653.png)

The Interface X architecture is designed into separate tiers and elements:
- **Presentation tier** The UI components are mostly responsible for deciding how to show the data. It not only displays data in a user-friendly manner, but it also tracks user interactions and sends events to the Interface X program.
Components can be customized to meet the needs of the client, including custom CSS styles.
- **Orchestration tier** When an event is emitted, other components listen for it and react accordingly. The wiring is the behavioural connection between components via events. The wiring then determines what happens when an event in the Presentation layer is emitted.
Without altering the entire application, the behavior can be changed. Different wire configurations per event are enabled by the event-driven operators in charge of the wiring routing logic.
- **Business logic tier** The business logic tier is responsible for the business logic of the application.
  - Client API actions are generated by UI events. These acts have the potential to change the condition of the ```store```.
  - The ```store``` contains all of the app data that the user should see at any one time.

  The x architecture is based on the ```flux pattern``` provided by the ```vuex``` library.This allows to better manage state in a large scale application.

#### Designing the fix

In order to design the fix the same architecture must be followed.The idea is to create a ```searchinputplaceholder``` that coexists with the ```searchinput``` component.

![InputPlaceholder](https://user-images.githubusercontent.com/92992717/170297772-c397315c-3e0f-4c26-b838-58d6b4cdd920.svg)

### Source code files
The different source files create/changed in order to implement this issue are as follows:
- ```packages\x-components\src\x-modules\search-box\components\search-input-placeholder.vue```
- ```packages\x-components\src\x-modules\search-box\components\search-input.vue```
- ```packages\x-components\src\x-modules\search-box\events.types.ts```
- ```packages\x-components\src\design-system\components\search-placeholder\default.scss```
- ```packages\x-components\dist\types\x-modules\search-box\components\search-input.vue.d.ts```

### Fix source code

To fix this issue we started by creating a new search input placeholder component ```search-input-placeholder.vue```.
This component will hold the placeholder text and the core logic for the animation.
Starting with the html itself:
```html
<template>
  <label ref="placeholder" class="placeholder"></label>
</template>
```

This will hold our placeholder text which will cycle with our ```animatePlaceholder``` method.
```typescript
animatePlaceholder(): void {
      if (this.isQueryEmpty) {
        var array = this.placeholdersArray;
        var element = this.$refs.placeholder as HTMLElement;
        element.classList.add('visible');
        for (let i = 0; i < array.length; i++) {
          setTimeout(function () {
            element.innerText = array[i];
            if (i === array.length - 1) {
              element.classList.remove('visible');
            }
          }, i * 2000);
        }
      }
    }
```
This method is reposnsible for cycling through the placeholder text array and displaying it.
The ```setTimeout``` function is used to set the placeholder text and the class ```visible``` is added to the ```placeholder``` element timing itself with the animations provided by the ```scss``` file created for the purpose.
```scss
.form-group{
    position: relative;
}
.placeholder {
    position: absolute;
    left: 10px;
    top: 12px;
    opacity: 0;
}
    @keyframes fadeIn {
        0% {
            opacity: 0;
        }

        50% {
            opacity: 1;
        }

        100% {
            opacity: 0;
        }
    }

    @keyframes slideIn {
        0% {
            transform: translateY(-30%);
        }

        50% {
            transform: translateY(0);
        }

        100% {
            transform: translateY(30%);
        }
    }

    .visible{
        opacity: 1;
        animation: fadeIn 2s, slideIn 2s;
        animation-iteration-count: infinite;
    }
```
The animation is set to repeat itself and the ```animation-iteration-count``` is set to infinite.

This allow to achieve the desired effect asked for in the issue.

With the animation and the styling done, we can now move on to the ```search-input.vue``` component.
This component needs some changes since the idea of the ```x-modules``` architecture is to create reusable components that communicate with each other. With that in mind the placeholder need to aware of what's going on the ```search-input``` component.
For that we neeed to define ```emitters```. This emitter will be responsible for emitting events across the application. This way isolated components can be notified of changes in the application.
For this issue we need to define a new emitter for when the user hovers over the ```search-input``` component.
```typescript
@mouseover="emitUserHoveringOverSearchBox"
```
After adding this event to the ```input``` tag we also need to define our emitter method.
```typescript
protected emitUserHoveringOverSearchBox(): void {
      this.$x.emit('UserHoveringOverSearchBox', undefined, { target: this.$refs.input });
}
```
After defining the emitter we also need to declare the same in the ```SearchBoxXEvents``` interface located in ```events.types.ts```.
```typescript
export interface SearchBoxXEvents {
  ...
  UserHoveringOverSearchBox: void;
  ...
}
```
This will allow the ```search-input``` component to emit the ```UserHoveringOverSearchBox``` event.
Now that we defined a custom emitter we need to listen for the same in the ```search-input-placeholder``` component.
To do that we must use the ```XOn``` method which receives an emitter name as a parameter followed by our ```animatePlaceholder method```.
```typescript
@XOn('UserHoveringOverSearchBox')
animatePlaceholder(): void {
...
```
Besides that we also need to stop the animation when the user focus the search input. To do that, the already done ```emitUserFocusedSearchBox``` is used on a focus event.
```typescript
@XOn(['UserFocusedSearchBox'])
    stopAnimatingPlaceholder(): void {
      var element = this.$refs.placeholder as HTMLElement;
      element.classList.remove('visible');
  }
```
This will stop the animation when the user focus the search input.

One other aspect that needs to be considered is the ```isQueryEmpty``` property. If the user hovers the search input while there is left over text in the search input, the animation will overlap the text giving it a glitchy behaviour and look. To fix that the animation must not start of there is text in the placeholder.
For that we need to check if the search input is empty on the ```animatePlaceholder``` method.
The query input is a state shared across the different search box components.
```typescript
@State('searchBox', 'query')
public query!: string;
```
By importing the same in the ```search-input-placeholder``` component we can access the query input.
Finally there is a need to make the component customizable when it comes to the number of placeholder text and the text itself.
To do that we need to define a new property ```placeholdersArray``` which will hold the placeholder text. Due to the customization aspect we need to pass this property as a ```prop``` to the component.
```typescript
@Prop({ default: () => [''] })
protected placeholdersArray!: string[];
```
With that everytime someone imports the component it can pass the ```placeholdersArray``` property.
```html
<SearchInputPlaceholder
    :placeholdersArray=""
/>
```

## Submit the fix

As for submitting the fix previously described, we submitted a [pull request](https://github.com/empathyco/x/pull/503) following the appropriate guidelines set by empathy.co and are hoping to get it reviewed and approved soon (as of writting this report, the request is still pending review) in order to be able to both contribute to an open-source repository as well as to make sure that our fix was up to the standards of such a great comnpany and product.



- Bruno Rodrigues (up202103390)
- Tomás Dias (up202103396)
