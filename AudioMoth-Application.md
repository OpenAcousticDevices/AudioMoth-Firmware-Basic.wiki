The code here is an annotated description of the default AudioMoth application intended to serve as an example for others wishing to developed AudioMoth applications.

The code starts by including standard headers along with the AudioMoth library header

```C
#include <time.h>
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <stdbool.h>

#include "audioMoth.h"
```
Next some constants determining the timing of LED flashes are defined.

```C
/* Sleep and LED constants */

#define DEFAULT_WAIT_INTERVAL               1

#define WAITING_LED_FLASH_INTERVAL          2
#define WAITING_LED_FLASH_DURATION          10

#define LOW_BATTERY_LED_FLASHES             10

#define SHORT_LED_FLASH_DURATION            100
#define LONG_LED_FLASH_DURATION             500
```

Along with some useful time constants.

```C
/* Useful time constants */

#define SECONDS_IN_MINUTE                   60
#define SECONDS_IN_HOUR                     (60 * SECONDS_IN_MINUTE)
#define SECONDS_IN_DAY                      (24 * SECONDS_IN_HOUR)
```

To write microphones samples to the microSD card, whilst simultaneously receiving them from the microphone, an eight partition circular buffer is used. The first buffer of any recording is skipped to allow the DC filtering to reach equilibrium.

```C
/* SRAM buffer constants */

#define NUMBER_OF_BUFFERS                   8
#define EXTERNAL_SRAM_SIZE_IN_SAMPLES       (AM_EXTERNAL_SRAM_SIZE_IN_BYTES / 2)
#define NUMBER_OF_SAMPLES_IN_BUFFER         (EXTERNAL_SRAM_SIZE_IN_SAMPLES / NUMBER_OF_BUFFERS)
#define NUMBER_OF_SAMPLES_IN_DMA_TRANSFER   1024
#define NUMBER_OF_BUFFERS_TO_SKIP           1
```

A number of other useful constants are defined dealing with the WAV header, the maximum number of start-stop periods that are allowed to be configured, and the constant used in the DC filter routine.

```C
/* WAV header constant */

#define PCM_FORMAT                          1
#define RIFF_ID_LENGTH                      4
#define LENGTH_OF_ARTIST                    32
#define LENGTH_OF_COMMENT                   256

/* USB configuration constant */
 
#define MAX_START_STOP_PERIODS              5

/* DC filter constant */

#define DC_BLOCKING_FACTOR                  0.995f
```

A number of macros are defined to remove boiler plate code later in the application.

```C
/* Useful macros */

#define FLASH_LED(led, duration) { \
    AudioMoth_set ## led ## LED(true); \
    AudioMoth_delay(duration); \
    AudioMoth_set ## led ## LED(false); \
}

#define RETURN_ON_ERROR(fn) { \
    bool success = (fn); \
    if (success != true) { \
        recordingCancelled = true; \
        FLASH_LED(Both, LONG_LED_FLASH_DURATION) \
        return; \
    } \
}

#define SAVE_SWITCH_POSITION_AND_POWER_DOWN(duration) { \
    *previousSwitchPosition = switchPosition; \
    AudioMoth_powerDownAndWake(duration, true); \
}

#define MAX(a,b) (((a) > (b)) ? (a) : (b))

#define MIN(a,b) (((a) < (b)) ? (a) : (b))
```

We use an enumeration to keep track of the recording state.

```C
/* Recording state enumeration */

typedef enum {RECORDING_OKAY, SWITCH_CHANGED, SDCARD_WRITE_ERROR, BATTERY_CHECK} AM_recordingState_t;
```

The header of the WAV file is defined in a series of data structures, and a static default header is provided.

```C
/* WAV header */

#pragma pack(push, 1)

typedef struct {
    char id[RIFF_ID_LENGTH];     
    uint32_t size;
} chunk_t;

typedef struct {
    chunk_t icmt;     
    char comment[LENGTH_OF_COMMENT];
} icmt_t;

typedef struct {
    chunk_t iart;
    char artist[LENGTH_OF_ARTIST];
} iart_t;

typedef struct {
    uint16_t format;
    uint16_t numberOfChannels;
    uint32_t samplesPerSecond;
    uint32_t bytesPerSecond;
    uint16_t bytesPerCapture;
    uint16_t bitsPerSample;
} wavFormat_t;

typedef struct {
    chunk_t riff;
    char format[RIFF_ID_LENGTH];
    chunk_t fmt;
    wavFormat_t wavFormat;
    chunk_t list;
    char info[RIFF_ID_LENGTH];
    icmt_t icmt;
    iart_t iart;
    chunk_t data;
} wavHeader_t;

#pragma pack(pop)

static wavHeader_t wavHeader = {
    .riff = {.id = "RIFF", .size = 0},
    .format = "WAVE",
    .fmt = {.id = "fmt ", .size = sizeof(wavFormat_t)},
    .wavFormat = {.format = PCM_FORMAT, .numberOfChannels = 1, .samplesPerSecond = 0, .bytesPerSecond = 0, .bytesPerCapture = 2, .bitsPerSample = 16},
    .list = {.id = "LIST", .size = RIFF_ID_LENGTH + sizeof(icmt_t)},
    .info = "INFO",
    .icmt = {.icmt.id = "ICMT", .icmt.size = LENGTH_OF_COMMENT, .comment = ""},
    .iart = {.iart.id = "IART", .iart.size = LENGTH_OF_ARTIST, .artist = ""},
    .data = {.id = "data", .size = 0}
};
```

