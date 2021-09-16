**Slider** is the main component of the structure. It acts as a container for the slides container and the pagination.

```js
<Slider slide={slide} totalSlides={totalSlides}>
  ....
</Slider>
```

**Slider** accepts the following properties:

| Property           | Description                                                          |
| ------------------ | -------------------------------------------------------------------- |
| `slide`            | the actual slide                                                     |
| `totalSlide`       | the total amount of slides                                           |
| `isSliderVertical` | changes the scrolling from horizontal to vertical, false by default  |

## 📚 The Main Structure
The basic structure of the **Slider** component is:

```js
<Slider slide={slide} totalSlides={totalSlides}>
   <SlidesContainer>
     <Slide>Slide 1 content</Slide>
     <Slide>Slide 2 content</Slide>
   </SlidesContainer>

   <SliderPagination>
     <Button label="Prev" onClick={decrementSlide}/>
     <Button label="Next" onClick={incrementSlide} />
  </SliderPagination>
</Slider>
```

The Slider can optionally contain the **ProgressBar** component, used to see the progress in your slider.
The ProgressBar accepts one property: _isProgressBarVertical_, changing the scrolling and the styling of the component (false by default).

```js
<ProgressBar isProgressBarVertical={isProgressBarVertical} />
```

## 📁 SlidesContainer
This component contains all of our **Slides**.

Each **Slide** can optionally contain:

- a **SlideHeader**;
- a **SlideContent**;
- and a **SlideFooter**.

Inside each of these components, can optionally be found

- a **SlideTitle**;
- and a **SlideDescription**.

```html
<Slide>
  <SlideHeader>
    <SlideTitle>Title</SlideTitle>
  </SlideHeader>
  <SlideContent>
    <SlideDescription>Description</SlideDescription>
  </SlideContent>
  <SlideFooter>Footer</SlideFooter>
</Slide>
```

## 📖 SliderPagination

This is the pagination container, which can contain:

- two **Buttons** and / or the **Bullets** component;

```js
<SliderPagination>
  <Button label="Prev" onClick="{decrementSlide}" />
  <Bullets jumpToSlide="{jumpToSlide}" />
  <Button label="Next" onClick="{incrementSlide}" />
</SliderPagination>
```

### Buttons

**Buttons** come with two different functions: _incrementSlide_ and _decrementSlide_ used to switch between slides.

You can attach a label or pass a content inside of them:

```js
<Button onClick="{decrementSlide}">Prev</Button>
<Button label="Next" onClick="{incrementSlide}" />
```

You can also create a "_button icon_":

```js
<Button isIcon={true}>your svg / img</Button>
```

### Bullets

**Bullets** come with the _jumpToSlide_ functions which allows the user to jump to a specific slide by clicking on each bullet.

```js
<Bullets jumpToSlide="{jumpToSlide}" />
```