# Understanding the STEAM Kit Interactions

Welcome, educators and STEAM enthusiasts! This page provides an insight into the inner workings of the interactive functions within our open-source STEAM kit. Our goal is to help you guide the young minds as they embark on a journey through Science, Technology, Engineering, Art, and Mathematics using our kit.

## Button Module Interactions

When a button on the appendage is pressed, it triggers a sequence of events:

1. **Signal Transmission**: An I2C signal is sent to the main body, containing data about which button was pressed.
2. **Arpeggiation of a Chord**: The main body receives the signal and responds by arpeggiating a chord corresponding to the button pressed.
3. **LED Feedback**: The same data is echoed back to the appendage to illuminate the LED that corresponds to the button pressed.

This exchange allows for an interactive experience, as the visual feedback from the LEDs is directly linked to the user's input.

## Wheel Module Interactions

The wheel appendage is controlled remotely via the micro:bit app on a smartphone:

1. **Phone Connection**: The main body micro:bit pairs with a phone through the micro:bit app.
2. **Gamepad Control**: The built-in gamepad on the app is used to send control signals to the main body micro:bit.
3. **Directional Movement**: These signals are then written to the wheel appendage to control the movement direction—forward, backward, left, right.

The real-time control mimics a remote-controlled vehicle, giving the user a tangible result of their input through the movement of the STEAM kit.

## Music Block Module Interactions

The music block appendage creates sound based on the combination of blocks connected:

1. **Chord Creation**: If all three music blocks are connected, they play a C major chord with notes C, E, and G respectively.
2. **Arpeggiation**: With one or two blocks connected, the system arpeggiates a C major chord for block 0, an E major chord for block 1, and a G major chord for block 2.
3. **Distance Sensing**: The volume of the sound is determined by the distance from the user's hand to the sensor, allowing for dynamic sound control.

These interactions introduce children to the concepts of chords, harmony, and how physical distance can affect sound properties.

## How Does It Work?

The micro:bit uses a combination of digital inputs, I2C communication, and wireless signals to create a responsive and interactive system. Each action taken by the user is processed and translated into electrical signals that communicate between the main body and the appendages.

- **I2C Communication**: A protocol that allows multiple 'slave' devices to communicate with a 'master' device, facilitating coordination between the main body and its appendages.
- **Wireless Control**: Utilizes Bluetooth technology to establish a connection between the micro:bit and a smartphone for remote interactions.

## Behind the Code

Here's a simplified breakdown of the code structure:

```typescript
namespace MainBody {
    // Class definition for main body with properties like battery level
    export class mainBody extends MicroBit.microBit { ... }

    // Function to interact with the button module
    export function interactButton(mainbody: mainBody): void { ... }

    // Function to interact with the wheel module via Bluetooth
    export function interactWheel(mainbody: mainBody): void { ... }

    // Function to interact with the music block module
    export function interactMusicBlock(mainbody: mainBody): void { ... }
}
