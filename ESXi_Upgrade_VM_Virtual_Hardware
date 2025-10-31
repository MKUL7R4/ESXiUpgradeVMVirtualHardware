# Upgrade VM virtual hardware to v21
Write-Host "Upgrading VM virtual hardware for VM's in cluster $ClusterName"
$HardwareUpdateVMs = $Cluster | Get-VM | Where-Object {$_.Name -notlike "*witness*" -and $_.PowerState -eq 'PoweredOn' -and $_.HardwareVersion -ne "vmx-21"}
foreach ($VM in $HardwareUpdateVMs) {
    $VM | Stop-VM -Confirm:$false
    $VM | New-Snapshot -Name BeforeVMHardwareUpgrade
    Set-VM -VM $VM -HardwareVersion vmx-21 -Confirm:$false
    $VM | Start-VM
    <#
    $VMName = $VM.Name
    $CheckSnapshot = $VM | Get-Snapshot | Where-Object {$_.Name -like "BeforeVirtualHardwareUpgrade"}
    if (!($CheckSnapshot)) {
        Write-Host "Taking snapshot of VM $VMName before Virtual Hardware upgrade"
        New-Snapshot -VM $VM -Name BeforeVirtualHardwareUpgrade
        Start-Sleep 5
    }
    $VMConfig = Get-View -VIObject $VMName
    $vmConfigSpec = New-Object VMware.Vim.VirtualMachineConfigSpec
    $vmConfigSpec.ScheduledHardwareUpgradeInfo = New-Object -TypeName VMware.Vim.ScheduledHardwareUpgradeInfo
    $vmConfigSpec.ScheduledHardwareUpgradeInfo.UpgradePolicy = "always"
    $vmConfigSpec.ScheduledHardwareUpgradeInfo.VersionKey = "vmx-21"
    $VMConfig.ReconfigVM($vmConfigSpec)
    # Restart VM
    $VM | Restart-VM -RunAsync -Confirm:$false
    #>
}
