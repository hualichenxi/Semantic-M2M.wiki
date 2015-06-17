# Scenario
elder’s health supervision service for taking care elder, tracking and monitoring rehabilitation care.
# Sensors
1. health-related sensors:  blood pressure, heartbeat, body temperature, pulse, blood sugar
2. location sensors: GPS, indoor tracking GPS
3. behavior sensor(smart band)
4. weather-related sensors: AQI, PM2.5, outdoor temperature and so on.

# Devices
# Background Knowledge
1. elder's health history(age, disease)
2. recommended recipes and behaviors corresponding to certain disease

# Rules
1. alarm rules:  


hasDisease(John,hypertension)& bloodPressure(John)>shreshold => GPS(John, near people or relatives)

fall(John) => GPS(John,near people or relatives)

PM2.5>shreshold & hasAsthma(John) => IndoorExercise(John)

exerciseSteps(John)>=threshold & hasDisease(John) => hasRest(John)


2. recommended rules:


bodyTem(John)>shreshold => hasDisease(John,cold), hasBronchus(John)&hasDisease(John,cold) => recipe(A)

PM2.5<shreshold & AQI<shreshold => goodWeather(today), goodWeather(today) & hasDisease(John,hypertension) => outdoorExercise(John)




