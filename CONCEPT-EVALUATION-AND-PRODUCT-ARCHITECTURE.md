**PUGH CHART**
| Objectives      | Weights |
|-----------------|:-------:|
| Safety          |   9   |
| Ease of use     |   7   |
| Portability     |    5   |
| Use of standard |   6    |
| Cost            |   3    |

## Task 2 - Pugh chart for the 4 alternative designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design  4|
|-------------------|:-------:|:--------:|:--------:|:--------:|:--------:|
| Safety            |     9  |     DATUM  |   ++ | +  | 0    |
| Ease of use       |  7     | DATUM    | +   | --   |  +    |
| Portability       |     5  |   DATUM  |  +   | 0  |  0  |
| Use of standard   |   6    |      DATUM|  -  | -  |  -  |
| Cost              |  3      |  DATUM   |  0  |  0   |+   |
| *Score (+)*     |         |     0  |    37     |  9    | 10       |
| *Score (-)*     |         |   0   |    6    |    20   |  6     |
| *Total*         |         |  0 |    31 | -11 |  4  |
























5.1 JUSTIFICATIONS FOR SCORE GIVEN























5.2 SELECTED DESIGN

<img width="755" height="500" alt="WhatsApp Image 2026-10-23 at 10 36 08 AM" src="https://github.com/user-attachments/assets/05ec493f-6970-416d-ab7b-751d20e35775" />




5.3 PRODUCT ARCHITECTURE



5.4 FUNCTION CLUSTERING




<img width="1280" height="853" alt="WhatsApp Image 2026-10-23 at 10 36 42 AM" src="https://github.com/user-attachments/assets/7cb996ad-df5d-48e9-8560-24a796ee6bbb" />


5.5 SUBSYSTEM LIST
| SL. No. | Subsystem                    |
|:-------:|------------------------------|
| 1       | bubble solution handling unit |
| 2       | bubble generation unit        |
| 3       | airflow generation            |

## Activity 3 - Interaction Details

### Subsystem 1

| Subsystem 1 | Subsystem 2 | Subsystem 3 |
|-------------|:-----------:|:-----------:|
| Spatial     | YES         | YES         |
| Data        | NO          | NO          |
| Material    | YES         | NO          |

*Interaction Details*
- Spatial: container placed near the ring and away from the fan and motor
- Data: no information is exchanged
- Material: soap solution goes from the container to the ring

### Subsystem 2

| Subsystem 2 | Subsystem 1 | Subsystem 3 |
|-------------|:-----------:|:-----------:|
| Spatial     | YES         | YES         |
| Data        | NO          | NO          |
| Material    | YES         | YES         |

*Interaction Details*
- Spatial: ring sits over the container and in front of the fan outlet
- Data: the ring is the passive part so NO signal pass
- Material: ring receives soap solution from S1 and air from S3 to form bubbles

### Subsystem 3

| Subsystem 3 | Subsystem 1 | Subsystem 2 |
|-------------|:-----------:|:-----------:|
| Spatial     | YES         | YES         |
| Data        | NO          | NO