Two utility functions allow details in the header to be updated. These include setting the sample rate and length of the recording, and also writing the unique ID of the device, the timestamp of the recording, and the battery state of the device into the comment field of the header.

```C
void setHeaderDetails(uint32_t sampleRate, uint32_t numberOfSamples) {

    wavHeader.wavFormat.samplesPerSecond = sampleRate;
    wavHeader.wavFormat.bytesPerSecond = 2 * sampleRate;
    wavHeader.data.size = 2 * numberOfSamples;
    wavHeader.riff.size = 2 * numberOfSamples + sizeof(wavHeader_t) - sizeof(chunk_t);

}

void setHeaderComment(uint32_t currentTime, int8_t timezoneHours, int8_t timezoneMinutes, uint8_t *serialNumber, uint32_t gain, AM_batteryState_t batteryState, bool batteryVoltageLow, bool switchPositionChanged) {

    time_t rawtime = currentTime + timezoneHours * SECONDS_IN_HOUR + timezoneMinutes + SECONDS_IN_MINUTE;

    struct tm *time = gmtime(&rawtime);

    /* Format artist field */

    char *artist = wavHeader.iart.artist;

    sprintf(artist, "AudioMoth %08X%08X", (unsigned int)*((uint32_t*)serialNumber + 1), (unsigned int)*((uint32_t*)serialNumber));

    /* Format comment field */

    char *comment = wavHeader.icmt.comment;

    sprintf(comment, "Recorded at %02d:%02d:%02d %02d/%02d/%04d (UTC", time->tm_hour, time->tm_min, time->tm_sec, time->tm_mday, 1 + time->tm_mon, 1900 + time->tm_year);

    comment += 36;

    if (timezoneHours < 0) sprintf(comment, "%d", timezoneHours);

    if (timezoneHours > 0) sprintf(comment, "+%d", timezoneHours);

    if (timezoneHours < 0 || timezoneHours > 0) comment += 2;

    if (timezoneHours < -9 || timezoneHours > 9) comment += 1;

    if (timezoneMinutes < 0) sprintf(comment, ":%2d", -timezoneMinutes);

    if (timezoneMinutes > 0) sprintf(comment, ":%2d", timezoneMinutes);

    if (timezoneMinutes < 0 || timezoneMinutes > 0) comment += 3;

    sprintf(comment, ") by %s at gain setting %d while battery state was ", artist, (unsigned int)gain);

    comment += 74;

    if (batteryState == AM_BATTERY_LOW) {

        sprintf(comment, "less than 3.6V.");

        comment += 15;

    } else if (batteryState >= AM_BATTERY_FULL) {

        sprintf(comment, "greater than 4.9V.");

        comment += 18;

    } else {

        batteryState += 35;

        sprintf(comment, "%01d.%01dV.", batteryState / 10, batteryState % 10);

        comment += 5;

    }

    if (batteryVoltageLow || switchPositionChanged) {

        sprintf(comment, " Recording cancelled before completion due to ");

        comment += 46;

        if (batteryVoltageLow) {

            sprintf(comment, "low battery voltage.");

        } else if (switchPositionChanged) {

            sprintf(comment, "change of switch position.");

        }

    }

}
```

The device is configured by data structures exchanged over USB. The application code must define the format of this data structure and provide a static default data structure.

