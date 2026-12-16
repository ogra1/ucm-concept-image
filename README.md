# ucm-concept-image

## Building the image

    ubuntu-image snap --verbose --snap ./pc_24-ucm-0.2_amd64.snap ucm-installer-uc24-amd64.model
    xz --threads=8 --verbose --fast uc24-ucm-installer-amd64.img

## Wrapping the installer

    sudo scripts/build-image.sh --image /path/to/ubuntu-core.img.xz

