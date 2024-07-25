Sentinel Desktop allows users to execute [Conservation X Lab's](conservationxlabs.com) image processing models entirely offline via their own computers.

#### Table of Contents

- [Installation](#installation)
  - [Downloading](#Downloading)
  - [Pre-requisites](#pre-requisites)
- [Running a model](#running-a-model)
- [Viewing previous results](#viewing-previous-results)
- [Viewing logs](#viewing-logs)
- [Settings page](#more-models)
- [Settings page](#settings-page)
- [Known Issues](#known-issues)
  - [Macs with Apple Silicone chips](#macs-with-apple-silicone-chips)
  - [Microsoft Windows](#microsoft-windows)
  - [Bugs](#bugs)
- [Troubleshooting](#troubleshooting)
  - [Why did my model fail?](#why-did-my-model-fail)
  - [I can't view the images from my previous results](#i-cant-view-the-images-from-my-previous-results)

# Installation

Sentinel Desktop runs on Mac (either Intel or Apple Silicone chips) and Windows computers.

> [!IMPORTANT]
> If you are on a Mac Apple Silicone chip computer, models will execute more slowly and some larger models (such as MegaDetector) may time out. This is because the framework Sentinel uses to execute models ([TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) has not released an Apple Silicon-optimized version yet. 

## Downloading

_This section will be written once it's determined where Sentinel Desktop can be downloaded from._

## Pre-requisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/): needed to run models. The Sentinel Desktop will still run without Docker Desktop, but you will not be able to run models without it.
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving): this is a Docker image used to run machine learning models. This can be downloaded and installed via the Sentinel Desktop app.

> [!IMPORTANT]
> If you try starting Sentinel Desktop without running Docker Desktop or without having installed a TensorFlow Docker image, you will be shown a warning that some dependencies are missing.

![Screenshot of the "Missing Dependencies" warning](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/missing-dependencies.png?raw=true)

This warning tells you which pre-requisites are missing.

To install Docker Desktop, you will need to go to [their website](https://www.docker.com/products/docker-desktop/) to download and install it.

To install TensorFlow Serving, you can do this via the Sentinel Desktop app by clicking the "Install" button and waiting for the installation to complete.

Once Docker Desktop is running and TensorFlow Serving has been installed, the warning will disappear and you will be able to run your models.

# Running a model

When you first open Sentinel Desktop you will be shown the "Run your model" page.

![Screenshot of the "Run Your Model" page, with annotated numbers 1 through 6](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/run-your-model.png?raw=true)

1. **Select Model:** Select your model's **folder** here. If your model came in a zip file, remember to unzip it and then choose the appropriate folder that contains the `config.json` file. For example, if your model's folder structure is:

```bash
osa_1885_0
├── 1885_2.tflite
├── README.md
├── config.json
└── data
    └── 0
        └── more model files
```
Then the folder you want to choose here is the top-level one ("osa_1885_0). You always want to choose the folder immediately above `config.json`.

2. **Import Dataset:** Select the **folder** containing all the images you want to run your model against. If your images are in a zip file, remember to extract the images first. It is totally fine if your dataset has nested directories. Sentinel Desktop will find all the images within all directories that are inside the folder you chose to import.

3. **Output Style:** Select the type of output folder structure you want after running the model. By default, running a model will **always** create the following: processed images with bounding boxes around any detected animals, a `detections.csv` listing all image files and the detection metadata, and an `output.log` file with the model's logs during execution. However, the way the output images are structured within this output folder varies based on the "output style." There are four choices:
    * Class: this will create an output folder with subfolders for each type of animal that was found (e.g. "Human," "Jaguar," "Tapir,", etc.). A "blank" folder will be created to hold all images in which nothing was found. 
    * Hierarchy: this will create an output folder with subfolders that mirror the folder structure of the input dataset.
    * Flat: this will create an output folder containing all processed images with no subfolders.
    * None: this will not create any processed images. It will only create a `detections.csv` file and a `output.log` file. This is useful for when you only need to know which images contained animals, but you don't actually need the processed images which highlight the detected animals. In that case, the output CSV is sufficient to know which images contained animals.

4. **Confidence Threshold:** Select the level of sensitivity you want for the model. A higher confidence threshold means that the model has to be even more confident before deciding that an animal was detected.

5. **Save results to:** Select the output folder for all processed images. For example, if you choose the folder `"My Images"`, then a subfolder will automatically be created with the name of the model and the timestamp. For example, if you ran the model "jaguar_model" on July 1, 2024, at 10:30 AM (with 15 seconds), then a folder called `"jaguar_model-2024-07-01_10.30.15"` will be created inside `"My Images."`

6. **Processing images panel:** This panel displays your model execution. As images get processed, they will show up here. You can use this to track your model's progress.


# Viewing previous results

![Screenshot of the "Past Results" page](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/past-results.png?raw=true)

Clicking on "Past results" in the left sidebar opens the page shown above. Here you will be able to see a summary of all past model executions you've done. It is sorted by date, with most recent executions at the top. In each summary you will be able to see the number of images that were processed and how many were empty (i.e. no animals were detected) and how many had "Objects" (i.e. animals) that were found. The term "Objects" is used as this is a more general term for a detection because, technically, a model can be trained to find any type of object, not just animals.

> [!IMPORTANT]
> Remember that this app works entirely **offline**. This means that the images are stored in your local hard drive, in the output folder listed next to the "Saved to folder" label. Your processed images are **not** stored in the cloud. This means that if you were to manually rename, move, or delete the output folder then they will no longer show up in this page, because they will no longer be where Sentinel Desktop expects them to be. In that case what you'd see is the following:

![Screenshot of the "Past Results" page when an output folder cannot be found](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/past-results-not-found.png?raw=true)

In the screenshot above, we see a model execution from July 11 (7/11/2024) but where the output folder could not be found.

Remember that all images are stored locally (not in the cloud), so this does not mean your processed images have been lost. They are still in your hard drive. This just means that Sentinel Desktop cannot find them because the original output folder may have been renamed or moved. You can fix this by clicking "Update directory" to tell Sentinel Desktop where the new location of the output images are. This will then map the July 11 model execution to the new output folder so that the images can load.

# Viewing logs

![Screenshot of the "Logs" page](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/viewing-logs.png?raw=true)

If you click on the "Logs" button in the left sidebar you will be taken to this page. From here you will see a list of every model execution you have run. If you click to expand any of these, you will see the detailed logs from each model execution. If anything went wrong during the model execution, you can click on the "Report issue" button to send an email to CXL support. Click on "Download log file" and attach the log file to your email so that the CXL team can review it.

Other than reporting issues, this page should be rarely (if ever) needed.

# More Models

![Screenshot of the "More Models" page](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/more-models-page.png?raw=true)

Clicking on the "More Models" button in the left sidebar opens this page. Here you can click on "Browse Now" to browse CXL's marketplace of machine learning models.

> [!IMPORTANT]
> This is the only part of the app that requires internet connection. Models cannot be downloaded while offline; you need internet connectivity to download a new model. Once a model is downloaded and stored in your computer, you can then use Sentinel Desktop to run this model while disconnected from the internet.

# Settings page

![Screenshot of the "Settings" page with annotated numbers 1 and 2](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/settings-page.png?raw=true)

Clicking on the "Settings" button in the left sidebar opens this page. Here you can see the status of the pre-requisites needed to run models in Sentinel Desktop.

1. Docker Desktop status: this section tells you if [Docker Desktop](https://www.docker.com/products/docker-desktop/) is installed **and** running. If not, manually start Docker Desktop (or install it first, if you haven't already). Sentinel Desktop cannot install and run Docker Desktop for you.

2. TensorFlow status: this section tells you if the [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) Docker image is installed. Sentinel Desktop uses Docker Desktop to run the TensorFlow Serving image, which is what actually executes the models! Without TensorFlow, your models cannot run. Fortunately, this image can be downloaded and installed straight from Sentinel Desktop. If it is not installed already, you will see an "Install" button here. Click on it and wait for the installation to complete.

# Known Issues

## Macs with Apple Silicone chips

**Models run slowly or time out**

Unfortunately, [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving) (which Sentinel Desktop relies on to execute machine learning models) has not been optimized for Apple Silicone chips. This is an ongoing problem the TensorFlow community [has been asking](https://github.com/tensorflow/serving/issues/1948) to [have solved for years](https://github.com/tensorflow/serving/issues/1816), but as of today TensorFlow Serving can run on Apple Silicone chips but it is very slow. This means that smaller models will run successfully, but slowly, whereas larger models (such as MegaDetector) may time out and fail to complete.

Running models on Macs with Intel chips or Windows computers will not face this problem. Unfortunately this is a problem that must be resolved by TensorFlow to properly support Apple Silicone chip computers in their Serving image.

## Microsoft Windows

**Windows' folder picker does not display `config.json` when selecting a folder that contains a model**

In the "Run your model" page, you need to select a folder that contains the model you want to run. A model is actually a folder containing a collection of files, so it can be tricky to know which is the correct folder to choose that encapsulates the model. If you select the wrong folder, Sentinel Desktop will not be able to run the model.

The easiest guideline to follow is that any valid model will contain a `config.json` file. So the folder to select is the one containing the `config.json` file. However, in Windows, the file explorer does not display individual files, it only displays folders. Which means in Windows it can be tricky to determine if you are selecting the correct folder if you cannot see the `config.json` file. You may have to do some trial and error. If your model fails to run instantly, then it's likely you chose the wrong folder and you can simply try again by selecting a new folder either a level up or down.

Unfortunately, the inability to display files when in folder-picker mode is a limitation of the Windows operating system and not something we can work around.

## Bugs

These are issues we have found that we are aware of and that need fixing. This section of the User Manual is intended for bugs that we think you are likely to encounter, so if you encounter an issue please check this section first to see if it's already on our radar. For an exhaustive list of **all** issues, please go to the [Issues](https://github.com/cxl-garage/desktop-app-sentinel/issues) section. If you encounter anything not in this list, please [open a New Issue ticket](https://github.com/cxl-garage/desktop-app-sentinel/issues/new).

**List of bugs:**

- [ ] The downloaded log file from the "Logs" page does not match exactly the logs shown in the app. Specifically, only the first line of an error is shown in the log file, rather than the fully expanded error.

# Troubleshooting

## Why did my model fail?

There are many reasons a model may fail to execute or to complete.

1. The model may be misconfigured.
    * Open the model's folder and verify that the following items exist: a `config.json` file and a folder named `data` that contains another folder named `0` (the number zero).
    * The `config.json` file may be misconfigured. Open this file and verify that the following keys exist: `"inputSize"` mapped to an integer and `"framework"` mapped to either `"AutoML"` or `"YOLOv5".
    * If you are not sure if your `config.json` is correctly configured, send it to CXL for verification.
2. The model may have run out of memory during execution.
    * By default, Sentinel Desktop attempts to run models on 3 threads in parallel, so that 3 images can process at a time. This reduces processing time of datasets significantly. However, some models (such as MegaDetector) are large and require a lot of memory to run, making it prohibitive to run multiple threads at once on personal computers. Sentinel Desktop detects when it runs out of memory and automatically attempts to run the model again with two threads, and then with one thread if it fails again. If it still fails after attempting to run on a single thread, then it's likely you may have to adjust your memory settings in Docker.
    * Open Docker Desktop, go to the Preferences page, select Resources, and increase the Memory slider to 12 GB or higher (some models may require up to 16 GB to run).

![Screenshot of Docker Desktop's "Preferences," in the "Resources" tab, with an arrow pointing to the memory slider saying "Adjust this"](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/docker-memory.png?raw=true)

Importantly, avoid increasing Docker's memory usage to exceed your computer's total RAM. On a Mac, you can find your computer's total RAM by clicking on the Apple logo in the top-left of your screen and selecting "About this Mac." This will open a small window with details about your Mac. You can find the total RAM highlighted in the screenshot below.

<p align="center">
<img src="https://github.com/cxl-garage/desktop-app-sentinel/blob/main/assets/wiki/mac-ram.png?raw=true" width="400" alt="Screenshot of a Mac's 'About' window, highlighting where to find the computer's total RAM">
</p>

On a Windows 10 or Windows 11 computer, you can find your total RAM by opening the Windows Start menu, type "About your PC" in the search and select the "About your PC" option that shows up. In the "Device Specifications" section, you will see an "Installed RAM" row which is your computer's total RAM.type "System" in the search bar, click on "System Information" then look for a row that says "Installed Physical Memory (RAM)" 

3. The model may have timed out.
    * If you see an image with a loading spinner for far too long then it's possible that the model is timing out. You can go to the "Logs" page, expand your model's logs, and if you see errors that says `"Error received from Tensorflow server: Timed out waiting for notification"` then you're facing a timeout issue. Unfortunately this is a case of a model being too large to be able to execute on personal computers. If you are using a Mac on an Apple Silicone chip, then this is the most probable issue and the model will likely finish successfully on Intel chips or Windows computers.

For any of the above problems, please reach out to CXL for support on how to work around these. We always recommend going to the "Logs" page to copy the logs and include them in the email you send to CXL support.

## I can't view the images from my previous results

Please refer to the [Viewing previous results](#viewing-previous-results) section. It is possible that you may have moved or renamed your output folder, so Sentinel Desktop can no longer find it because it is different from its original location. You will need to click "Update directory" and point Sentinel Desktop to the new location of your images so they can be displayed in the app.