The UI is bundled into LXD on build according to the [snapcraft.yaml](https://github.com/canonical/lxd/blob/main/snap/snapcraft.yaml) file in the LXD repository. The snapcraft file differes per release branch, so for 5.21 it would point to a tag from the stable-5.21 branch of the UI.

LXD UI has corresponding branches for older tracks and LTS versions according to the table below:

| snap track | LXD core latest version | UI latest Version | LXD Branch | UI Branch |
|------------|-------------------------|-------------------|------------|-----------|
|latest/edge | 7.0 | 1.0 | [main](https://github.com/canonical/lxd/blob/main) | [main](https://github.com/canonical/lxd-ui/blob/main) |
|6/stable | 6.10.1 | 0.23.1 | [stable-6](https://github.com/canonical/lxd/blob/stable-6) | [stable-6](https://github.com/canonical/lxd-ui/blob/stable-6) |
|5.21/stable | 5.21.9 | 0.15.3 | [stable-5.21](https://github.com/canonical/lxd/blob/stable-5.21) | [stable-5.21](https://github.com/canonical/lxd-ui/blob/stable-5.21) |
|5.0/stable | 5.0.11 | 0.5.1 | [stable-5.0](https://github.com/canonical/lxd/blob/stable-5.0) | [stable-5.0](https://github.com/canonical/lxd-ui/blob/stable-5.0) |
|4.0/stable | 4.0.15 | none | [stable-4.0](https://github.com/canonical/lxd/blob/stable-4.0) | none |



