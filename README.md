#define buzzer_pin 27
#define button_pin 15
#define GSM_RX_PIN 26
#define GSM_TX_PIN 25
#define TINY_GSM_MODEM_SIM800
#include<ArduinoHttpClient.h>
#include<ArduinoJson.h>
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <TinyGPSPlus.h>
#include<TinyGsmClient.h>

HardwareSerial GPS(2);
HardwareSerial GSM(1);
TinyGPSPlus gps;
Adafruit_MPU6050 mpu;
TinyGsm modem(GSM);
TinyGsmClientSecure secure(modem);
const char apn[] = "airtelgprs.com";
const char gprs_user[] = "";
const char gprs_password[] = "";


bool accident_confirmed = false;
bool accident_detected = false;
bool alert_cancelled = false;
float prevAcceleration = 0;
bool first = true;
unsigned long prevTime = 0;
unsigned long accidentStartTime = 0;
unsigned long lastaccidentsmsattempt = 0;
unsigned long lasthospitalsmsattempt = 0;
const unsigned long sms_retry_interval = 20000;
const unsigned long alertDuration = 15000;

bool locationSmsSent = false;
bool hospitalSearchDone = false;
bool hospitalSmsSent = false;
bool callDone = false;
double latitude = 0.0;
double longitude = 0.0;
const char api_server[] = "places.googleapis.com";
int port = 443;
String path = "/v1/places:searchNearby";




// Starting values - TUNE THESE by testing (units: m/s^2 and rad/s)
float Accident_threshold = 25.0;   // ~2.5 g
float Change_threshold = 15.0;
float Rotation_threshold = 3.0;




// Emergency contact (international format)
const char* EMERGENCY_NUMBER = "+91XXXXXXXXXX";
const char* apikey = "AIzaSyAF3HneVqhWN00o7RWqW5Yy_ODIcMODtSY";
String apiUrl = "https://places.googleapis.com/v1/places:searchNearby";

// Nearest hospital details (filled by findNearByHospital)
char hospName[80] = "";
char hospAddress[120] = "";
char hospPhone[32] = "";
double hospDistance = 0.0;
bool hospitalFound = false;

// ======================= GSM FUNCTIONS =======================

// Wait until 'expected' appears in the GSM response (or timeout). Returns true if found.
bool gsmWaitFor(const char* expected, unsigned long timeout, String* out = nullptr)
{
    String resp = "";
    unsigned long start = millis();
    while (millis() - start < timeout)
    {
        while (GSM.available())
        {
            resp += (char)GSM.read();
        }
        if (resp.indexOf(expected) != -1)
        {
            if (out) *out = resp;
            return true;
        }
        if (resp.indexOf("ERROR") != -1)
        {
            break;
        }
        delay(10);
    }
    if (out) *out = resp;
    Serial.print("GSM response: ");
    Serial.println(resp);
    return false;
}

bool gsmCommand(const char* cmd, const char* expected = "OK", unsigned long timeout = 2000)
{
    while (GSM.available()) GSM.read();   // clear old data
    GSM.println(cmd);
    return gsmWaitFor(expected, timeout);
}

bool gsmInit()
{
    GSM.begin(9600, SERIAL_8N1, GSM_RX_PIN, GSM_TX_PIN);
    delay(3000);   // let the module boot
    if(!modem.init())
    {
        Serial.println("SIM800L Initializtion failed");
        return false;
    }
    Serial.println("Waiting for Airtel Network");
    if(!modem.waitForNetwork(60000L))
    {
        Serial.println("Network registration failed");
        return false;
    }
    Serial.println("Airtel Network connected");
    Serial.println("Signal Quality:");
    Serial.println(modem.getSignalQuality());
    // Auto-baud handshake
   
    gsmCommand("ATE0");               // echo off
    gsmCommand("AT+CMGF=1");          // SMS text mode
    gsmCommand("AT+CSCS=\"GSM\"");    // character set
    gsmCommand("AT+CNMI=0,0,0,0,0");  // don't push incoming SMS to serial

    
    Serial.println("GSM ready");
    return true;
}
bool connectGPRS()
{
    if(modem.isGprsConnected())
    {
        Serial.println("Gprs already connected");
        return true;
    }
    Serial.println("Waiting for the network");
    if(!modem.gprsConnect(apn, gprs_user, gprs_password))
    {
        Serial.println("Gprs connection failed");
        return false;
    }
    Serial.println("Gprs connected");
    Serial.println("IP Address:");
    Serial.println(modem.localIP());
    return true;

}

