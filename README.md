# Complex Legal Tools Project, web version

The built game, hosted with GitHub Pages. The Unity project is in `ComplexLegalToolsProject`.

## Updating after adding events

1. Close Unity, then in `ComplexLegalToolsProject` run:

   ```powershell
   & "C:\Program Files\Unity\Hub\Editor\6000.5.9f1\Editor\Unity.exe" -batchmode -quit -projectPath . -executeMethod CommandLineBuild.Web -logFile Logs\web-build.log
   ```

2. Copy everything in `ComplexLegalToolsProject\Build\Web` over this folder (keep `.nojekyll` and this README).
3. Commit and push in GitHub Desktop. The page updates within a few minutes.

After the page opens, give it a few seconds before pressing **Start**: the button only works once
the main game has loaded in the background.
