# How to enable ffimageloading transformation in Xamarin.Forms ListView.

This example demonstrates how to enable ffimageloading transformation in Xamarin.Forms ListView.

## Sample

```xaml
<sync:SfListView x:Name="listView" AutoFitMode="Height" ItemsSource="{Binding BookInfo}" SelectionBackgroundColor="#d3d3d3">
    <sync:SfListView.ItemTemplate>
        <DataTemplate>
            <Grid RowSpacing="0" Padding="0,12,8,0" ColumnSpacing="0" Margin="0">
                <Grid.RowDefinitions>
                    <RowDefinition Height="Auto" />
                    <RowDefinition Height="1" />
                </Grid.RowDefinitions>
                <Grid RowSpacing="0" Padding="8,0,8,10">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="Auto" />
                        <ColumnDefinition Width="Auto" />
                    </Grid.ColumnDefinitions>
                    <ffimageloading:CachedImage x:Name="img" HorizontalOptions="Center" VerticalOptions="Center" WidthRequest="90" HeightRequest="100" DownsampleToViewSize="true"
                                                Source = "{Binding AuthorImage}" Transformations="{Binding Tranformations}">
                        <ffimageloading:CachedImage.Behaviors>
                            <local:Behavior/>
                        </ffimageloading:CachedImage.Behaviors>
                    </ffimageloading:CachedImage>
                    <StackLayout Orientation="Vertical" Padding="5,-5,0,0" VerticalOptions="Start" Grid.Row="0" Grid.Column="1">
                        <Label Text="{Binding BookName}" FontAttributes="Bold" FontSize="16" TextColor="#000000" />
                        <Label Text="{Binding BookAuthor}" Grid.Row="1" FontSize="14"  Opacity=" 0.67" TextColor="#000000" />
                        <Label Text="{Binding BookDescription}" Opacity=" 0.54" TextColor="#000000" FontSize="13"/>
                    </StackLayout>
                </Grid>
                <BoxView Grid.Row="1" HeightRequest="1" Opacity="0.75" BackgroundColor="#CECECE" />
            </Grid>
        </DataTemplate>
    </sync:SfListView.ItemTemplate>
</sync:SfListView>
```

**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12184/how-to-enable-ffimageloading-transformation-in-xamarin-forms-listview-sflistview)**

## Requirements to run the demo

* [Visual Studio 2017](https://visualstudio.microsoft.com/downloads/) or [Visual Studio for Mac](https://visualstudio.microsoft.com/vs/mac/)
* Xamarin add-ons for Visual Studio (available via the Visual Studio installer).

## Troubleshooting

### Path too long exception

If you are facing path too long exception when building this example project, close Visual Studio and rename the repository to short and build the project.
