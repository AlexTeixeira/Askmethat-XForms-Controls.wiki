## Platform Implementation

In your IOS or Android project


``` cs
AmcBottomBorderEntryRenderer.Init();
Xamarin.Forms.Init();//platform specific init
```

## Usage

Instead of an **Entry**, Use **AmcBottomBorderEntry**.

**PlaceHolder** have the same color of **LineColor** property.
**BackgroundColor** is override to **Transparant**

#### XAML :

Add the namespace : 

``` cs
xmlns:controls="clr-namespace:Askmethat.XForms.Controls.Entries;assembly=Askmethat.XForms.Controls
```

Here the xaml code : 

``` xaml
<controls:AmcBottomBorderEntry 
                BackgroundColor="Navy" 
                LineColor="White" 
                TextColor="White" 
                Placeholder="My Super Entry"
                HorizontalOptions="FillAndExpand"
                />
```


#### Code

``` cs
new AmcMaterialEntry()
            {
                LineColor = Color.White,
                TextColor = Color.White,
                Placeholder = 'My Super Entry',
                HorizontalOptions = LayoutOptions.CenterAndExpand
            };
```


![](https://github.com/AlexTeixeira/Askmethat-XForms-Controls/blob/development/images/Entries/BottomBordererEntry.png)