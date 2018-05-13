We have one known issue where users who have an older version of certifi installed will run into errors when installing the required packages using pip. We're looking into a cleaner solution, but for now ubuntu users must manually remove the package before installing via pip.

This can be done by simply deleting the folder containing the package. Its location can be determined by typing the following code into a python interpreter.

import certifi

certifi.where()


We are looking into solutions for Mac users.