## Platform

Animation can be use in Library that have Xamarin.Forms package.

## Usage

Assume that you have an **Entry** named **MyEntry**.

``` cs
MyEntry.FontAttributeTo(FontAttributes.Bold, v => MyEntry.FontAttributes = v, 1000, Easing.SpringIn);
```

The first parameter is the **FontAttributes** you want.