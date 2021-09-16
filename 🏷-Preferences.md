**Welcome Onboard** comes with a **usePreferences** hook, used to handle the user preferences and a Preferences component used to print the preferences buttons.

## 🔗 The Hook
To use the **usePreferences** hook just init it like this:

```js
const { preferencesList, setPreference } = usePreferences([
  { label: "adventure", value: "adventure" },
  { label: "comedy", value: "comedy" },
  { label: "fantasy", value: "fantasy" },
  { label: "sci-fi", value: "sci-fi" },
  { label: "thriller", value: "thriller" },
  { label: "horror", value: "horror" },
]);
```

**usePreferences** hook accepts one argument:
- **preferences list**: an array of objects containing all the preferences. Each objects has a _label_ and a _value_;

Users can use the _preferenceList_ variable to check if a preference is selected or not: it returns the preferences array.

## 🔘 The Buttons
You can place the preferences buttons inside your slide of choice by using:

```js
<Preferences preferences={preferencesList} setPreference={setPreference} />
```