bool sendSMS(const char* number, const String& message)
{
   
    bool result = modem.sendSMS(number, message);
    Serial.println(result ? "SMS sent" : "SMS failed");
    return result;
}

void makeCall(const char* number, unsigned long ringTime)
{
    while (GSM.available()) GSM.read();
    GSM.print("ATD");
    GSM.print(number);
    GSM.println(";");
    Serial.println("Calling emergency contact...");
    
    delay(ringTime);       // let it ring
    GSM.println("ATH");    // hang up
    gsmWaitFor("OK", 2000);
}

// Strip spaces/brackets/dashes from a phone number
String cleanNumber(const char* raw)
{
    String out = "";
    for (int i = 0; raw[i] != '\0'; i++)
    {
        char c = raw[i];
        if ((c >= '0' && c <= '9') || c == '+') out += c;
    }
    return out;
}

// ======================= DISTANCE =======================

double calculateDistance(double accident_lat, double accident_lng,
                         double hospital_lat, double hospital_lng)
{
    const double R = 6371.0;
    double lat1 = radians(accident_lat);
    double lat2 = radians(hospital_lat);
    double long1 = radians(accident_lng);
    double long2 = radians(hospital_lng);
    double distance_lat = lat2 - lat1;
    double distance_long = long2 - long1;
    double a = sin(distance_lat / 2) * sin(distance_lat / 2) +
               cos(lat1) * cos(lat2) *
               sin(distance_long / 2) * sin(distance_long / 2);
    double c = 2 * atan2(sqrt(a), sqrt(1 - a));
    return R * c;
}




// ======================= HOSPITAL SEARCH =======================

