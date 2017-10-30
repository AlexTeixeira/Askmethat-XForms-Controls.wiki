## Platform Implementation

In your IOS or Android project


`AmcBottomBorderEntryRenderer.Init();
Xamarin.Forms.Init();//platform specific init`

## Usage

Instead of an **Entry**, Use **AmcBottomBorderEntry**.

**PlaceHolder** have the same color of **LineColor** property.
**BackgroundColor** is override to **Transparant**

#### XAML :

Add the namespace : 

`xmlns:controls="clr-namespace:Askmethat.XForms.Entries;assembly=Askmethat.XForms`

Here the xaml code : 

`<controls:AmcBottomBorderEntry 
                BackgroundColor="Navy" 
                LineColor="White" 
                TextColor="White" 
                Placeholder="My Super Entry"
                HorizontalOptions="FillAndExpand"
                />`


#### Code

`new AmcMaterialEntry()
            {
                LineColor = Color.White,
                TextColor = Color.White,
                Placeholder = 'My Super Entry',
                HorizontalOptions = LayoutOptions.CenterAndExpand
            };`


![](https://github.com/AlexTeixeira/Askmethat-XForms/blob/development/images/Entries/BottomBordererEntry.png)