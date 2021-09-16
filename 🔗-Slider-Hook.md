To use the slider you need to init the **useSlider** hook, used to handle the slider's state.

```js
const { slide, totalSlides, incrementSlide, decrementSlide, jumpToSlide } = useSlider(1, 2);
```

## ⌨️ Arguments
This hook accepts two arguments:

```js
useSlider(1, 2)
```

- **initial slide**: the starting slide;
- **total slides**: maximum slides present in the slider, in our example our slider contains a total slides of 2.

## 📃 Returned Properties

| Property          | Description                                                          |
| ----------------- | -------------------------------------------------------------------- |
| `slide`           | the actual slide                                                     |
| `totalSlide`      | the total amount of slides                                           |
| `incrementSlide`  | a function used to switch from the current slide to the next one     |
| `decrementSlide`  | a function used to switch from the current slide to the previous one |
| `jumpToSlide`     | a function used jump from a slide to another                         |

> For the pagination to work you need to use incrementSlide/decrementSlide or jumpToSlide (or both), or you won't be able to switch slide.

### incrementSlide and decrementSlide
They work together and can be used within the given _Button_ component or inside another component, such a button, a li, a div, etc;

```js
<Button label="Prev" onClick="{decrementSlide}" />
<Button label="Next" onClick="{incrementSlide}" />
```

### jumpToSlide
This functions works alone within the given _Bullets_ component like this:

```js
<Bullets jumpToSlide="{jumpToSlide}" />
```

or can be used on external components as the example below to create a nice looking nav:

```js
<ul>
  <li onClick={() => jumpToSlide(1)}>Home</li>
  <li onClick={() => jumpToSlide(2)}>About</li>
  <li onClick={() => jumpToSlide(3)}>Projects</li>
  <li onClick={() => jumpToSlide(4)}>Contacts</li>
</ul>
```