```C
/* USB configuration data structure */

#pragma pack(push, 1)

typedef struct {
    uint16_t startMinutes;
    uint16_t stopMinutes;
} startStopPeriod_t;

typedef struct {
    uint32_t time;
    uint8_t gain;
    uint8_t clockDivider;
    uint8_t acquisitionCycles;
    uint8_t oversampleRate;
    uint32_t sampleRate;
    uint8_t sampleRateDivider;
    uint16_t sleepDuration;
    uint16_t recordDuration;
    uint8_t enableLED;
    uint8_t activeStartStopPeriods;
    startStopPeriod_t startStopPeriods[MAX_START_STOP_PERIODS];
    int8_t timezoneHours;
    uint8_t enableBatteryCheck;
    uint8_t disableBatteryLevelDisplay;
    int8_t timezoneMinutes;
} configSettings_t;

#pragma pack(pop)

configSettings_t defaultConfigSettings = {
    .time = 0,
    .gain = 2,
    .clockDivider = 4,
    .acquisitionCycles = 16,
    .oversampleRate = 1,
    .sampleRate = 384000,
    .sampleRateDivider = 8,
    .sleepDuration = 0,
    .recordDuration = 60,
    .enableLED = 1,
    .activeStartStopPeriods = 0,
    .startStopPeriods = {
        {.startMinutes = 60, .stopMinutes = 120},
        {.startMinutes = 300, .stopMinutes = 420},
        {.startMinutes = 540, .stopMinutes = 600},
        {.startMinutes = 720, .stopMinutes = 780},
        {.startMinutes = 900, .stopMinutes = 960}
    },
    .timezoneHours = 0,
    .enableBatteryCheck = 0,
    .disableBatteryLevelDisplay = 0,
    .timezoneMinutes = 0
};
```

Since the application repeatedly powers down the AudioMoth it is necessary to store a number of variables in persistent memory. This includes the configuration data structure that is currently active. To do so, pointers to the variables are declared in the backup domain sector of SRAM using the definition provided by the AudioMoth library.

```C
static uint32_t *previousSwitchPosition = (uint32_t*)AM_BACKUP_DOMAIN_START_ADDRESS;

static uint32_t *timeOfNextRecording = (uint32_t*)(AM_BACKUP_DOMAIN_START_ADDRESS + 4);

static uint32_t *durationOfNextRecording = (uint32_t*)(AM_BACKUP_DOMAIN_START_ADDRESS + 8);

static configSettings_t *configSettings = (configSettings_t*)(AM_BACKUP_DOMAIN_START_ADDRESS + 12);
```

The DC filter removes any DC offset from the microphone samples. It uses a small number of global variables.

```C
/* DC filter variables */

static int8_t bitsToShift;

static int32_t previousSample;
static int32_t previousFilterOutput;
```

Similarly, the circular buffer uses a small number of variables to indicate which buffer is currently being written to, whether the recording has been cancelled due to changing the switch position, and the location of the partitions of the circular buffer. Note that a number of these are `volatile` as their values are changed inside an interrupt routine.

```C
/* SRAM buffer variables */

static volatile uint32_t writeBuffer;
static volatile uint32_t writeBufferIndex;

static int16_t* buffers[NUMBER_OF_BUFFERS];

/* Recording state */

static volatile bool switchPositionChanged;
```

The application uses direct memory access to write samples from the microphone into memory. Two buffers are declared for these transfers.

```C
/* DMA buffers */

static int16_t primaryBuffer[NUMBER_OF_SAMPLES_IN_DMA_TRANSFER];
static int16_t secondaryBuffer[NUMBER_OF_SAMPLES_IN_DMA_TRANSFER];
```

The file name of the WAV recordings is the timestamp of the recording in local time. A global variable reserves space for this file name.
 
```C
/* Current recording file name */

static char fileName[20];
```

We also store the firmware version and description for later retrieval.

```C
/* Firmware version and description */

static uint8_t firmwareVersion[AM_FIRMWARE_VERSION_LENGTH] = {1, 2, 2};

static uint8_t firmwareDescription[AM_FIRMWARE_DESCRIPTION_LENGTH] = "AudioMoth-Firmware-Basic";
```

A small number of function prototypes are declared.

```C
/* Function prototypes */

static void flashLedToIndicateBatteryLife(void);
static void makeRecording(uint32_t currentTime, uint32_t recordDuration, bool enableLED);
static void filter(int16_t *source, int16_t *dest, uint8_t sampleRateDivider, uint32_t size);
static AM_recordingState_t scheduleRecording(uint32_t currentTime, uint32_t *timeOfNextRecording, uint32_t *durationOfNextRecording);
```
The backup domain is used to store the configuration when the processor is in energy mode 4. This area of SRAM consists of memory mapped 32-bit registers and we need to be careful to only write 32-bit values to these addresses as the STRB and STRH instructions corrupt the other bytes of these registers. Since we can't trust memcpy to do the right thing, we provide our own functions here. Note that copyFromBackupDomain isn't strictly required, but is provided for symmetry.

```C
/* Functions of copy to and from the backup domain */

static void copyFromBackupDomain(uint8_t *dst, uint32_t *src, uint32_t length) {

    for (uint32_t i = 0; i < length; i += 1) {
        *(dst + i) = *((uint8_t*)src + i);
    }

}

static void copyToBackupDomain(uint32_t *dst, uint8_t *src, uint32_t length) {

    uint32_t value = 0;

    for (uint32_t i = 0; i < length / 4; i += 1) {
        *(dst + i) = *((uint32_t*)src + i);
    }

    for (uint32_t i = 0; i < length % 4; i += 1) {
        value = (value << 8) + *(src + length - 1 - i);
    }

    *(dst + length / 4) = value;

}
```

