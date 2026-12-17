# Ubuntu Core Manager concept image

A concept image that bundles [Ubuntu Core Manager](https://github.com/ogra1/ubuntu-core-manager) and will give you a full graphical Ubuntu core experience.
Ubuntu Core Manager provides GUI options for (almost) every snap command through the snapd REST API and allows you to manage your server appliance in a graphical way.

The image was created using the model assertion and gadget snap provided in this repo (everything else comes as is from the snap store).

The model assertion was created using https://snapcraft.io/model-builder, the gadget was made using https://snapcraft.io/gadget-editor

Both artifacts can be imported in the above tools to modify them if desired.

Download the latest version from the [Releases page](https://github.com/ogra1/ucm-concept-image/releases)
There are two images to download:
 - ubuntu-core24-ucm-amd64-install.img.xz - an image to write to USB stick to perform an install
 - uc24-ucm-amd64.img.xz - a raw image you can use in a VM <br>(uncompress and grow it before first boot with something like `truncate -s +10G uc24-ucm-amd64.img`)

## Screenshots

<img width="2794" height="1754" alt="image" src="https://github.com/user-attachments/assets/112f90f5-cda1-4b28-98fa-897d0c6933db" />
<img width="2794" height="1754" alt="image" src="https://github.com/user-attachments/assets/a31a8b7c-2eb4-4f32-aab9-17a694061d99" />

## Building the image

Download the two artifacts from this git repo (or clone the whole thing), then you can build the image with the command below.
If you want to use it with the graphical installer it is recommended to compress it with xz to keep the requirements for the 
install media low (the installer works with plain .img files too in case you do not care about space).

    ubuntu-image snap --verbose --snap ./pc_24-ucm-0.2_amd64.snap ucm-installer-uc24-amd64.model
    xz --threads=8 --verbose --fast uc24-ucm-installer-amd64.img

## Wrapping the installer

Get the installer code

    git clone https://github.com/ogra1/core-installer.git
    cd core-installer

Then build the image pointing to the above artifact from the `ubuntu-image` command

    sudo scripts/build-image.sh --image /path/to/ubuntu-core.img.xz
    mv build/core-installer-stick.img ubuntu-core24-ucm-amd64-install.img

## Writing the image to disk

If your USB key is /dev/sda, use the command below as is... adjust the device node name for other places
(do not write to partitions like `sda1` !)

    sudo dd if=ubuntu-core24-ucm-amd64-install.img of=/dev/sda bs=32M status=progress