bool findNearByHospital(float lat, float lng)
{
    hospitalFound = false;
    hospName[0] = '\0';
    hospAddress[0] = '\0';
    hospPhone[0] = '\0';
    hospDistance = 0.0;
    if(!connectGPRS())
    {
        Serial.println("Cannot search hospital because GPRS unavailable");
        return false;
    }
   
    
    HttpClient http(secure, api_server, port);
    
    String payload;
    
    http.beginRequest();
    http.post(path);

    http.sendHeader("Content-Type", "application/json");
    
    http.sendHeader("X-Goog-FieldMask",
                   "places.displayName,"
                  "places.formattedAddress,"
                 "places.nationalPhoneNumber,"
                  "places.location"
                  );
    http.sendHeader("X-Goog-API-Key", apikey);
    http.sendHeader("Content-length", payload.length());
    http.beginBody();
    http.print(payload);
    http.endRequest();
    int statusCode = http.responseStatusCode();
    String response = http.responseBody();
    Serial.println(statusCode);
    Serial.println(response);


    StaticJsonDocument<1024> request;
    JsonArray types = request.createNestedArray("includedTypes");
    types.add("hospital");
    request["maxResultCount"] = 5;
    request["rankPreference"] = "DISTANCE";
    JsonObject location_restriction = request.createNestedObject("locationRestriction");
    JsonObject circle = location_restriction.createNestedObject("circle");
    JsonObject center = circle.createNestedObject("center");
    center["latitude"] = lat;
    center["longitude"] = lng;
    circle["radius"] = 3000;

    
    serializeJson(request, payload);

    
    bool success = false;

    if (statusCode == 200)
    {
        String response = http.responseBody();
        DynamicJsonDocument doc(20000);
        DeserializationError error = deserializeJson(doc, response);
        if (!error)
        {
            JsonArray hospitals = doc["places"].as<JsonArray>();
            if (!hospitals.isNull() && hospitals.size() > 0)
            {
                double minDistance = 999999.0;
                double minDistancePhone = 999999.0;
                int nearestIndex = -1;
                int nearestPhoneIndex = -1;

                for (size_t i = 0; i < hospitals.size(); i++)
                {
                    JsonObject h = hospitals[i];
                    double hLat = h["location"]["latitude"] | NAN;
                    double hLng = h["location"]["longitude"] | NAN;
                    if (!isfinite(hLat) || !isfinite(hLng)) continue;

                    double dis = calculateDistance(lat, lng, hLat, hLng);
                    if (dis < minDistance)
                    {
                        minDistance = dis;
                        nearestIndex = i;
                    }
                    const char* phone = h["nationalPhoneNumber"] | "";
                    if (phone[0] != '\0' && dis < minDistancePhone)
                    {
                        minDistancePhone = dis;
                        nearestPhoneIndex = i;
                    }
                }

                // Prefer the nearest hospital that has a phone number; otherwise nearest overall
                int chosen = (nearestPhoneIndex != -1) ? nearestPhoneIndex : nearestIndex;
                double chosenDist = (nearestPhoneIndex != -1) ? minDistancePhone : minDistance;

                if (chosen != -1)
                {
                    JsonObject n = hospitals[chosen];
                    strlcpy(hospName, n["displayName"]["text"] | "Name Unavailable", sizeof(hospName));
                    strlcpy(hospAddress, n["formattedAddress"] | "Address Unavailable", sizeof(hospAddress));
                    strlcpy(hospPhone, n["nationalPhoneNumber"] | "", sizeof(hospPhone));
                    hospDistance = chosenDist;
                    hospitalFound = true;
                    success = true;

                    Serial.println("\n-----------------------");
                    Serial.print("Hospital Name: ");    Serial.println(hospName);
                    Serial.print("Hospital address: "); Serial.println(hospAddress);
                    Serial.print("Hospital Phone: ");   Serial.println(hospPhone[0] ? hospPhone : "Unavailable");
                    Serial.print("Distance: ");         Serial.print(hospDistance); Serial.println(" km");
                    Serial.println("-----------------------");
                }
            }
            else
            {
                Serial.println("Hospital Not found");
            }
        }
        else
        {
            Serial.print("Json Parse Error: ");
            Serial.println(error.c_str());
        }
    }
    else
    {
        Serial.print("Google Api Http error: ");
        Serial.println(statusCode);
        Serial.println(http.responseBody());
    }

    http.stop();
    return success;
}

// ======================= SETUP =======================

void setup()
{
    Serial.begin(115200);
    Wire.begin(21, 22);
    pinMode(buzzer_pin, OUTPUT);
    pinMode(button_pin, INPUT_PULLUP);
    digitalWrite(buzzer_pin, LOW);
    GPS.begin(9600, SERIAL_8N1, 16, 17);

   
    if(!gsmInit())
    {
        Serial.println("GSM Initialization failed");
        
        while(1)
        {
            delay(3000);
        }
    }

    if (!mpu.begin())
    {
        Serial.println("MPU6050 not found");
        while (1) delay(100);
    }
    mpu.setAccelerometerRange(MPU6050_RANGE_16_G);   // default +-2g would saturate in a crash
    mpu.setGyroRange(MPU6050_RANGE_500_DEG);
    mpu.setFilterBandwidth(MPU6050_BAND_44_HZ);
    Serial.println("MPU6050 found");
}

// ======================= LOOP =======================

