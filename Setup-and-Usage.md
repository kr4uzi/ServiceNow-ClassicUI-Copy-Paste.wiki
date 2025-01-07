# Installation
Fork this repository and install the forked repo (System Applications > Studio > Import From Source Control).

# Setup
No setup required

# Usage
The application contains a global UI script which is triggered whenever you open any Attachment Dialog. \
Inside the attachment dialog you need to unselect the "Choose file" button (which does not allow paste-event handlers) by e.g. hitting the tabulator key or simply clicking into a free area inside the attachment dialog.\
Now you can copy & paste attachments from the clipboard.

Drag & Drop is already available by default (drag the attachments to the form header) in the ServiceNow Classic UI.

# Uninstallation
Simply delete the application: Open the sys_app record for this app and hit the delete button.