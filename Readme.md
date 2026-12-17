<!-- default badges list -->
![](https://img.shields.io/endpoint?url=https://codecentral.devexpress.com/api/v1/VersionRange/128581100/24.2.1%2B)
[![](https://img.shields.io/badge/Open_in_DevExpress_Support_Center-FF7200?style=flat-square&logo=DevExpress&logoColor=white)](https://supportcenter.devexpress.com/ticket/details/E4759)
[![](https://img.shields.io/badge/📖_How_to_use_DevExpress_Examples-e9f6fc?style=flat-square)](https://docs.devexpress.com/GeneralInformation/403183)
[![](https://img.shields.io/badge/💬_Leave_Feedback-feecdd?style=flat-square)](#does-this-example-address-your-development-requirementsobjectives)
<!-- default badges end -->
# BI Dashboard for WinForms - Change Connection Settings Before DashboardViewer Connects to a Database

This example demonstrates how to handle the [ConfigureDataConnection](http://docs.devexpress.com/Dashboard/DevExpress.DashboardWin.DashboardViewer.ConfigureDataConnection) event to change connection settings and provide a password before the DashboardViewer connects to a Microsoft Access database.

> [!NOTE]
> The example uses the `Access2007ConnectionParameters` class to connect to the password-protected *nwind.mdb* file. Install the [Microsoft Access Database Engine 2016](https://www.microsoft.com/en-us/download/details.aspx?id=54920) with the same bitness as the application (x86). The engine bitness usually must also match the bitness of the Microsoft Office installation on the computer.

![](/images/screenshot.png)

## Files to Review 

* [Form1.cs](./CS/Dashboard_ConfigureDataConnection/Form1.cs) (VB: [Form1.vb](./VB/Dashboard_ConfigureDataConnection/Form1.vb))

## Documentation

- [Providing Data](https://docs.devexpress.com/Dashboard/16914)
- [ConfigureDataConnection](https://docs.devexpress.com/Dashboard/DevExpress.DashboardWin.IDashboardControl.ConfigureDataConnection)
- [DashboardSqlDataSource](https://docs.devexpress.com/Dashboard/DevExpress.DashboardCommon.DashboardSqlDataSource)
- [DashboardOlapDataSource](https://docs.devexpress.com/Dashboard/DevExpress.DashboardCommon.DashboardOlapDataSource)
- [DashboardExcelDataSource](https://docs.devexpress.com/Dashboard/DevExpress.DashboardCommon.DashboardExcelDataSource)
- [DashboardExtractDataSource](https://docs.devexpress.com/Dashboard/DevExpress.DashboardCommon.DashboardExtractDataSource)
- [DashboardJsonDataSource](https://docs.devexpress.com/Dashboard/DevExpress.DashboardCommon.DashboardJsonDataSource)

## More Examples

- [Dashboard for WinForms - Define IConnectionStorageService filtering unnecessary connections from app.config](https://github.com/DevExpress-Examples/how-to-define-iconnectionstorageservice-filtering-unnecessary-connections-from-appconfig-t281449)
- [Dashboard for WinForms - Bind a dashboard to a Microsoft SQL Server database file at runtime](https://github.com/DevExpress-Examples/how-to-bind-dashboard-to-sql-server-database-file)

<!-- feedback -->
## Does This Example Address Your Development Requirements/Objectives?

[<img src="https://www.devexpress.com/support/examples/i/yes-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=winforms-dashboard-customize-connection-settings-before-connecting-to-database&~~~was_helpful=yes) [<img src="https://www.devexpress.com/support/examples/i/no-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=winforms-dashboard-customize-connection-settings-before-connecting-to-database&~~~was_helpful=no)

(you will be redirected to DevExpress.com to submit your response)
<!-- feedback end -->
