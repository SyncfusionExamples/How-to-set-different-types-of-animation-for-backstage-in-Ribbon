# Backstage Animation Sample for WPF Ribbon (Syncfusion)

This sample demonstrates how to configure animation types and durations for the Backstage in a Syncfusion WPF Ribbon application. It mirrors the Office-style Backstage experience and shows how to open/close Backstage via commands, switch animations, and theme the window.

## Features
- Backstage animation type selection
    - provides an ObjectDataProvider named "Animation" that exposes the enum values of tools:BackStageAnimationType for use in the UI.
- Animation duration control
  - [ViewModel/ViewModel.cs](Backstage Animation Sample/ViewModel/ViewModel.cs) handles selection via ExcecuteAnimationCommand and sets ribbon.BackStage.AnimationDuration to 250/300/350/400/450 ms based on the selected RibbonComboBoxItem.
- Open/close Backstage from tabs (MVVM)
  - Home tab open: HomeTabOpenBackstageExecute calls ribbon.ShowBackStage().
  - Recent tab close: RecentTabCloseBackStage calls ribbon.HideBackStage().
  - Help tab close: HelpTabCloseBackstage calls ribbon.HideBackStage().
- Ribbon reference via attached property
  - GetRibbon/SetRibbon/OnRibbonChanged in [ViewModel/ViewModel.cs](Backstage Animation Sample/ViewModel/ViewModel.cs) keep a reference to the Ribbon for command execution.
- Theming
  - [View/MainWindow.xaml](Backstage Animation Sample/View/MainWindow.xaml) applies Office2019Colorful using Syncfusion SfSkinManager.
- Backstage content pages
  - Prebuilt pages for New, Recent, Print, Help, and Information with Syncfusion controls such as ButtonAdv and SfTextBoxExt.

## Getting started
1. Open [BackStage.sln](Backstage Animation Sample/BackStage.sln) in Visual Studio.
2. Build and run the project targeting .NET Framework 4.6, as configured in [BackStage.csproj](Backstage Animation Sample/BackStage.csproj).
3. Ensure required Syncfusion WPF assemblies are referenced (as used in XAML):
   - Syncfusion.Tools.WPF (Ribbon, Backstage, ButtonAdv)
   - Syncfusion.SfSkinManager.WPF (theme)
   - Any additional control assemblies used in XAML (e.g., for SfTextBoxExt)

## How it works
- Animation types
  - In [View/MainWindow.xaml](Backstage Animation Sample/View/MainWindow.xaml), an ObjectDataProvider named Animation exposes tools:BackStageAnimationType values to bind a selector (e.g., RibbonComboBox) that changes Backstage animation type.
- Animation duration
  - In [ViewModel/ViewModel.cs](Backstage Animation Sample/ViewModel/ViewModel.cs), ExcecuteAnimationCommand inspects the selected RibbonComboBoxItem.Content ("250", "300", etc.) and updates ribbon.BackStage.AnimationDuration accordingly.
- Showing and hiding Backstage
  - HomeTabOpenBackstageExecute calls ribbon.ShowBackStage() when opening from the Home tab.
  - RecentTabCloseBackStage and HelpTabCloseBackstage call ribbon.HideBackStage() when leaving those tabs.

## Customization tips
- Change theme: edit SfSkinManager.Theme in [View/MainWindow.xaml](Backstage Animation Sample/View/MainWindow.xaml).
- Add more durations: extend ExcecuteAnimationCommand in [ViewModel/ViewModel.cs](Backstage Animation Sample/ViewModel/ViewModel.cs).
- Modify Backstage content: edit the user controls under [View/Backstage](Backstage Animation Sample/View/Backstage/).

## About the sample
This sample focuses on Backstage animation behavior within a Syncfusion WPF Ribbon. Use it as a starting point to integrate Office-like Backstage with selectable animation types, adjustable durations, MVVM-driven open/close logic, and theming.
