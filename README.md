# TF Examples

Contain snippets and examples of terraform code that I'm studying.

## Folders

| Name      | Description                                | Link                         |
|-----------|--------------------------------------------|------------------------------|
| Terraform | Examples of pure terraform code and usages | [1_terraform](./1_terraform) |
| AWS       | Examples of AWS usage with terraform       | [2_aws](./2_aws)             |



lspci -k | grep -EA3 'VGA|3D|Display'
lspci: Unable to load libkmod resources: error -2
0000:00:02.0 VGA compatible controller: Intel Corporation Alder Lake-P GT2 [Iris Xe Graphics] (rev 0c)
	DeviceName: Onboard - Video
	Subsystem: ASUSTeK Computer Inc. Device 11bd
	Kernel driver in use: i915
~                                                                                                                                                                                                                                     16:10:42
free -h
total        used        free      shared  buff/cache   available
Mem:            15Gi       908Mi       7.6Gi        71Mi       7.2Gi        14Gi
Swap:             0B          0B          0B
~                                                                                                                                                                                                                                     16:10:47
lscpu | grep 'Model name'
Model name:                              12th Gen Intel(R) Core(TM) i5-12500H
~                                                                                                                                                                                                                                     16:10:51
df -h ~
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2  468G  157G  288G  36% /
~                                                                                                                                                                                                                                     16:10:55
