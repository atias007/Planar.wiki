# Windows Install Instructions

**<span style="text-decoration:underline;">Prerequisite:</span>**



1. Machine with windows for a server install
2. DotNet 6 installed on the machine ([ASP.NET bundle](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-6.0.13-windows-hosting-bundle-installer))
3. Active directory user & password to run windows service
4. Active directory administrator user to create windows service and run PowerShell
5. SQL Server
6. New empty SQL server database named: Planar
7. Permissions of Read, Write and Execute for the user on the SQL server 
8. Planar.zip file from GitHub
9. Planar-cli.zip from GitHub

**<span style="text-decoration:underline;">Installation:</span>**



1. Prepare connection string (with `Encrypt=False`) to the new Planar database
2. Unzip Planar.zip into `Planar` folder
3. Unzip Planar-cli.zip into `PlanarCLI` folder
4. Edit `appsettings.json` file in `\Planar\Data\Settings folder`
5. Edit `serilog.json` file in `\Planar\Data\Settings` folder
6. Test Planar service by running `Planar.exe` in `\Planar` folder
7. Test service by open <code>[http://localhost:2306](http://localhost:2306)</code> in the browser (2306 is the default port in settings)
8. Test service by open <code>[http://localhost:2306/swagger](http://localhost:2306)</code>  in the browser (2306 is the default port in settings)
9. Test CLI console by running planar-cli.exe in \PlanarCLI folder
10. Create Planar as a windows service by running the command <strong><span style="text-decoration:underline;">(as administrator)</span></strong>: 

    ```
    sc.exe create Planar binpath="{planar folder}\Planar.exe" start=delayed-auto obj={domain name}\{user name} password={password}
    ```


11. Open Planar windows service properties pop-up and set the recovery actions
12. Start the service (from the pop-up or by run `sc.exe start Planar` command)
13. Run the following PowerShell script **<span style="text-decoration:underline;">(as administrator)</span>** to add the CLI folder to PATH environment variable:

    ```
    $Path = [Environment]::GetEnvironmentVariable("PATH", "Machine") + ";" + "{planar-cli folder}"
    [Environment]::SetEnvironmentVariable("Path", $Path, "Machine")
    ```


14. Test again CLI
15. Test again <code>[http://localhost:2306](http://localhost:2306)</code> URL
16. Test again <code>[http://localhost:2306/swagger](http://localhost:2306)</code> URL