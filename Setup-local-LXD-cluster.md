1. Create a new project with all settings set to default. Choose a good name like `my-cluster`.
2. Create and start 3 instances with the latest Ubuntu LTS and all default settings
   1. Your instances should have a shared network and get an IPv4 like "10.216.192.xxx" after booting.
3. Open the terminal tab of the first instance
   1. Run `lxd init`
   2. Answer first question with yes: "Would you like to use LXD clustering? (yes/no) [default=no]: yes"
   3. Accept default for the remaining questions
4. Create two join tokens on the first instance
   1. Run `lxc cluster add foo` and `lxc cluster add bar`.
5. Open a new tab and go to the terminal tab or the 2nd instance
   1. Run `lxd init`
   2. Answer first question with yes: "Would you like to use LXD clustering? (yes/no) [default=no]: yes"
   3. Accept default for the second question
   4. Answer with yes: "Are you joining an existing cluster? (yes/no) [default=no]: yes"
   5. Answer with yes "Do you have a join token? (yes/no) [default=no]: yes"
   6. Paste the join token from steps 4.1. for `foo`
   7. Accept with yes: "All existing data is lost when joining a cluster, continue? (yes/no) [default=no] yes"
   8. Accept default for the remaining questions
6. Repeat the steps from 5. for the 3rd instance to add it to the cluster
7. Ensure your cluster is running on one of the three nodes
   1. in the terminal, run "lxd cluster show" and verify all three nodes are listed.
8. Update the ip for your local dev setup to use the cluster as a backend
   1. Create a file `.env.local` in the main directory of your lxd-ui checkout
   2. Enter a single line with the content `LXD_UI_BACKEND_IP=10.216.192.148`, replace the ip with one of the three instances created in 2.
   3. (Re-) start dotrun
   4. You can see and manage the cluster now under https://localhost:8407/ui/cluster
   5. Run the onboarding command on any of the three instances created in 2. and paste the token to the UI onboarding.
   6. Finished :)
