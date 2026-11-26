# F1Tenth Autonomous Racing — Parte 2: Evasión de Obstáculos y Rebase Multi-Agente

**Autor:** Jose Moreno Maldonado  
**Plataforma:** ROS 2 Humble | Ubuntu 22.04 | `f1tenth_gym_ros`  
**Circuito:** Zandvoort (`Zandvoort_obs_map` — 5 obstáculos estáticos + 2 vehículos autónomos)

---

## 1. Descripción del Proyecto

Implementación y validación de un sistema de navegación reactiva autónoma capaz de completar **10 vueltas consecutivas sin colisión** en el circuito Zandvoort modificado con **5 obstáculos estáticos**, ejecutando simultáneamente maniobras de **adelantamiento (rebase)** frente a un segundo vehículo autónomo (`opp_racecar`) posicionado **5.0 metros por delante** en la parrilla de salida.

---

## 2. Arquitectura del Controlador (`Follow the Gap + Disparity Extender`)

Para resolver las limitaciones del algoritmo *Follow the Gap* convencional frente a bloques rectangulares y vehículos dinámicos, se desarrolló una arquitectura reactiva en `src/controllers/controllers/gap_follow.py`:

* **Preprocesamiento LiDAR (`preprocess_lidar`):** Filtrado de lecturas `NaN`/`Inf`, acotamiento de alcance máximo (`4.0 m`) y recorte del campo de visión (FOV) a $\pm 85^\circ$ para aislar paredes laterales paralelas al chasis.
* **Extensión de Disparidades (`extend_disparities`):** Detección de saltos bruscos de distancia ($> 0.30\text{ m}$) entre rayos adyacentes del LiDAR para identificar los bordes reales de cada obstáculo y del oponente, proyectando un margen lateral proporcional al ancho del vehículo (`CAR_WIDTH = 0.74 m`).
* **Umbral Dinámico de Brecha (`find_max_gap`):** Cálculo adaptativo (`max_visible * 0.78`) que descarta rincones cerrados y selecciona exclusivamente el pasillo navegable más amplio, apuntando a su centro geométrico.
* **Control Cinemático Acoplado:** Modulación continua de velocidad mediante un cono frontal de proximidad ($\pm 25$ rayos) y factor de curvatura de dirección:
  * **Agente Principal (`ego_racecar` — `gap_follow.py`):** `MAX_SPEED = 5.5 m/s`, `MIN_SPEED = 1.2 m/s`.
  * **Agente Oponente (`opp_racecar` — `opp_follow.py`):** `MAX_SPEED = 3.2 m/s`, `MIN_SPEED = 1.2 m/s`.

---

## 3. Estructura del Repositorio

```text
F1Tenth-Obstaculos-Rebase-P2/
├── media/
│   ├── demo_obstaculos_rebase.gif      # Grabación en RViz2 (10 vueltas + rebase)
│   └── telemetria_10_vueltas.png       # Registro de tiempos de vuelta en terminal
└── src/
    ├── controllers/
    │   ├── controllers/
    │   │   ├── gap_follow.py           # Controlador principal + telemetría de vueltas
    │   │   └── opp_follow.py           # Controlador autónomo del vehículo oponente
    │   └── setup.py
    └── f1tenth_gym_ros/
        ├── config/
        │   └── sim.yaml                # Configuración num_agent: 2 y spawn a 5.0 m
        └── maps/
            ├── Zandvoort_obs_map.png   # Mapa binarizado con 5 obstáculos estáticos
            └── Zandvoort_obs_map.yaml
```

---

## 4. Instrucciones de Compilación y Ejecución

### Compilar el Workspace
```bash
cd ~/sim_ws
colcon build --packages-select f1tenth_gym_ros controllers
source install/setup.bash
```

### Ejecutar en 3 Terminales

1. **Terminal 1 — Simulador F1Tenth y RViz2:**
   ```bash
   cd ~/sim_ws && source install/setup.bash
   ros2 launch f1tenth_gym_ros gym_bridge_launch.py
   ```

2. **Terminal 2 — Vehículo Oponente (`/opp_drive`):**
   ```bash
   cd ~/sim_ws && source install/setup.bash
   ros2 run controllers opp_follow
   ```

3. **Terminal 3 — Vehículo Principal y Telemetría (`/drive`):**
   ```bash
   cd ~/sim_ws && source install/setup.bash
   ros2 run controllers gap_follow
   ```

---

## 5. Evidencias de Validación

### Demostración en Simulación (10 Vueltas + Evasión + Rebase)
![Demostración Obstáculos y Rebase](media/demo_obstaculos_rebase.gif)
 
### Telemetria
https://espolec-my.sharepoint.com/:u:/r/personal/josaumor_espol_edu_ec/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fjosaumor%5Fespol%5Fedu%5Fec%2FDocuments%2Ftelemetria%5Fparte2%2Ecsv%2Ezip&parent=%2Fpersonal%2Fjosaumor%5Fespol%5Fedu%5Fec%2FDocuments&share=cQr9frRsq0%5FgR6JontkMzACSEgUCim4E2hgo%5FU80tQUMWa2obQ

