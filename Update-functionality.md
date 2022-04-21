# Functions:

void setDeviceName(String DevName); //Sets device name. Important for Data collection.

String getDeviceName(); //outputs DeviceName

void setVersion(String ver); //Sets Version of your program.

String getVersion(); //outputs Version of your program.

void setDlLink(String DLL); //Set your webserver link and location of the files (more about that in the chapter "Update Server")

String getDlLink(); //outputs Server link

void setDevLink(String DEL); //Set your webserver link and location of the developer files (more about that in the chapter "Update Server") [optional]

String getDevLink(); //outputs developer server link

void setDevTag(String DTAG); //set devtag for your device [optional]

String getDevTag(); //outputs devtag

void setBetaState(bool sbeta); setting if beta should be downloaded instead of stable (default: false)(more about that in the chapter "Update Server")

bool getBetaState(); //outputs Beta setting state

void setDevState(bool sdev); //sets device into developer mode. Stable and Beta will be completely ignored. (default false)(more about that in the chapter "Update Server")

bool getDevState(); //outputs Dev setting state