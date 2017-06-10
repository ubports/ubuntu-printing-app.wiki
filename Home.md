Welcome to the ubuntu-printing-app wiki!

@ahayzen: you'll need to make sure the Qt5.6 in the image has this patch https://codereview.qt-project.org/#/c/177424/ ... the one in the stable-phone-overlay does .... and also the only touch apps that would support it are apps that can export a PDF

@ahayzen: but yeah to get it running you'll need
- libcups2
- qtubuntu-print
- ubuntu-printing-app
- ubuntu-ui-extras (latest)
- content-hub (latest)
- ubuntu-system-settings (latest) [for configuration]
and the environment variable
QT_PRINTER_MODULE=qtubuntu-print