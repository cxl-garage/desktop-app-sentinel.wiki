Sentinel Desktop allows users to execute [Conservation X Lab's](conservationxlabs.com) image processing models entirely offline via their own computers.

> [!WARNING]
> This manual is still being written and is not ready for distribution.


#### Table of Contents

- [Installation](#installation)
  - [Pre-requisites](#pre-requisites)
  - [Downloading](#Downloading)
- [Running a model](#running-a-model)
- [Viewing previous results](#viewing-previous-results)
- [Viewing logs](#viewing-logs)
- [Settings page](#settings-page)
- [Known Issues](#known-issues)
  - [Running models on Apple Silicone chips](#running-models-on-apple-silicone-chips)
- [Troubleshooting](#troubleshooting)
  - [Why did my model fail?](#why-did-my-model-fail)
  - [I can't view the images from my previous results](#i-cant-view-the-images-from-my-previous-results)

# Installation

Sentinel Desktop runs on Mac (either Intel or Apple Silicone chips) and Windows computers.

> [!IMPORTANT]
> If you are on a Mac Apple Silicone chip computer, models will execute more slowly and some larger models (such as MegaDetector) may time out. This is because the framework Sentinel uses to execute models ([TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) has not released an Apple Silicon-optimized version yet. 

## Pre-requisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/): needed to run models. The Sentinel Desktop will still run without Docker Desktop, but you will not be able to run models without it.
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving): this is a Docker image used to run machine learning models. This can be downloaded and installed via the Sentinel Desktop app.

> [!IMPORTANT]
> If you try starting Sentinel Desktop without running Docker Desktop or without having installed a TensorFlow Docker image, you will be shown a warning that some dependencies are missing.

![Screenshot of the "Missing Dependencies" warning, with annotated numbers 1 through 6](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/run-your-model.png?raw=true)

This warning tells you which pre-requisites are missing.

To install Docker Desktop, you will need to go to [their website](https://www.docker.com/products/docker-desktop/) to download and install it.

To install TensorFlow Serving, you can do this via the Sentinel Desktop app by clicking the "Install" button and waiting for the installation to complete.

Once Docker Desktop is running and TensorFlow Serving has been installed, the warning will disappear and you will be able to run your models.

## Downloading

_This section will be written once it's determined where Sentinel Desktop can be downloaded from._

# Running a model

When you first open Sentinel Desktop you will be shown the "Run your model" page.

![Screenshot of the "Run Your Model" view, with annotated numbers 1 through 6](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/run-your-model.png?raw=true)

WIP

# Viewing previous results

WIP

# Viewing logs

WIP

# Settings page

WIP

# Known Issues

WIP

## Running models on Apple Silicone chips

WIP

# Troubleshooting

WIP

## Why did my model fail?

WIP

## I can't view the images from my previous results

WIP