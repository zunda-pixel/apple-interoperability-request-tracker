# FB25625112 — Green Marketers

| Field | Value |
| --- | --- |
| Developer | Green Marketers |
| Request ID | FB25625112 |
| Official page | [https://developer.apple.com/eu-interoperability-request/fb25625112/](https://developer.apple.com/eu-interoperability-request/fb25625112/) |
| Date Received | November 18, 2026 |
| Current Status | Phase I |

## Descriptive Title

System-Level Automotive Activity Detection and Background App Wake-Up for Energy-Efficient Mileage and Route Tracking

## Request Type

Interoperability Request

## Feature Requested

System-Managed Automotive Activity Recognition and Background Application Wake-Up (Core Motion / CMMotionActivityManager)

## Reason for Request

Wheelshare is a peer-to-peer vehicle-sharing application. We are planning to introduce automatic mileage and route tracking for vehicle-sharing bookings. These features have not yet been released.

Wheelshare already has access to vehicle booking information, which provides an indication of when a user is expected to use a shared vehicle. However, a booking does not necessarily indicate when a journey actually begins or ends.

To implement reliable automatic journey tracking, Wheelshare needs to detect when a user starts travelling in a motor vehicle and activate GPS-based tracking at the appropriate moment, without requiring manual interaction.

iOS provides system-level motion activity recognition capabilities that can classify activities such as walking, running, cycling, and automotive travel. However, the public Core Motion APIs do not provide a persistent activity-transition subscription that can independently and reliably wake or relaunch a third-party application when automotive activity begins.

This limitation creates a significant technical challenge.

Without access to a system-managed automotive activity wake-up mechanism, Wheelshare must rely on alternative approaches, such as background location monitoring during booking periods, to identify when a journey has started.

Continuous GPS-based location tracking can significantly increase battery consumption, particularly when a vehicle is stationary or the user is not driving. A booking may last several hours or longer, while actual driving may represent only a small portion of that period.

Keeping GPS tracking active throughout the booking would therefore consume unnecessary energy, reduce battery life, and negatively affect the user experience on Apple devices.

Although iOS provides lower-power location monitoring alternatives, these do not offer equivalent, timely, and reliable automotive activity detection.

This creates an undesirable trade-off between reliable automatic journey detection and battery efficiency.

We propose a two-stage approach in which iOS uses its system-managed, low-power motion recognition capabilities to detect potential automotive activity and wake Wheelshare. Wheelshare would then check the relevant booking context, confirm vehicle travel, and activate GPS-based mileage and route tracking using the existing Core Location framework.

When the journey ends, Wheelshare would stop GPS tracking and return to low-power activity detection.

Apple’s assistance is necessary because the required activity-triggered background execution mechanism is controlled by iOS and cannot be independently implemented using the existing public APIs.

We are not requesting unrestricted background execution, continuous access to raw motion sensors, or additional GPS capabilities.

We request an event-driven interoperability mechanism that allows authorized third-party applications to receive automotive activity transition notifications and limited background execution opportunities, including when the application is suspended or has been terminated by the operating system.

This would allow Wheelshare to introduce reliable automatic mileage and route tracking while minimizing battery consumption, unnecessary location collection, and user interaction.

## Product Description

Wheelshare is a peer-to-peer vehicle-sharing application that enables individuals to share vehicles through a booking-based system.

We are planning to introduce automatic mileage and route tracking functionality to improve the vehicle-sharing experience. These features have not yet been released.

The planned functionality would automatically detect when a user begins travelling in a vehicle during a relevant Wheelshare booking and initiate GPS-based journey tracking without requiring the user to manually start or stop recording.

The application would use booking information to determine whether detected automotive activity is relevant to a vehicle-sharing session.

Once vehicle travel has been confirmed, Wheelshare would activate GPS-based location tracking to record journey distance and route information.

When the journey ends, GPS tracking would stop to avoid unnecessary battery consumption and location collection.

A single booking may involve multiple journeys separated by periods when the vehicle is stationary. The planned functionality should therefore be able to detect multiple journey starts and stops within the same booking.

Our goal is to provide reliable, automatic mileage and route tracking while preserving battery life, user privacy, and the overall user experience on Apple devices.

The requested interoperability capability is necessary to implement this functionality without relying on continuous background GPS monitoring throughout vehicle-sharing bookings.

## How the Feature Will Be Used

Wheelshare would use the requested interoperability capability to automatically detect vehicle movement and initiate GPS-based mileage and route tracking during relevant vehicle-sharing bookings.

The intended workflow is as follows:

1. A user creates or receives a vehicle-sharing booking in Wheelshare.
2. Wheelshare identifies the relevant booking period and registers interest in automotive activity transitions, subject to explicit user authorization.
3. iOS monitors automotive activity using its system-managed, low-power motion recognition capabilities, without requiring Wheelshare to run continuously in the background or maintain continuous GPS tracking.
4. When iOS detects that the user is likely travelling in a motor vehicle, it delivers an automotive activity transition event.
5. If Wheelshare is suspended or has been terminated by the operating system, iOS wakes or relaunches the application and provides a limited opportunity to process the event.
6. Wheelshare checks whether the detected activity corresponds to an active or otherwise relevant vehicle-sharing booking.
7. If the booking context and detected activity indicate a potential journey, Wheelshare uses additional motion or location information, where necessary, to confirm vehicle travel.
8. Once the journey has been confirmed, Wheelshare activates GPS-based location tracking using the existing Core Location framework and appropriate user permissions.
9. Wheelshare records mileage and route information associated with the relevant booking.
10. When the journey ends, Wheelshare stops GPS tracking and returns to low-power automotive activity detection, allowing subsequent journeys during the same booking to be detected.

Ideally, the API would provide notifications for both the beginning and end of automotive activity.

The primary requirement is that iOS can deliver the initial automotive activity event without Wheelshare already running continuously in the background.

The requested API would only need to provide a timestamped activity classification, an indication of detection confidence where available, and a short background execution opportunity.

Wheelshare would handle booking validation, journey confirmation, mileage calculation, route recording, and subsequent GPS tracking using existing public frameworks.

This approach would avoid unnecessary continuous GPS monitoring while allowing automatic journey tracking to function reliably.

## Where Offered

European Union

## Evaluation of Alternatives

We have evaluated several existing iOS frameworks and alternative approaches, including Core Motion, Core Location, BackgroundTasks, Bluetooth-based vehicle detection, and booking-based tracking.

Core Motion can classify automotive activity but does not provide a persistent mechanism to wake or relaunch an application when vehicle movement begins.

Core Location offers background location monitoring, but significant-change and visit monitoring cannot reliably detect the start of automotive activity. Continuous GPS tracking during bookings would increase battery consumption unnecessarily, particularly when vehicles remain stationary.

BackgroundTasks cannot guarantee execution when driving starts, while Bluetooth-based detection depends on compatible vehicle hardware or additional external hardware installed in the vehicle. Requiring external hardware is not a practical or scalable solution for a peer-to-peer vehicle-sharing platform like Wheelshare, where vehicles are independently owned and have different technical capabilities.

Wheelshare already uses booking information to determine when vehicle usage is expected, but bookings cannot indicate the exact moment a journey begins or wake the application in response to movement.

None of these approaches provides a reliable, low-power, automotive-triggered wake-up mechanism.

We therefore request a system-managed activity transition API that wakes Wheelshare when automotive movement is detected, allowing us to validate the booking and activate GPS-based mileage and route tracking only when necessary.

## Confidentiality

Fully available to other developers

## Additional Information

We would like to emphasize that this request addresses a specific interoperability limitation affecting the development of energy-efficient automatic vehicle journey tracking on iOS.

Wheelshare is a peer-to-peer vehicle-sharing application with an existing booking-based workflow. We are planning to introduce automatic mileage and route tracking, but these capabilities have not yet been released.

The primary technical challenge is detecting the start of vehicle movement while the application is suspended or not running, without requiring continuous background GPS tracking.

The requested functionality is not continuous GPS tracking itself. Apple already provides public APIs for location tracking through Core Location.

The missing capability is a system-managed automotive activity transition event that can wake or relaunch an authorized third-party application.

We propose an interoperability solution with the following characteristics:

1. System-managed, low-power automotive activity recognition.
2. Explicit user authorization for activity-triggered application activation.
3. The ability to register for automotive activity start and end notifications.
4. Delivery of automotive activity events while the application is suspended.
5. Application relaunch following system termination, where supported by iOS background execution policies.
6. Activity timestamps and optional classification confidence information.
7. Limited background execution time to validate the activity and initialize journey tracking.
8. No requirement for continuous access to raw accelerometer or gyroscope data.
9. No requirement for continuous GPS monitoring before a journey begins.
10. Compatibility with existing Core Location APIs for subsequent mileage and route tracking.

The intended implementation would combine three sources of information:

First, Wheelshare booking information would establish when a user is expected to use a shared vehicle.

Second, system-managed automotive activity recognition would identify potential vehicle movement and wake Wheelshare when necessary.

Third, GPS-based location tracking would begin only after the application confirms that the detected activity is relevant to a booking.

When the journey ends, GPS tracking would stop, and the application would return to relying on low-power activity detection.

This architecture would allow multiple journeys to be recorded within a single booking without requiring continuous GPS tracking during stationary periods.

Battery efficiency is a particularly important consideration.

Keeping GPS tracking active for the entire duration of a vehicle-sharing booking could unnecessarily consume battery power, even when the user is not driving.

This would negatively affect battery life and the overall experience on Apple devices.

The requested interoperability capability would allow Wheelshare to avoid this unnecessary energy consumption by activating GPS tracking only when relevant vehicle movement has been detected.

The proposed mechanism could also improve privacy by reducing unnecessary precise location collection outside actual journeys.

We are not requesting unrestricted background execution, the ability to bypass user-initiated force-quit protections, or access to private information belonging to other applications.

We request a narrowly scoped, user-authorized, event-driven interface that enables third-party applications to respond to system-detected automotive activity transitions.

If Apple already provides an equivalent capability, we would welcome a technical reference describing how it can be used by third-party developers.

Otherwise, we request an interoperability solution that provides the necessary functionality under Article 6(7) of the Digital Markets Act.

Providing this capability would enable Wheelshare and other third-party applications to deliver reliable, energy-efficient, privacy-conscious automatic journey tracking while respecting Apple’s existing security and background execution controls.

## Communications

##### November 18, 2026 — Apple to Developer

Thank you for your interoperability request.

It is currently in Phase I — Eligibility review. We will reach out via this forum if we need clarification of your request.

If we do not reach out for clarification, we will endeavor to provide you with the outcome of the initial assessment of our Phase I — Eligibility review within 20 working days of the date of your request, which does not include any public holiday as defined by the European Commission.
