# Blood Donation App

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Dart 2](https://img.shields.io/badge/Dart-2-0175C2) ![Prototype](https://img.shields.io/badge/Appointment%20UI-Prototype-A62946)

[Example](#try-the-example) · [Architecture](#two-ways-to-explore-the-app) · [Setup](#run-locally) · [Trade-offs](#trade-offs)

## Project overview

A Flutter prototype for exploring both sides of a blood donation appointment. Donors choose a location and a time. Organization staff review sample requests and open a confirmation dialog.

## Results and demonstration

### Try the example

Try the donor flow by choosing a location, date, and time. Then open the organization view and use its sample requests to try the confirmation dialog.

## System architecture

#### Two ways to explore the app

```mermaid
flowchart TD
  subgraph Donor
    A[Home] --> B[Choose a location]
    B --> C[Select date and time]
    C --> D[Confirmation screen]
  end
  subgraph Organization
    E[Organization home] --> F[Appointment list]
    F --> G[Review request]
    G --> H[Accept dialog]
  end
```

The two paths use local example data. Booking a slot on the donor screen does not create a live request in the organization list.

| Explore | Start with | What to look for |
| --- | --- | --- |
| Donor | [Choose a location](lib/screens/CreateAppointment.dart) | Select a sample organization to open the date and time controls. |
| Scheduling | [Appointment picker](lib/screens/AppointmentDate.dart) | Select a date from today through December 31 of next year, then choose a time. |
| Organization | [Appointment list](lib/screens/AppointmentsListOrg.dart) | Open a sample request to see its details. |
| Review | [Appointment review](lib/screens/ReviewAppointment.dart) | Inspect the confirmation dialog and its response controls. |

## Technology stack

### Tech stack flow

![Flutter · Dart to Flutter date picker to Flutter widgets](docs/tech-stack-flow.svg)

## Getting started

### Run locally

Use a Flutter SDK with Dart 2.7 or later in the Dart 2 series. The [dependency manifest](pubspec.yaml) pins legacy packages, including `flutter_datetime_picker`, and excludes Dart 3.

```sh
git clone https://github.com/ShubhamGupta19/blood_donation_App_using_Flutter.git
cd blood_donation_App_using_Flutter
flutter pub get
flutter run
```

Start an emulator or connect a device before running the app. [The route map](lib/main.dart) lists the welcome, profile, donor and organization screens.

## Testing

### Validation

Test both the donor and organization paths with sample data. Check that the appointment picker excludes yesterday and accepts dates into the next calendar year.

### Check the appointment picker

Open the donor appointment flow. Confirm that today is selectable, yesterday is unavailable, and a date in the next calendar year can be chosen. Pick a time and continue to the confirmation screen.

## Limitations and future enhancements

### Trade-offs

The organization screens use sample requests. The walkthrough demonstrates screen navigation and date selection.
