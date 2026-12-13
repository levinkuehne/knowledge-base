---
title: Package Managers
---

# Terminology

| Term       | Description                                       |
| ---------- | ------------------------------------------------- |
| Repository | Collection of packages for a linux distro/release |
| Mirror     | A physical server, where the packages are located |

# RHEL / Fedora / CentOS
## RPM - Red Hat Package Manager
RPM is a package format and used for low-level installs, meaning it can only install a single **local** .rpm file at a time.
The RPM-command is useful for querying packages, but can also be used for installing packages. However, it is recommended to use YUM for package management.

````bash
# List installed packages
rpm -qa

# Install package
rpm -ivh package.rpm

# Remove package
rpm -e package
````

## YUM - Yellowdog Updater, Modified
YUM is a high-level package manager, using the RPM package format. Instead of installing a single RPM file and failing if a dependency is missing, YUM adds **dependency resoulution**. 

````bash
# List installed packages
yum list installed

# Install package
yum install package

# Remove package
yum remove package
````

## DNF - Dandified YUM
DNF is a fork of YUM, meaning its very similar. It was built to fix YUMs weaknesses, like performance, automatic removal of unused dependencies (`dnf autoremove`) and better dependency resolution. Many improvements are internal and are not visible from the outside.

> On newer OS, DNF replaced YUM as default while YUM still works as an alias for DNF

````bash
# List installed packages
dnf list installed

# Install package
dnf install package

# Remove package
dnf remove package
````


---

# Ubuntu / Debian
## DPKG - Debian Package
Similar to RPM / YUM, DPKG is a package format and low-level tool which can only install a single local .deb package at a time. It does not resolve dependencies. 

> **Difference remove / purge**
> If you remove a package, configuration files are kept. If you reinstall the package later, the settings are still there. When purging a package, nothing is left behind.

````bash
# List installed packages
dpkg -l

# Install package
dpkg -i package.deb

# Remove package
dpkg -r package

# Purge
dpkg -P package
````

## APT - Advanced Package Tool
APT is a high-level tool built on the DPKG package format, meaning it also uses .deb files. It brings dependency resolution, repository management and downloading package from mirrors to the table. For the install itself, APT uses DPKG to perform the install.

 >**Difference remove / purge**
> If you remove a package, configuration files are kept. If you reinstall the package later, the settings are still there. When purging a package, nothing is left behind.

````bash
# List installed packages
apt list --installed

# Install package
apt install package

# Remove package
apt remove package

# Purge
apt purge package
````



---

# Alpine Linux
## APK - Alpine Package Keeper
The Alpine Package Keeper combines high- and low-level tools into one. It is responsible for dependency resolution and repository/mirror fetching, while also being the package format. The package repositories / mirrors are configured in `/etc/apk/repositories`.

>**Difference remove / purge**
> If you remove a package, configuration files are kept. If you reinstall the package later, the settings are still there. When purging a package, nothing is left behind.

````bash
# List installed packages
apk info -e
# or 
apk list --installed

# Install package
apk add package

# Remove package
apk del package

# Purge
apk del --purge package
````



---

# Arch Linux / Manjaro
## pacman
Pacman also combines everything into a single tool. Repos / mirrors are configured in `/etc/pacman.d/mirrorlist`. 

> **Difference remove / purge**
> Pacman handles remove and purge different than apt and apk. 
> `-R` removes the package, but leaves the dependencies installed. 
> `-Rs` removes package and dependencies. 
> `-Rns` removes everything, including package, dependencies & config files. 

````bash
# List installed packages
pacman -Q

# Install package
pacman -S package

# Remove package
pacman -R package

# Purge
pacman -Rns package
````

