Welcome to the anroid_for_work wiki!

In this project I use:
val manager = this.getSystemService(Context.USER_SERVICE) as UserManager
val launcher = this.getSystemService(Context.LAUNCHER_APPS_SERVICE) as LauncherApps
to get application info included personal apps and work app profile
Note that below Android LOLIPOP, we just use PackageManager to get info