The main function starts by initialising the device and checking the switch position.

```C
/* Main function */

int main(void) {

    /* Initialise device */

    AudioMoth_initialise();

    AM_switchPosition_t switchPosition = AudioMoth_getSwitchPosition();
```

If this is the first time the device is powered up after a reset (typically when first inserting the batteries), the timing of the next recording is cleared, and the default configuration data structure is copied into the persistent area of SRAM.

```C
    if (AudioMoth_isInitialPowerUp()) {

        *timeOfNextRecording = 0;

        *durationOfNextRecording = 0;

        *previousSwitchPosition = AM_SWITCH_NONE;

        copyToBackupDomain((uint32_t*)configSettings, (uint8_t*)&defaultConfigSettings, sizeof(configSettings_t));
```

If the switch has been changed since the last power up, and is now in the USB position, then the LED are flashed to indicate the battery state.

```C
    } else {

        /* Indicate battery state is not initial power up and switch has been moved into USB */

        if (switchPosition != *previousSwitchPosition && switchPosition == AM_SWITCH_USB) {

            flashLedToIndicateBatteryLife();

        }

    }
```

The behaviour of the device now depends on the switch position. If the switch is in the USB position then the `handleUSB` function is called. This function blocks until the switch position is changed (waiting in a low power state if the USB cable is unplugged) and then powers down the device, setting the real time counter to wake up again after a few seconds.

```C
    /* Handle the case that the switch is in USB position  */

    if (switchPosition == AM_SWITCH_USB) {

        AudioMoth_handleUSB();

        SAVE_SWITCH_POSITION_AND_POWER_DOWN(DEFAULT_WAIT_INTERVAL);

    }
```

If the switch is in the CUSTOM position and either the time has not been set or their are no active start and stop periods, then the device should flash both LED to warn the user, and power down the device, setting the real time counter to wake up again after a few seconds.

```C
    /* Handle the case that the switch is in CUSTOM position but the time has not been set */

    if (switchPosition == AM_SWITCH_CUSTOM && (AudioMoth_hasTimeBeenSet() == false || configSettings->activeStartStopPeriods == 0)) {

        FLASH_LED(Both, SHORT_LED_FLASH_DURATION)

        SAVE_SWITCH_POSITION_AND_POWER_DOWN(DEFAULT_WAIT_INTERVAL);

    }
```

If the conditions above are met, or the switch is in the DEFAULT position, the device checks to see if it should start a new recording. If the switch is in the DEFAULT position, and has changed since the last wake-up, a recording is scheduled immediately. If the switch is in the CUSTOM position, and has changed since the last wake-up, the `scheduleRecording` function is used to determine when the recording should take place.

```C
    /* Calculate time of next recording if switch has changed position */

    uint32_t currentTime = AudioMoth_getTime();

    if (switchPosition != *previousSwitchPosition) {

         if (switchPosition == AM_SWITCH_DEFAULT) {

             /* Set parameters to start recording now */

             *timeOfNextRecording = currentTime;

             *durationOfNextRecording = configSettings->recordDuration;

         } else {

             /* Determine starting time and duration of next recording */

             scheduleRecording(currentTime, timeOfNextRecording, durationOfNextRecording);

         }

    }
```

The recording is then started if the current time is greater or equal to the scheduled time of the recording, and the battery level is okay (if the check is enabled). The red LED that flashes whilst recording is enabled if the switch is in the DEFAULT position. If the switch is in the CUSTOM position the configuration settings are used to determine if the LED should be enabled.

```C
    /* Make recording if appropriate */

    bool enableLED = (switchPosition == AM_SWITCH_DEFAULT) || configSettings->enableLED;

    if (currentTime >= *timeOfNextRecording) {

        /* Make recording is battery check is disabled or enabled and okay */

        AM_recordingState_t recordingState = RECORDING_OKAY;

        AM_batteryState_t batteryState = AudioMoth_getBatteryState();

        if (!configSettings->enableBatteryCheck || batteryState > AM_BATTERY_LOW) {

            recordingState = makeRecording(currentTime, *durationOfNextRecording, enableLED, batteryState);

        } else if (enableLED) {

            FLASH_LED(Both, LONG_LED_FLASH_DURATION);

        }
```

The `makeRecording` function will block until the recording is complete. Normally this will mean that the recording has completed normally, but may be because the recording was cancelled by changing the switch position or because of an error writing to the microSD card. In either case, the time of the next recording is determined, depending on the current time and the switch position, either CUSTOM or DEFAULT.

