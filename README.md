name: Build Prestige Visual Client

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        version: [mc1.21.4, mc1.21.11]
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 21
      - name: Build
        working-directory: ${{ matrix.version }}
        run: chmod +x gradlew && ./gradlew build
      - uses: actions/upload-artifact@v4
        with:
          name: Prestige-${{ matrix.version }}
          path: ${{ matrix.version }}/build/libs/*.jar
