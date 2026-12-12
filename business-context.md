# Plantify -- Business Context

## Business Idea

Plantify is an IoT-based smart plant monitoring system. It collects
environmental data from a plant's surroundings, including soil moisture,
temperature, air humidity, and light intensity. The data is sent to the
cloud so that users can monitor plant conditions through the system's
backend API.

The goal of Plantify is to help plant owners understand the conditions
affecting their plants and identify when those conditions may need
attention.

## Use Cases

1.  **Collect plant environment data:** The IoT device simulator
    measures soil moisture, temperature, air humidity, and light
    intensity.
2.  **Send sensor data to the cloud:** The simulator sends the collected
    readings to the Plantify backend through its REST API.
3.  **Store sensor data:** The backend stores received readings in Amazon S3.
4.  **View plant conditions:** A plant owner requests plant monitoring
    data from the backend REST API. The backend retrieves the requested readings
    from Amazon S3 and returns them to the plant owner.

## User Stories

-   As a plant owner, I want to monitor my plant's soil moisture so that
    I can know when it may need watering.
-   As a plant owner, I want to view temperature, air humidity, and
    light intensity readings so that I can understand the environment
    around my plant.
-   As a plant owner, I want to access previously collected sensor
    readings so that I can review changes in my plant's environment.
-   As a system operator, I want sensor readings to be stored in the
    cloud so that the data remains available for later access.