```C
        /* Schedule next recording */
        
        if (switchPosition == AM_SWITCH_DEFAULT) {

	        /* Set parameters to start recording after sleep period */

            if (recordingState != SWITCH_CHANGED) {

		        *timeOfNextRecording = currentTime + configSettings->recordDuration + configSettings->sleepDuration;

            }

	    } else {

	        /* Determine starting time and duration of next recording */

            scheduleRecording(currentTime, timeOfNextRecording, durationOfNextRecording);

        }
```

If it is not yet time to make a recording the green LED is flashed to indicate that the device is waiting to start one.

```C
    } else if (enableLED) {

        /* Flash LED to indicate waiting */

        FLASH_LED(Green, WAITING_LED_FLASH_DURATION)

    }
```

Finally, the device determines how long it should power down for whilst waiting for the next recording. 

```C
    /* Determine how long to power down */

    uint32_t secondsToSleep = 0;

    if (*timeOfNextRecording > currentTime) {

        secondsToSleep = MIN(*timeOfNextRecording - currentTime, WAITING_LED_FLASH_INTERVAL);

    }

    /* Power down */

    SAVE_SWITCH_POSITION_AND_POWER_DOWN(secondsToSleep);

}
```

We application code must provide the timezone to the AudioMoth library so that the FAT time stamps are in the local time.

```C
/* Time zone handler */

inline void AudioMoth_timezoneRequested(int8_t *timezoneHours, int8_t *timezoneMinutes) {

    *timezoneHours = configSettings->timezoneHours;

    *timezoneMinutes = configSettings->timezoneMinutes;

}
```

The application code must also provide interrupt handling routines. The simplest of these is the switch change handler which simply sets the `recordingCancelled` flag.

```C
/* AudioMoth handlers */

inline void AudioMoth_handleSwitchInterrupt() {

    switchPositionChanged = true;

}
```

The application uses direct memory transfer and thus the microphone interrupt routine is left empty since it is not used.

```C
inline void AudioMoth_handleMicrophoneInterrupt(int16_t sample) { }
```

The direct memory access interrupt copies the microphone samples out of the DMA buffers and into the circular buffer after applying a DC filter. In this application oversampling is done in software. Thus to record at 48kHz the device samples at 384kHz and `sampleRateDivider` is set to 8. The addition of raw microphone samples and the DC filtering is performed by the `filter` function called here.

```C
inline void AudioMoth_handleDirectMemoryAccessInterrupt(bool isPrimaryBuffer, int16_t **nextBuffer) {

    int16_t *source = secondaryBuffer;

    if (isPrimaryBuffer) source = primaryBuffer;

    /* Update the current buffer index and write buffer */

    filter(source, buffers[writeBuffer] + writeBufferIndex, configSettings->sampleRateDivider, NUMBER_OF_SAMPLES_IN_DMA_TRANSFER);

    writeBufferIndex += NUMBER_OF_SAMPLES_IN_DMA_TRANSFER / configSettings->sampleRateDivider;

    if (writeBufferIndex == NUMBER_OF_SAMPLES_IN_BUFFER) {

        writeBufferIndex = 0;

        writeBuffer = (writeBuffer + 1) & (NUMBER_OF_BUFFERS - 1);

    }

}
```

The application must handle requests for the firmware version and description.

```C
/* AudioMoth USB message handlers */

void AudioMoth_usbFirmwareVersionRequested(uint8_t **firmwareVersionPtr) {

    *firmwareVersionPtr = firmwareVersion;

}

void AudioMoth_usbFirmwareDescriptionRequested(uint8_t **firmwareDescriptionPtr) {

    *firmwareDescriptionPtr = firmwareDescription;

}
```

The application must also handle the request and receipt of application specific USB packets. While the AudioMoth library supports requesting the time, unique ID and battery state as separate messages, here we also support a custom packet that provides all the data in one go.

```C
inline void AudioMoth_usbApplicationPacketRequested(uint32_t messageType, uint8_t *transmitBuffer, uint32_t size) {

    /* Copy the current time to the USB packet */

    uint32_t currentTime = AudioMoth_getTime();

    memcpy(transmitBuffer + 1, &currentTime, 4);

    /* Copy the unique ID to the USB packet */

    memcpy(transmitBuffer + 5, (uint8_t*)AM_UNIQUE_ID_START_ADDRESS, AM_UNIQUE_ID_SIZE_IN_BYTES);

    /* Copy the battery state to the USB packet */

    AM_batteryState_t batteryState = AudioMoth_getBatteryState();

    memcpy(transmitBuffer + 5 + AM_UNIQUE_ID_SIZE_IN_BYTES, &batteryState, 1);

    /* Copy the firmware version to the USB packet */

    memcpy(transmitBuffer + 6 + AM_UNIQUE_ID_SIZE_IN_BYTES, firmwareVersion, AM_FIRMWARE_VERSION_LENGTH);

    /* Copy the firmware description to the USB packet */

    memcpy(transmitBuffer + 6 + AM_UNIQUE_ID_SIZE_IN_BYTES + AM_FIRMWARE_VERSION_LENGTH, firmwareDescription, AM_FIRMWARE_DESCRIPTION_LENGTH);

}
```

