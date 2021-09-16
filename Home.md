<p align="center">
<br/><br/>
<img src="https://i.ibb.co/LJTFkkr/plane.png" width="150px">
<br/><br/>
</p>
<p align="center">☁️ Welcome to the <b>Welcome Onboard</b> wiki! ☁️</p>
<br/><br/>

## ⚙️ Installation

```ruby
$ npm i react-welcome-onboard
$ yarn add react-welcome-onboard
```

## ✈️ Using _Welcome Onboard_
Using **Welcome Onboard** is really simple!

This is the code for a basic slider:

```js
import React from 'react';
import {
  Slider,
  SlidesContainer,
  SliderPagination,
  Slide,
  Button,
  useSlider
} from "react-welcome-onboard";

export default const App = () => {
  const {
    slide,
    totalSlides,
    incrementSlide,
    decrementSlide,
  } = useSlider(1, 2);

  return (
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
  )
}
```
