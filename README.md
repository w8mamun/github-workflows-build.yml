# github-workflows-build.yml
name: Build N2D for Windows

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: windows-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Setup MSBuild
      uses: microsoft/setup-msbuild@v1

    - name: Setup NuGet
      uses: NuGet/setup-nuget@v1

    - name: Restore NuGet packages
      run: nuget restore src/N2D22.sln

    - name: Build solution
      run: msbuild src/N2D22.sln /p:Configuration=Release

    - name: Upload EXE artifact
      uses: actions/upload-artifact@v3
      with:
        name: N2D-Windows-EXE
        path: src/N2D22/bin/Release/*.exe
