# Camera

Stereo Image
- Requires two images
- Provides image data & distance information

Traffic Signal Camera
- Special lens aimed in the direction of most traffic signals

# Radar
Uses radio waves to detect objects and surfaces

- Low resolution (especially in the vertical direction
- Noise prone (aka high radar reflective surface)
- Long range
- Wide field of view 150 degrees
- Weather insensitive (rain or fog)
- Relatively cheap

Radar Maps (Localization)
- Distance measurements from hard objects without direct line of sight (rain)
- Detect underneath other vehicles

Doppler Effect (Speed measurement)
- Directly measures speed as an independent parameter (fusion alg. converge faster)
- Measures the change in frequency of the radar waves
- Lower frequency means an object is moving away from the radar sensor
- High frequency means an object is moving toward the radar sensor

Noise
- Disregard static objects due to radar reflective noise

Examples:
1. Adaptive Cruise Control
2. Blind Spot warning
3. Collision warning & avoidance

# Lidar
Uses infrared laser(900nm) to determine the distance between the sensor and a nearby object.
A rotating swivel scans the laser beam across the field of view while the laser is pulsed and the pulses reflect against objects.  These reflections return a point cloud.

Better spatial resolution than lidar but worse than camera
Poor noise
Indirect velocity measurements (differing position)
Poor operation in weather conditions
Requires cleaning
Much bulkier

Weather
- Use longer wavelengths(>900nm) for better performance