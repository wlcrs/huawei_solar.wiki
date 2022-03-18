Some inverters have a bug in which the efficiency jumps to 655.35% around the time the inverter is starting up/shutting down.

![image](https://user-images.githubusercontent.com/2150060/158995303-54bdb518-09bb-4fa6-b70c-e01702e998a5.png)

As this is a inverter-side bug, you can work around this by creating a template sensor that filters values that are greater than 100%.
