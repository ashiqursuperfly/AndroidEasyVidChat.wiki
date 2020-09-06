Heres a list of options:

**AlertDialog**
```kotlin
VidChatConfig.AlertDialogUI.alertDialogBgColorRes = R.color.colorPrimary
VidChatConfig.AlertDialogUI.btnBgColorRes = R.color.colorPrimaryDark
VidChatConfig.AlertDialogUI.btnTextColorRes = R.color.colorAccent
VidChatConfig.AlertDialogUI.textMsgColorHexSixDigitString = "#86b0a3"
VidChatConfig.AlertDialogUI.titleTextColorHexSixDigitString = "#FFFFFF"
VidChatConfig.AlertDialogUI.iconDrawableRes = R.drawable.ic_my_custom_drawable
```
**Custom Error Message**
```kotlin
VidChatConfig.CustomErrorMsg.errorTitle = getString(R.string.error_bangla_title)
VidChatConfig.CustomErrorMsg.errorMessage = getString(R.string.error_bangla_body)
```


**Video Chat Icons**
```kotlin
VidChatConfig.VidChatIcons.micIcon = R.drawable.ic_my_custom_drawable
VidChatConfig.VidChatIcons.disconnectIcon = R.drawable.ic_my_custom_drawable
VidChatConfig.VidChatIcons.switchCameraIcon = R.drawable.ic_my_custom_drawable
```
**Video Chat Optional Custom Button**
```kotlin
VidChatConfig.CustomButton.customBtnIcon = R.drawable.ic_my_custom_drawable
VidChatConfig.CustomButton.customBtnListener = View.OnClickListener {
    Toast.makeText(activity, "Clicked Custom button", Toast.LENGTH_LONG).show()
}
```