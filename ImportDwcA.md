# Import Darwin Core Archive into buffer space

This step allows to import the content of a Darwin Core Archive into the buffer schema. The usage of a buffer schema ensure data integrity on the public portion of the portal during the import process.

# Distributed setup (using nodes)
The order may differ depending on the setup
* Read DwcA (locally or remotely)
* Read Eml file (to extract contact information)
* Read Dwc file line
* Process data line
* Stream raw and processed data line as object
* Stream resource information as object
* Wait from completion