void loop()
{
    while (GPS.available() > 0)
    {
        gps.encode(GPS.read());
    }

    unsigned long curr_Time = millis();

    if (!accident_detected && !accident_confirmed && curr_Time - prevTime >= 100)
    {
        sensors_event_t a, g, temp;
        mpu.getEvent(&a, &g, &temp);

        float total_acceleration = sqrt(a.acceleration.x * a.acceleration.x +
                                        a.acceleration.y * a.acceleration.y +
                                        a.acceleration.z * a.acceleration.z);
        float total_rotation = sqrt(g.gyro.x * g.gyro.x +
                                    g.gyro.y * g.gyro.y +
                                    g.gyro.z * g.gyro.z);

        if (first)
        {
            prevAcceleration = total_acceleration;
            first = false;
        }
        else
        {
            float acceleration_change = fabs(total_acceleration - prevAcceleration);
            prevAcceleration = total_acceleration;
            if (total_acceleration > Accident_threshold &&
                acceleration_change > Change_threshold &&
                total_rotation > Rotation_threshold)
            {
                accident_detected = true;
                alert_cancelled = false;
                accidentStartTime = millis();
                digitalWrite(buzzer_pin, HIGH);
                Serial.println("Accident detected");
                Serial.println("Press button to cancel alert");
            }
            else
            {
                Serial.println("Normal Driving");
            }
        }
        prevTime = curr_Time;
    }

    if (accident_detected)
    {
        if (digitalRead(button_pin) == LOW)
        {
            accident_detected = false;
            alert_cancelled = true;
            digitalWrite(buzzer_pin, LOW);
            Serial.println("Alert cancelled by the driver");
            first = true;
        }
        else if (millis() - accidentStartTime >= alertDuration)
        {
            accident_detected = false;
            accident_confirmed = true;
            digitalWrite(buzzer_pin, LOW);
            Serial.println("Accident Confirmed");
            Serial.println("Waiting for GPS location");
        }
    }

    if (accident_confirmed)
    {
        bool gpsReady = gps.location.isValid() && gps.location.age() < 2000 &&
                        gps.satellites.isValid() && gps.satellites.value() >= 4;

        // Step 1: send location SMS right away (no internet needed)
        if(!locationSmsSent && gpsReady && millis() - lastaccidentsmsattempt >= sms_retry_interval)
        {
            lastaccidentsmsattempt = millis();
            latitude = gps.location.lat();
            longitude = gps.location.lng();
            Serial.println("GPS location received");
            Serial.println(latitude, 6);
            Serial.println(longitude, 6);

            String lat = String(latitude, 6);
            String lng = String(longitude, 6);

            String message = "Accident Location: https://www.google.com/maps?q="
    + lat + "," + lng;
                        
            bool sms = sendSMS(EMERGENCY_NUMBER, message);
            if(sms)
            {
                locationSmsSent = true;
            }
            
        }

        // Step 2: find nearest hospital (retry only a few times, not in a tight loop)
        static int hospitalAttempts = 0;
        if (gpsReady && !hospitalSearchDone)
        {
            hospitalFound = findNearByHospital(latitude, longitude);
            hospitalAttempts++;
            if (hospitalFound || hospitalAttempts >= 3)
            {
                hospitalSearchDone = true;
            }
            else
            {
                delay(3000);
            }
        }

        // Step 3: send hospital details SMS
        if (hospitalSearchDone && !hospitalSmsSent && lasthospitalsmsattempt == 0 || millis() - lasthospitalsmsattempt >= sms_retry_interval)
        {
            String msg;
            if (hospitalFound)
            {
                msg = "Nearest hospital: ";
                msg += hospName;
                msg += " (";
                msg += String(hospDistance, 1);
                msg += " km)";
                if (hospPhone[0] != '\0')
                {
                    msg += "\nPhone: ";
                    msg += cleanNumber(hospPhone);
                }
                msg += "\n";
                msg += hospAddress;
            }
            else
            {
                msg = "Could not find a nearby hospital automatically. Please call 108.";
            }
            bool sendsms = sendSMS(EMERGENCY_NUMBER, msg);
            if(sendsms)
            {
                hospitalSmsSent = true;
            }
            
        }

        // Step 4: call emergency contact
        if (hospitalSearchDone && !callDone)
        {
            makeCall(EMERGENCY_NUMBER, 25000);
            callDone = true;
            Serial.println("Emergency procedure complete");
        }
    }
}
