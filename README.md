![Vehicle report](banner.svg)

# Vehicle Report and Information System

**You see a hit and run, or a car that's been standing there for months. What now?** With this Android app, a citizen takes a photo, the app reads the number plate, and the report goes to a police station. An officer can then open it, look up the vehicle and accept the case.

I built it in 2021 as my minor project in the seventh semester of my B.Tech. It's a student prototype: a phone app, a small server and a bit of AI that work together.

## How does a report travel?

```mermaid
flowchart LR
  A[Take a photo] --> B[Crop the plate]
  B --> C[App reads the text]
  C --> D{Does it match?}
  D -- no --> C
  D -- yes --> E[Send the report]
  E --> F[(Database)]
  F --> G[Officer opens it]
  G --> H[Vehicle record]
  G --> I[Accept the case]
```

The important step is the question in the middle. Reading a plate can go wrong, so the app shows the text, and a person has to confirm it before anything gets sent.

## What is it made of?

| Part | What we used |
|---|---|
| App | Android, Kotlin and Java, about 2,300 lines |
| Reading the plate | Google's ML Kit, on the phone |
| Server | PHP scripts, in `Scripts.rar` |
| Database | MySQL with nine tables: users, officers, stations, vehicles, reports and cases |

The report and the slides also describe an earlier plan, in which the server finds the plate with TensorFlow and EasyOCR. The app in this repository reads it on the phone.

## Can I run it?

It takes some work, because the tools are from 2021, and these steps come from the code. They haven't been tested again:

1. Unpack `Scripts.rar` into a folder `carreportsystem` on a local server such as XAMPP.
2. Create a MySQL database called `numauth`. There's no file with the tables, so you have to build them from the slides on the database and from the PHP scripts.
3. Open the project in Android Studio and replace `192.168.1.9` with the address of your own computer. It stands in two places: `strings.xml` and `MyCropImageActivity.java`.

## What would I do differently today?

**Please don't put this version online.** It was made for a local network and a demonstration:

- It stores passwords as plain text and sends them in the web address, without encryption. Today I'd hash them and use HTTPS.
- Everybody who knows the address of a script can ask for a vehicle's owner. The server has to check who's asking.
- The PIN code of the station is written into the code. The app should find the nearest station itself.
- It asks for an Aadhaar number. A report doesn't need that, so I'd leave it out.

Finding such mistakes in our own old code is a good exercise, by the way.

## Read more

[Project report](Thesis.pdf) · [Slides with screenshots](Projectppt.pptx) · Guide: Ms. Kaveri Kar, Assistant Professor, SSIPMT Raipur

---

*Part of [syllabus.exe](https://github.com/PManiAwasthi): I take AI apart to see how it really works.*
