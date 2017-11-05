## Platform Implementation

In your IOS or Android project


``` cs
Xamarin.Forms.Init();//platform specific init
AmcIconedButtonRenderer.Init();
```

## Usage

Instead of a **Button**, Use **AmcIconedButton**.

- **Icon** is the string of your icon ( Asset for iOS and drawable for Android ).
- **IconAlignment** is the alignment of your icon (Left or Right)
- **TextMargin** is the margin you want between the text and the nearest button border.