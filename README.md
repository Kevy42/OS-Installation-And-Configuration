# OS Installation And Configuration Guide

## Post-installation Configuration

1. Set `debconf(7)` priority to medium
    ```
    sudo dpkg-reconfigure debconf
    ```

2. Enable `zswap` by adding the following kernel parameters to `/etc/default/grub` (e.g., via `GRUB_CMDLINE_LINUX_DEFAULT`):
    ```
    zswap.enabled=1
    zswap.max_pool_percent=30
    zswap.compressor=lzo
    zswap.shrinker_enabled=1
    ```
    Example:
    ```
    GRUB_CMDLINE_LINUX_DEFAULT="quiet zswap.enabled=1 zswap.max_pool_percent=30 zswap.compressor=lzo zswap.shrinker_enabled=1"
    ```

    Verify that the compression algorithm is supported:
    ```
    cat /proc/crypto
    ```

    Regenerate GRUB configuration
    ```
    sudo update-grub
    ```

## Reboot And Verify

1. `zswap` (should return `Y`)
    ```
    cat /sys/module/zswap/parameters/enabled
    ```