The application packet sent to the device contains the configuration data structure. This is simply copied to the persistent areas of internal SRAM. This data structure includes the time, and the library function `AudioMoth_setTime` is used to set the device time.

```C
inline void AudioMoth_usbApplicationPacketReceived(uint32_t messageType, uint8_t* receiveBuffer, uint8_t *transmitBuffer, uint32_t size) {

    /* Copy the USB packet contents to the back-up register data structure location */

    copyToBackupDomain((uint32_t*)configSettings,  receiveBuffer + 1, sizeof(configSettings_t));

    /* Copy the back-up register data structure to the USB packet */

    opyFromBackupDomain(transmitBuffer + 1, (uint32_t*)configSettings, sizeof(configSettings_t));

    /* Set the time */

    AudioMoth_setTime(configSettings->time);

}
```

The raw samples from the microphone often have a small DC offset which is removed with a DC blocking filter. The filter calculates the sum of the `sampleRateDivider` raw samples, and then applies a bit shift to limit the precision to 16 bit values. The value of `bitsToShift` is determined in the `makeRecording` function using the values defined in the configuration data structure (specifically the `sampleRateDivider` and `oversampleRate`.

```C
/* Remove DC offset from the microphone samples */

static void filter(int16_t *source, int16_t *dest, uint8_t sampleRateDivider, uint32_t size) {

    int32_t filteredOutput;
    int32_t scaledPreviousFilterOutput;

    int index = 0;

    for (int i = 0; i < size; i += sampleRateDivider) {

        int32_t sample = 0;

        for (int j = 0; j < sampleRateDivider; j += 1) {

            sample += (int32_t)source[i + j];

        }

        if (bitsToShift > 0) sample <<= bitsToShift;

        if (bitsToShift < 0) sample >>= -bitsToShift;

        scaledPreviousFilterOutput = (int32_t)(DC_BLOCKING_FACTOR * previousFilterOutput);

        filteredOutput = sample - previousSample + scaledPreviousFilterOutput;

        if (filteredOutput > INT16_MAX) {

            dest[index++] = INT16_MAX;

        } else if (filteredOutput < INT16_MIN) {

            dest[index++] = INT16_MIN;

        } else {

            dest[index++] = (int16_t)filteredOutput;

        }

        previousFilterOutput = filteredOutput;

        previousSample = sample;

    }

}
```
The `makeRecording` function initiates the collection of samples from the microphone and write the resulting WAV file to the microSD card. It starts by initialising the necessary buffers and flags.

```C
/* Save recording to SD card */

static AM_recordingState_t makeRecording(uint32_t currentTime, uint32_t recordDuration, bool enableLED, AM_batteryState_t batteryState) {
    
    /* Initialise buffers */

    writeBuffer = 0;

    writeBufferIndex = 0;

    recordingCancelled = false;

    buffers[0] = (int16_t*)AM_EXTERNAL_SRAM_START_ADDRESS;

    for (int i = 1; i < NUMBER_OF_BUFFERS; i += 1) {
        buffers[i] = buffers[i - 1] + NUMBER_OF_SAMPLES_IN_BUFFER;
    }
```

It then calculates the bit shift to be applied to each individual microphone sample. By default the ADC generates 12 bit samples. Hardware or software oversampling will increase this and the application ensures that all microphone samples are stored in their true precision, up to a limit of 16-bit values.

```C
    /* Calculate the bits to shift */

    bitsToShift = 0;

    uint16_t oversampling = configSettings->oversampleRate * configSettings->sampleRateDivider;

    while (oversampling > 16) {
        oversampling >>= 1;
        bitsToShift -= 1;
    }

    while (oversampling < 16) {
        oversampling <<= 1;
        bitsToShift += 1;
    }
```

The number of samples to be collected and the size of the WAV file header, in terms of samples, are then calculated.

```C
    /* Calculate recording parameters */

    uint32_t numberOfSamplesInHeader = sizeof(wavHeader) >> 1;

    uint32_t numberOfSamples = configSettings->sampleRate / configSettings->sampleRateDivider * recordDuration;
```

The battery checking hardware is configured if appropriate.

```C
    /* Enable the battery monitor */

    if (configSettings->enableBatteryCheck) {

        AudioMoth_enableBatteryMonitor();

        AudioMoth_setBatteryMonitorThreshold(AM_BATTERY_LOW);

    }
```

The external SRAM and microphone are then enabled and the collection of microphone samples started at the set sample rate.

```C
    /* Initialise microphone for recording */

    AudioMoth_enableExternalSRAM();

    AudioMoth_enableMicrophone(configSettings->gain, configSettings->clockDivider, configSettings->acquisitionCycles, configSettings->oversampleRate);

    AudioMoth_initialiseDirectMemoryAccess(primaryBuffer, secondaryBuffer, NUMBER_OF_SAMPLES_IN_DMA_TRANSFER);

    AudioMoth_startMicrophoneSamples(configSettings->sampleRate);
```

The microSD card is powered up and the file system initialised. An error at this point most likely means that there is not a writable microSD card in the device. 

```C
    /* Initialise file system and open a new file */

    if (enableLED) {

        AudioMoth_setRedLED(true);

    }

    RETURN_ON_ERROR(AudioMoth_enableFileSystem());
```

A new file is opened whose name is the current local time using the long-file name (LFN) feature of the file system.

```C
    /* Open a file with the current local time as the name */

    time_t rawtime = currentTime + configSettings->timezone * SECONDS_IN_HOUR;

    struct tm *time = gmtime(&rawtime);

    sprintf(fileName, "%04d%02d%02d_%02d%02d%02d.WAV", 1900 + time->tm_year, time->tm_mon + 1, time->tm_mday, time->tm_hour, time->tm_min, time->tm_sec);

    RETURN_ON_ERROR(AudioMoth_openFile(fileName));

    AudioMoth_setRedLED(false);
```

The main recording loop then starts.

```C
    /* Main record loop */

    uint32_t samplesWritten = 0;

    uint32_t buffersProcessed = 0;

    uint32_t readBuffer = writeBuffer;
```

The outer loop continues until the required samples have been written to the microSD card or the recording is cancelled.

```C
    while (samplesWritten < numberOfSamples + numberOfSamplesInHeader && !switchPositionChanged && !batteryVoltageLow) {
```

The inner loop waits until the writeBuffer is ahead of the readBuffer and then writes samples to the microSD card.

```C
        while (readBuffer != writeBuffer && samplesWritten < numberOfSamples + numberOfSamplesInHeader && !switchPositionChanged && !batteryVoltageLow) {
```

If appropriate, the red LED is switched on to indicate that a recording is taking place.

```C
            /* Light LED during SD card write if appropriate */

            if (enableLED) {

                AudioMoth_setRedLED(true);

            }
```

The first buffer of samples is not written to the microSD card to ensure that the DC blocking filter has reached equilibrium.

```C
            /* Write the appropriate number of bytes to the SD card */

            uint32_t numberOfSamplesToWrite = 0;

            if (buffersProcessed >= NUMBER_OF_BUFFERS_TO_SKIP) {

                numberOfSamplesToWrite = MIN(numberOfSamples + numberOfSamplesInHeader - samplesWritten, NUMBER_OF_SAMPLES_IN_BUFFER);

            }

            RETURN_ON_ERRORAudioMoth_writeToFile(buffers[readBuffer], 2 * numberOfSamplesToWrite));
```

After writing the various counters the buffer indexes are updated.

```C
            /* Increment buffer counters */

            readBuffer = (readBuffer + 1) & (NUMBER_OF_BUFFERS - 1);

            samplesWritten += numberOfSamplesToWrite;

            buffersProcessed += 1;
```

The red LED is now switched off.

```C
            /* Clear LED */

            AudioMoth_setRedLED(false);

        }
```

The battery level is checked.

```C
        /* Check the battery level */

        if (configSettings->enableBatteryCheck && !AudioMoth_isBatteryMonitorAboveThreshold()) {

            batteryVoltageLow = true;

        }
```

The device can now sleep. It will wake on the next DMA interrupt, and will then either write further samples, or return to sleep immediately.
    
```C
        /* Sleep until next DMA transfer is complete */

        AudioMoth_sleep();

    }
```

At this point all the data has been written to the microSD card but the file has no header. The header information is first updated.

```C
    /* Initialise the WAV header */

    samplesWritten = MAX(numberOfSamplesInHeader, samplesWritten);

    setHeaderDetails(configSettings->sampleRate / configSettings->sampleRateDivider, samplesWritten - numberOfSamplesInHeader);

    setHeaderComment(currentTime, configSettings->timezoneHours, configSettings->timezoneMinutes, (uint8_t*)AM_UNIQUE_ID_START_ADDRESS, configSettings->gain);
```

Again, if appropriate the red LED is switched on to indicate that a recording is taking place.

```C
    /* Write the header */

    if (enableLED) {

        AudioMoth_setRedLED(true);

    }
```

The header is then written at the start of the file overwriting the additional `numberOfSamplesInHeader` samples collected and leaving `numberOfSamples` samples present.

```C
    RETURN_ON_ERROR(AudioMoth_seekInFile(0));

    RETURN_ON_ERROR(AudioMoth_writeToFile(&wavHeader, sizeof(wavHeader)));
```

The file is then closed and the function returns.

```C
    /* Close the file */

    RETURN_ON_ERROR(AudioMoth_closeFile());

    AudioMoth_setRedLED(false);

}
```

Finally, the function returns with the correct state.

```C
    /* Return with state */

    if (batteryVoltageLow) return BATTERY_CHECK;

    if (switchPositionChanged) return SWITCH_CHANGED;

    return RECORDING_OKAY;
```

When using scheduled recordings the application must determine when the next recording should take place and how long it should be. Recordings that overrun the end of a recording period are automatically truncated. If the switch is moved to CUSTOM mode whilst the time is already inside one of the recording periods, the recording will wait for the appropriate cycle to start to ensure that the time stamps of recordings on this and subsequent days match.

```C
static void scheduleRecording(uint32_t currentTime, uint32_t *timeOfNextRecording, uint32_t *durationOfNextRecording) {

    /* Check number of active state stop periods */

    uint32_t activeStartStopPeriods = MIN(configSettings->activeStartStopPeriods, MAX_START_STOP_PERIODS);

    /* No active periods */

    if (activeStartStopPeriods == 0) {

        *timeOfNextRecording = UINT32_MAX;

        *durationOfNextRecording = configSettings->recordDuration;

        return;

    }

    /* Calculate the number of seconds of this day */

    time_t rawtime = currentTime;

    struct tm *time = gmtime(&rawtime);

    uint32_t currentSeconds = SECONDS_IN_HOUR * time->tm_hour + SECONDS_IN_MINUTE * time->tm_min + time->tm_sec;

    /* Check each active start stop period */

    uint32_t durationOfCycle = configSettings->recordDuration + configSettings->sleepDuration;

    for (uint32_t i = 0; i < activeStartStopPeriods; i += 1) {

        startStopPeriod_t *period = configSettings->startStopPeriods + i;

        /* Calculate the start and stop time of the current period */

        uint32_t startSeconds = SECONDS_IN_MINUTE * period->startMinutes;

        uint32_t stopSeconds = SECONDS_IN_MINUTE * period->stopMinutes;

        /* Calculate time to next period or time to next start in this period */

        if (currentSeconds < startSeconds) {

            *timeOfNextRecording = currentTime + (startSeconds - currentSeconds);

            *durationOfNextRecording = MIN(configSettings->recordDuration, stopSeconds - startSeconds);

            return;

        } else if (currentSeconds < stopSeconds) {

            uint32_t cycles = (currentSeconds - startSeconds + durationOfCycle) / durationOfCycle;

            uint32_t secondsFromStartOfPeriod = cycles * durationOfCycle;

            if (secondsFromStartOfPeriod < stopSeconds - startSeconds) {

                *timeOfNextRecording = currentTime + (startSeconds - currentSeconds) + secondsFromStartOfPeriod;
    
                *durationOfNextRecording = MIN(configSettings->recordDuration, stopSeconds - startSeconds - secondsFromStartOfPeriod);

                return;

            }

        }

    }

    /* Calculate time until first period tomorrow */

    startStopPeriod_t *firstPeriod = configSettings->startStopPeriods;

    uint32_t startSeconds = SECONDS_IN_MINUTE * firstPeriod->startMinutes;

    uint32_t stopSeconds = SECONDS_IN_MINUTE * firstPeriod->stopMinutes;
    
    *timeOfNextRecording = currentTime + (SECONDS_IN_DAY - currentSeconds) + startSeconds;

    *durationOfNextRecording = MIN(configSettings->recordDuration, stopSeconds - startSeconds);

}
```

When the switch position is moved into the USB position, the application flashes the red LED to indicate the current battery state (four times for full and once for low). If the battery voltage is too low for normal operation the red LED will flash ten times in quick succession.

```C
static void flashLedToIndicateBatteryLife(void){

    uint32_t numberOfFlashes = LOW_BATTERY_LED_FLASHES;

    AM_batteryState_t batteryState = AudioMoth_getBatteryState();

    /* Set number of flashes according to battery state */

    if (batteryState > AM_BATTERY_LOW) {

        numberOfFlashes = (batteryState >= AM_BATTERY_4V6) ? 4 : (batteryState >= AM_BATTERY_4V4) ? 3 : (batteryState >= AM_BATTERY_4V0) ? 2 : 1;

    }

    /* Flash LED */

    for (uint32_t i = 0; i < numberOfFlashes; i += 1) {

        FLASH_LED(Red, SHORT_LED_FLASH_DURATION)

        if (numberOfFlashes == LOW_BATTERY_LED_FLASHES) {

            AudioMoth_delay(SHORT_LED_FLASH_DURATION);

        } else {

            AudioMoth_delay(LONG_LED_FLASH_DURATION);

        }

    }

}
```