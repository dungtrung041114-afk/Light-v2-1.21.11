.github/workflows/build.yml
name: Build Fabric Mod
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Giai nen ma nguon
        run: unzip -o *.zip
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
      - uses: gradle/actions/setup-gradle@v4
      - name: Bien dich JAR
        run: gradle build
      - uses: actions/upload-artifact@v4
        with:
          name: lightv2-jar
          path: build/libs/*.jar
