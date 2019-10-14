<b>Compiling Super Grate</b> is easy to do; firstly, you need to download and install a copy of <a href="https://visualstudio.microsoft.com/vs/">Microsoft's Visual Studio (VS)</a>. <i>The community edition will do</i> Once done, clone this repository using VS's "Get Started" page. Lastly, open the solution and press the green "Start / Play" button. This will compile and start Super Grate.

To make a release build of Super Grate & create a NSIS installer, do the following:

1. Select "Batch Build" from the "Build" tab in the top menu bar.
2. Check "Release" & "Release_64" then press "Rebuild".
3. Right Click the Solution in the Solution Explorer, and select "Open in Explorer".
4. In explorer, navigate to the "SuperGrateInstaller" folder.
5. Run the "precompile.ps1" file in Power Shell (You may need to <a href="https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-6">set the ExecutionPolicy to Bypass mode</a>)
6. Download and install <a href="https://nsis.sourceforge.io">NSIS</a>.
7. Right click and select "Compile" on the "installer.nsi" file.
8. A file labled "SuperGrateInstaller.exe" should now exist in the "bin" folder.