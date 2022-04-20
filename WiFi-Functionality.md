# Functions:
void connectWIFI(String ssid, String passwd); //Connecting to WIFI using SSID and Password given.

bool checkWIFI(); // Check if WiFi is connected. (True = connected)

void resetWIFI(); // Disconnects from WiFi and deletes saved SSID and Password from EEPROM.

void saveWIFI(String ssid, String password); // Saves WIFI SSID and Password to EEPROM.

String loadWIFI(String mode); //Loads SSID or Password from EEPROM. Mode keywords: SSID: "SSID" or "ssid" Password: "password" or "PASSWORD" or "pass" or "PASS"