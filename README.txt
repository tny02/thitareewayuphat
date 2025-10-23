This is a template. Use it!

Please copy all files of that repository to your working directory. Here is how you can achieve that:

# Download the repo

## Method 1: Using the mouse

### Method 1a: Clicking in GitHub

In GitHub, click on the green `<> Code v` button found in this repository. In the context menu that opens, you will find a button called `Download ZIP`. Click on it and you will have a zipped copy of the repo that you can unzip and use.

### Method 1b: Click on [this link](https://github.com/hubchev/temp_apa_stu/zipball/HEAD)

You can download the repository in a zipped file using [this link](https://github.com/hubchev/temp_apa_stu/zipball/HEAD). Now you can unzip it to a directory of your choice.

## Method 2: Using the terminal
### Method 2a: Using Git

If you have Git installed on your system ([here](https://git-scm.com/downloads) you can download it if necessary), you can download this repository using the command line:

  - Open the terminal in R Studio (In RStudio, the terminal is in a tab next to the console.) or the command prompt window of your operating system.
- Navigate to the directory where you want to download the repository using the cd command (e.g. `cd ~/Documents`).
- Execute the following command to clone the repository:

  ```{bash}
git clone https://github.com/hubchev/temp_apa_stu.git
```

### Method 2b: Using Quarto

Use the terminal (In RStudio, the terminal is located in a tab next to the console.) to navigate to the directory where you want to copy the template (e.g. cd path/to/my/folder). Make sure the directory is empty and execute this command:

  ```{bash}
quarto use template hubchev/temp_apa_stu
```
