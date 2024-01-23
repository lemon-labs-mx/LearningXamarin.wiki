In this branch, we will be learning about **Xamarin.Essentials**. <br/>
This is a library available on **GitHub**, developed by the **Xamarin** team! <br/>
You can find the source code [here](https://github.com/xamarin/Essentials) or the official documentation [over there](https://learn.microsoft.com/en-us/xamarin/essentials/).

In the official documents, you will see the whole potential of **Xamarin.Essentials**. <br/>
However, we will only see two main features: <br/>
1.  [Device Information](https://learn.microsoft.com/en-us/xamarin/essentials/device-information?context=xamarin%2Fxamarin-forms&tabs=ios)
2. [Connectivity](https://learn.microsoft.com/en-us/xamarin/essentials/connectivity?context=xamarin%2Fxamarin-forms&tabs=android)


***
Let's start by checking if the library is installed in the project. <br/>
1. Open the project in Visual Studio
2. Check the project solution
3. Open the LearningXamarin shared folder
4. Dependencies
5. NuGet
6. Right-click on it and select **Manage NuGet packages...**

![NuGet Image](https://github.com/Colima-97/LearningXImages/blob/main/Images/L1-Essentials/NuGet.png)

There you can check if the library is installed, probably it already is, just in case 😉. <br/>

# 1. Device information

The device information will help us with different things, for example:

```
// Operating System Version Number (7.0)
var version = DeviceInfo.VersionString;

// Platform (Android)
var platform = DeviceInfo.Platform;

// Idiom (Phone)
var idiom = DeviceInfo.Idiom;
```

Check the operative system (Android 7.0, iOS 8.1), the platform (Android, iOS, macOS), and even if the device is a phone or a tablet.

In this lesson, we are going to display an Android or an Apple image depending on the device platform.

### Add images to the shared project

Normally you have to add the images to each platform, but you have to upload multiple ones in different resolutions. <br/>
Instead, we are going to attach only one and in only one platform, the shared project. <br/>
Open the shared project, create a new folder and name it "Images": <br/>

![Create folder "Images"](https://github.com/Colima-97/LearningXImages/blob/main/Images/L1-Essentials/ImagesFolder.png)

There you can add the images you want, in this case, we are uploading one android and one iOS image. <br/>
You can open the folder or just drag and drop your images there:

![Android and iOS images](https://github.com/Colima-97/LearningXImages/blob/main/Images/L1-Essentials/ImagesUploaded.png)

Please, be aware of the naming of your images, I strongly recommend using Pascal Case or Camel Case ([case example](https://www.educative.io/answers/c-sharp-naming-conventions)) to prevent issues.

### Showing the image depending on the platform

In the [LoginPage.xaml](https://github.com/lemon-labs-mx/LearningXamarin/blob/L1-Essentials/LearningXamarin/LearningXamarin/Views/LoginPage.xaml) create a new row, I added the row as `*` to have the rest of the screen available. <br/>
Create a new image, add these properties but not the image source, it will be added from the code behind. <br/>
The most important one is the `x:Name="icon"` because that's the way we can access the image from the code behind.

![Image in Login Page](https://github.com/Colima-97/LearningXImages/blob/main/Images/L1-Essentials/ImageRow.png)

In the code behind, create a new method to change the image icon. <br/>