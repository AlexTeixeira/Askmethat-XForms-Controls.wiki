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
- **IconLeftOrRightMargin** is the margin you want between the icon and the nearest button border.
- **IconVerticalScale** Scale the image substracting the given number ( in pixel ).

#### XAML :

Add the namespace : 

``` cs
xmlns:controls="clr-namespace:Askmethat.XForms.Controls.Buttons;assembly=Askmethat.XForms.Controls
```

Here the xaml code : 

``` xaml
    <controls:AmcIconedButton 
        TextMargin="20"
        x:Name="AmcBottomBorderEntry" 
        Clicked="AmcBorderEntryClick"  
        TextColor="White"
        WidthRequest="200" 
        BackgroundColor="Navy"
        HorizontalOptions="Fill" 
        Text="Go to Bottom Border Entry" 
        Icon="arrow" 
        IconAlignment="Right"
        IconLeftOrRightMargin="5"
        IconVerticalScale="5"
 />
```

#### Code

``` cs
   new AmcIconedButton(){
        IconAlignment = IconAlignment.Left,
        Icon = "arrow",
        TextMargin = 20,
        IconLeftOrRightMargin=5
        IconVerticalScale=5
   }
```

