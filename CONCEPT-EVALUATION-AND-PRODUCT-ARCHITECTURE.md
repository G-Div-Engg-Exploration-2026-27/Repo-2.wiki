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


| Design No. | Objective | Score Allocated | Justification for the Score |
|:----------:|-----------|:---------------:|-----------------------------|
| 1 | Safety | 0 | Datum |
|   | Ease of Use | 0 | Datum |
|   | Portability | 0 | Datum |
|   | Use of Standard Parts | 0 | Datum |
|   | Cost | 0 | Datum |
| 2 | Safety | 18 | Since the motor and fan are kept away from the soap solution and the user only handles the ring, the risk of shock or spillage is much lower than the datum. |
|   | Ease of Use | 7 | The user only has to switch the motor on and the ring forms bubbles continuously, which is easier than the datum. |
|   | Portability | 5 | The container, ring and motor are compact and can be carried as one unit, unlike the datum. |
|   | Use of Standard Parts | -6 | The bubble ring with holes is a custom part, so fewer standard parts are used than in the datum. |
|   | Cost | 0 | The total cost of the components is about the same as the datum. |
| 3 | Safety | 9 | Since the moving parts are partly covered, safety is slightly better than the datum. |
|   | Ease of Use | -14 | Aligning the ring with the fan and refilling the solution is difficult, so it is much harder to use than the datum. |
|   | Portability | 0 | The size and weight are the same as the datum. |
|   | Use of Standard Parts | -6 | Some parts need to be custom made, so fewer standard parts are used than in the datum. |
|   | Cost | 0 | The cost is the same as the datum. |
| 4 | Safety | 0 | The safety level is equivalent to the datum. |
|   | Ease of Use | 7 | The setup is simpler and needs fewer steps to produce bubbles than the datum. |
|   | Portab




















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