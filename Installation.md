# Requirements
 - Linux distribution with `LXQT`

# Installation
 1. Use your package manager to install `awesome window manager`. You can find the org page [here](https://awesomewm.org/).
    - Ex: `sudo apt-get install awesome -y` (unbuntu)
 2. Execute the following:

    ```
    lxqt-config-session
    ```
   - 2a. Once in the `LXQT Session Settings` make sure to select `Basic Settings` from the left hand menu.
   - 2b. Under `Basic settings > Window Manager` select `awesome` from the provided dropdown menu.

       ![image](https://user-images.githubusercontent.com/1348719/206598062-5598424a-88ac-4564-a524-6eaf909585fa.png)

 3. Navigate to your dot-config directory.
    ```
    cd ~/.config
    ```
 4. Clone the repository into the current folder.
    ```
    git clone https://github.com/SaintRyoh/rabbithole.git
    ```
 5. Then log out and log back into your profile (or restart machine)