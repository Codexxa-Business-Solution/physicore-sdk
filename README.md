# Physicore SDK — Real-Time Physics Simulation Engine for Training Simulators

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
    <img src="https://img.shields.io/badge/Physics-Engine-green" alt="Physics">
    <img src="https://img.shields.io/badge/CFD-Fluid-orange" alt="CFD">
    <img src="https://img.shields.io/badge/WebGL-Support-blue" alt="WebGL">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>Real-Time Physics Simulation Engine for Industrial and Training Simulators</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier Simulator Development Company</p>
    <p>Python • PyBullet • Fluid Dynamics • Soft Body • Industrial Physics</p>
  </p>
</div>

---

## 🚀 Overview

**Physicore SDK** is a high-performance physics simulation engine designed for training simulators. It provides realistic real-time physics for rigid bodies, soft bodies, fluid dynamics, and mechanical systems — optimized for both high-end workstations and mobile devices. Built with industrial applications in mind, Physicore handles everything from forklift operation to hydraulic press safety.

The engine supports cross-platform deployment (Unity, Unreal, WebGL) and includes pre-built physics scenarios for common industrial applications. Physics parameters can be tuned to match real-world equipment characteristics.

### Why Physicore SDK?

- **Realistic Physics** — Rigid body, soft body, fluid dynamics with validated accuracy
- **Cross-Platform** — Unity C#, Unreal Blueprints/C++, WebGL/JavaScript
- **Mobile Optimized** — GPU-accelerated physics for mobile training apps
- **Industrial Accuracy** — Validated against real equipment specifications
- **Soft Body Simulation** — Conveyor belts, cables, flexible materials
- **Fluid Dynamics** — Liquids, gases, particle systems
- **Collision Detection** — Accurate contact mechanics for safety training
- **Performance Profiling** — Real-time FPS monitoring and optimization

---

## ⚙️ Key Features

### 1. Rigid Body Physics

```python
from physicore import PhysicsEngine, RigidBody, Constraint, Joint

# Initialize physics engine
engine = PhysicsEngine(
    gravity=(0, -9.81, 0),  # m/s²
    time_step=1/60,  # 60 Hz physics
    solver_iterations=10,
    enable_multi_threading=True,
    gpu_acceleration=False  # Set True for NVIDIA/AMD
)

# Create rigid body (forklift)
forklift = RigidBody(
    name='forklift_model',
    mass=3500,  # kg
    shape='compound',  # Multiple collision shapes
    position=(0, 0.5, 0),
    rotation=(0, 0, 0),
    collision_group='vehicle'
)

# Define forklift properties
forklift.add_box_shape(
    dimensions=(2.0, 1.5, 0.8),
    position=(0, 1.0, 0),
    mass=2500
)

forklift.add_cylinder_shape(
    radius=0.4,
    length=0.3,
    position=(0, 0.4, 0),
    mass=500  # Wheels
)

# Add wheels with constraints
front_left = engine.create_wheel(
    position=(-0.8, 0.4, 1.2),
    radius=0.4,
    width=0.3,
    friction=0.8
)

forklift.attach_wheel(front_left, 'front_left')

# Define drive system
forklift_drive = engine.create_drive_system(
    body=forklift,
    wheels=[front_left, front_right, rear_left, rear_right],
    max_speed=15,  # km/h
    acceleration=2.5,  # m/s²
    braking=5.0,
    turn_radius=4.0,
    max_steering_angle=35  # degrees
)

# Create warehouse environment
warehouse = engine.create_static_body(
    name='warehouse_floor',
    shape='plane',
    position=(0, 0, 0),
    friction=0.9
)

# Add obstacles (pallets, racks)
pallet_1 = RigidBody(
    name='pallet_standard',
    mass=25,
    shape='box',
    dimensions=(1.2, 0.15, 1.0),
    position=(5, 0.075, 3),
    friction=0.7
)

engine.add_body(pallet_1)

# Add shelving unit
rack = engine.create_static_body(
    name='storage_rack',
    shape='compound',
    position=(10, 0, 0),
    friction=0.6
)

rack.add_box_shape(dimensions=(3, 2.5, 0.5), position=(0, 1.25, 0))
rack.add_box_shape(dimensions=(3, 0.1, 1), position=(0, 0.05, 0))
```

### 2. Soft Body Simulation

```python
from physicore.soft_body import SoftBody, DeformableMaterial, TensionModel

# Create conveyor belt (soft body)
conveyor = SoftBody(
    name='conveyor_belt',
    type='belt',
    segments=50,  # Number of segments
    length=10.0,  # meters
    width=0.8,
    material=DeformableMaterial(
        density=15,  # kg/m²
        youngs_modulus=1e6,  # Pa
        poissons_ratio=0.3,
        damping=0.1,
        friction=0.5
    ),
    tension=TensionModel(
        preload=100,  # N
        max_tension=500,
        stretch_limit=0.1  # 10% max stretch
    )
)

# Add rollers
conveyor.add_rollers([
    {'position': (0, 0.5, 0), 'radius': 0.1, 'drive': True},
    {'position': (2.5, 0.5, 0), 'radius': 0.1, 'drive': False},
    {'position': (5.0, 0.5, 0), 'radius': 0.1, 'drive': False},
    {'position': (7.5, 0.5, 0), 'radius': 0.1, 'drive': False},
    {'position': (10.0, 0.5, 0), 'radius': 0.1, 'drive': False}
])

# Configure belt speed
conveyor.set_speed(0.5)  # m/s

# Create cable/hose (flexible)
hydraulic_hose = SoftBody(
    name='hydraulic_hose',
    type='cable',
    segments=30,
    length=5.0,
    radius=0.02,
    material=DeformableMaterial(
        density=2,
        youngs_modulus=1e8,
        bending_stiffness=0.5
    )
)

# Connect to machine
hydraulic_hose.attach_end(
    position=(1, 2, 0),
    constraint='fixed'
)

hydraulic_hose.attach_end(
    position=(3, 1.5, 1),
    constraint='spring',
    stiffness=50
)
```

### 3. Fluid Dynamics

```python
from physicore.fluids import FluidSystem, ParticleFluid, SPHModel

# Create fluid system for chemical spill simulation
fluid = FluidSystem(
    name='chemical_spill',
    model=SPHModel(
        particle_count=5000,
        smoothing_radius=0.1,
        rest_density=1000,  # kg/m³ (water)
        viscosity=0.001,
        surface_tension=0.072,
        gas_constant=100  # For compressible fluids
    ),
    container=None,  # Open environment
    gravity=(0, -9.81, 0)
)

# Configure fluid properties (sulfuric acid simulation)
fluid.set_particle_properties(
    density=1840,  # kg/m³ for concentrated sulfuric acid
    color=(0.8, 0.4, 0.1, 0.8),  # Brownish
    adhesion=0.3,  # Surface adhesion
    spreading_coefficient=0.4,
    evaporation_rate=0.001  # Slow evaporation
)

# Create spill source
spill_source = fluid.create_source(
    position=(5, 2, 3),
    flow_rate=2.0,  # L/s
    particle_velocity=(0, -1, 0),
    duration=5  # seconds
)

# Create containment barriers
barrier = engine.create_static_body(
    name='spill_barrier',
    shape='compound'
)

barrier.add_wall(
    position=(5, 0, 3),
    normal=(1, 0, 0),
    dimensions=(5, 0.5, 3),
    material='impermeable'
)

barrier.add_wall(
    position=(5, 0, 3),
    normal=(-1, 0, 0),
    dimensions=(5, 0.5, 3),
    material='impermeable'
)

# Simulate spill for training
result = engine.simulate(
    duration=10,  # seconds
    real_time=True,
    capture_video=True
)

print(f"Spill coverage: {result.spread_area} m²")
print(f"Max puddle depth: {result.max_depth} m")
print(f"Time to containment: {result.time_to_containment} s")
```

### 4. Mechanical Systems

```python
from physicore.mechanics import MechanicalSystem, HydraulicCylinder, GearTrain

# Create hydraulic press system
press = MechanicalSystem(name='hydraulic_press_100t')

# Add hydraulic cylinder
cylinder = HydraulicCylinder(
    name='main_cylinder',
    bore_diameter=0.3,  # 300mm
    rod_diameter=0.15,  # 150mm
    stroke=0.5,  # 500mm
    max_pressure=250,  # bar
    max_force=1770  # kN at 250 bar
)

press.add_component(cylinder)

# Add work table
work_table = RigidBody(
    name='work_table',
    mass=500,
    position=(0, 0, 0),
    constraints=[]
)

press.add_component(work_table)

# Create gear train for power transmission
gear_train = GearTrain(
    name='power_gear_train',
    gears=[
        {'teeth': 20, 'pitch_radius': 0.05, 'mass': 2},
        {'teeth': 40, 'pitch_radius': 0.1, 'mass': 5},
        {'teeth': 15, 'pitch_radius': 0.0375, 'mass': 1.5},
        {'teeth': 60, 'pitch_radius': 0.15, 'mass': 10}
    ]
)

press.add_component(gear_train)

# Connect with constraints
press.connect_components(
    source=cylinder,
    target=work_table,
    joint_type='prismatic',
    axis=(0, 1, 0),  # Vertical movement
    limits=(-0.5, 0),
    spring_damper={'stiffness': 10000, 'damping': 500}
)

# Define control system
press_control = press.create_control_system(
    input_type='pressure',  # 'pressure' | 'position' | 'velocity'
    feedback='position',
    pid_gains={'kp': 10, 'ki': 0.5, 'kd': 2},
    max_response_rate=0.1  # m/s
)

# Simulate pressing operation
result = press.simulate_cycle(
    phases=[
        {'name': 'approach', 'target_position': -0.3, 'speed': 0.05},
        {'name': 'press', 'target_force': 1000, 'dwell_time': 2},
        {'name': 'release', 'target_position': 0, 'speed': 0.08}
    ]
)

print(f"Cycle time: {result.total_time}s")
print(f"Max force achieved: {result.max_force} kN")
print(f"Position accuracy: {result.position_error} mm")
```

---

## 🏭 Industrial Applications

### Use Case 1: Forklift Training Simulator

```python
from physicore.industrial import ForkliftSimulator, TerrainModel

# Create forklift training environment
forklift_sim = ForkliftSimulator(
    name='warehouse_forklift_training',
    physics_precision='high',
    render_scale=1.0
)

# Configure warehouse layout
warehouse_layout = forklift_sim.create_warehouse(
    dimensions=(50, 10, 40),  # 50m x 10m x 40m
    floor_material={'friction': 0.8, 'roughness': 0.3},
    lighting='standard'
)

# Add racks
warehouse_layout.add_storage_racks(
    count=20,
    rows=4,
    spacing=(4, 4),
    height_range=(3, 6),
    type='pallet_rack'
)

# Add other vehicles
warehouse_layout.add_vehicle(
    type='pedestrian',
    count=5,
    behavior='random_walk'
)

# Create forklift model
test_forklift = forklift_sim.create_forklift(
    model='electric_counterbalance',
    capacity=2000,  # kg
    lift_height=4.5,  # m
    turning_radius=2.2,  # m
    max_speed=15,
    load_center=0.5  # m from fork face
)

# Configure mast and forks
test_forklift.configure_mast(
    type='duplex',
    free_lift=1.5,
    max_height=4.5,
    tilt_range={'forward': 5, 'backward': 10}  # degrees
)

test_forklift.configure_forks(
    length=1.2,
    width=0.15,
    fork_spacing=0.4,
    capacity=2000
)

# Load test scenario
scenario = forklift_sim.load_scenario(
    name='narrow_aisle_maneuvering',
    difficulty='intermediate'
)

scenario.add_objective({
    'type': 'navigate',
    'path': [(0, 0), (20, 0), (20, 15), (0, 15)],
    'constraints': {'max_deviation': 0.5}
})

scenario.add_constraint({
    'type': 'avoid_collision',
    'objects': ['racks', 'pedestrians', 'other_vehicles'],
    'penalty': -50
})

# Run simulation
result = forklift_sim.run(
    duration=300,  # 5 minutes
    physics_time_step=1/120,  # High precision
    record_metrics=True
)

print(f"Scenarios completed: {result.objectives_completed}")
print(f"Collisions: {result.collision_count}")
print(f"Time utilization: {result.time_efficiency}%")
```

### Use Case 2: Crane Operation Training

```python
from physicore.industrial import CraneSimulator, LoadPhysics

crane_sim = CraneSimulator(
    name='overhead_crane_training',
    crane_type='overhead_gantry',
    capacity=10,  # tonnes
    span=20,  # meters
    lift_height=10
)

# Configure bridge crane
crane = crane_sim.create_crane(
    bridge_speed=60,  # m/min
    hoist_speed=8,  # m/min
    trolley_speed=30,  # m/min
    precision_mode=True
)

# Create load configurations
load = LoadPhysics(
    name='coil_steel',
    type='coil',
    mass=5000,  # kg
    dimensions=(1.2, 1.2, 0.8),
    center_of_gravity=(0, 0.6, 0),
    swing_characteristics={'natural_period': 2.5, 'damping': 0.02}
)

# Add rigging
load.add_sling(
    type='wire_rope',
    length=4,
    angle=45,  # degrees from horizontal
    capacity=6000
)

# Create training scenario
crane_scenario = crane_sim.create_scenario(
    name='coil_loading_operation',
    environment='steel_service_center'
)

crane_scenario.add_step({
    'id': 'approach_load',
    'description': 'Position crane over coil center',
    'tolerance': {'position': 0.1, 'swing': 3}
})

crane_scenario.add_step({
    'id': 'attach_load',
    'description': 'Connect slings to coil',
    'checklist': ['sling_ inspection', 'hook_alignment', 'weight_confirmed']
})

crane_scenario.add_step({
    'id': 'lift_load',
    'description': 'Hoist with controlled speed, monitor swing',
    'max_swing_angle': 5,
    'speed_limit': 3  # m/min during lift
})

crane_scenario.add_step({
    'id': 'transport',
    'description': 'Move to destination with minimal swing',
    'max_swing_angle': 3,
    'speed_profile': 'gentle_acceleration'
})

crane_scenario.add_step({
    'id': 'lower_load',
    'description': 'Place coil on pallet carefully',
    'tolerance': {'position': 0.05, 'impact': 'minimal'}
})
```

### Use Case 3: Safety Equipment Testing

```python
from physicore.safety import SafetyPhysics, ImpactSimulation, FallProtection

safety = SafetyPhysics(
    name='safety_equipment_testing'
)

# Test fall protection system
fall_protection = FallProtection(
    name='full_body_harness_test',
    harness_type='full_body_harness',
    anchor_point_height=6,  # m
    worker_mass=80,  # kg
    free_fall_distance=2,  # m
    shock_absorber=True
)

# Configure lanyard
fall_protection.configure_lanyard(
    type='shock_absorbing',
    length=2.0,
    leg_count=1,
    max_impact_force=6,  # kN (EN 355 limit)
    arrest_distance=1.75  # m maximum
)

# Simulate fall
fall_result = safety.simulate_fall(
    system=fall_protection,
    scenario='leg_loop_snag',
    anchor_compliance='rigid',
    test_mass=100  # kg (EN standard)
)

print(f"Free fall distance: {fall_result.free_fall}m")
print(f"Total arrest distance: {fall_result.total_distance}m")
print(f"Peak impact force: {fall_result.peak_force}kN")
print(f"Arrest time: {fall_result.arrest_time}ms")
print(f"Test result: {'PASS' if fall_result.passed else 'FAIL'}")

# Test hard hat impact
hard_hat_test = safety.test_hard_hat(
    model='industrial_type_2',
    impact_energy=50,  # Joules (EN 397)
    impact_point='crown',
    temperature=room_temp
)

print(f"Impact force: {hard_hat_test.impact_force}N")
print(f"Penetration: {hard_hat_test.penetration_depth}mm")
print(f"Shell integrity: {hard_hat_test.shell_integrity}%")
```

---

## 📊 Performance Optimization

### Mobile Device Optimization

```python
from physicore.optimization import PerformanceOptimizer, LODController

# Configure for mobile deployment
optimizer = PerformanceOptimizer(
    target_platform='mobile',
    target_fps=30,
    budget={'physics': 8, 'rendering': 15, 'ai': 7}  # ms per frame
)

# Configure LOD for physics
lod = LODController(
    levels=[
        {'distance': 0, 'quality': 'high', 'collision_shapes': 'exact'},
        {'distance': 20, 'quality': 'medium', 'collision_shapes': 'simplified'},
        {'distance': 50, 'quality': 'low', 'collision_shapes': 'bounding_box'}
    ]
)

# Apply optimizations
optimizations = optimizer.apply({
    'broadphase': 'dynamic_aabb',
    'solver': 'sequential_impulse',
    'sleep_threshold': 0.8,
    'contact_stiffness': 0.9,
    'sleep_start_threshold': 0.4,
    'cpu_threads': 4
})

# Monitor performance
performance_monitor = optimizer.create_monitor(
    metrics=['fps', 'physics_time', 'memory', 'battery']
)

performance_monitor.start()
print("Performance monitoring enabled")

# Get real-time stats
stats = performance_monitor.get_stats()
print(f"Average FPS: {stats.avg_fps}")
print(f"Physics time: {stats.physics_ms}ms")
print(f"Memory: {stats.memory_mb}MB")
```

---

## 🎮 Cross-Platform Export

### Unity Export

```python
from physicore.exporters import UnityPhysicsExporter

unity_exporter = UnityPhysicsExporter(
    project_path='./UnityProject/Assets/Physics',
    framework='physics3d',
    units='meters'
)

# Export physics configuration
unity_exporter.export_physics_settings(
    gravity=-9.81,
    solver_type='tgs',
    default_friction=0.6,
    bounce_threshold=0.5
)

# Export bodies as prefabs
unity_exporter.export_bodies([
    forklift,
    pallet_1,
    warehouse_floor,
    storage_rack
])

# Generate C# component
unity_exporter.generate_controller(
    body=forklift,
    class_name='ForkliftPhysicsController',
    include=[]
)

# Create physics materials
unity_exporter.export_materials([
    {'name': 'rubber', 'friction': 0.9, 'bounce': 0.3},
    {'name': 'concrete', 'friction': 0.7, 'bounce': 0.1},
    {'name': 'metal', 'friction': 0.5, 'bounce': 0.2}
])
```

### WebGL Export

```python
from physicore.exporters import WebGLPhysicsExporter

webgl_exporter = WebGLPhysicsExporter(
    framework='ammo.js',  # 'ammo.js' | 'cannon.js' | 'oimo.js'
    output='./webgl/physics/'
)

# Export for web
webgl_exporter.export({
    'bodies': [forklift, pallet_1, warehouse_floor],
    'settings': {
        'gravity': -9.81,
        'fixedTimeStep': 1/60,
        'maxSubSteps': 3
    },
    'optimization': {
        'enableSleeping': True,
        'solverIterations': 6,
        'broadphase': 'SAP'
    }
})

print("WebGL physics exported to ./webgl/physics/")
```

---

## 🛠️ Quick Start

### Installation

```bash
pip install physicore-sdk

# With GPU support
pip install physicore-sdk[gpu]

# All features
pip install physicore-sdk[all]
```

### Basic Usage

```python
from physicore import PhysicsEngine, RigidBody

# Initialize engine
engine = PhysicsEngine()

# Create simple scene
floor = engine.create_static_body(
    shape='plane',
    position=(0, 0, 0)
)

box = RigidBody(
    shape='box',
    dimensions=(1, 1, 1),
    mass=10,
    position=(0, 5, 0)
)

engine.add_body(box)

# Run simulation
for _ in range(600):  # 10 seconds at 60Hz
    engine.step()
    print(f"Box position: {box.position}")
```

---

## 📋 SDK API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `PhysicsEngine` | Main physics simulation engine |
| `RigidBody` | Rigid body physics object |
| `SoftBody` | Deformable body simulation |
| `FluidSystem` | SPH-based fluid simulation |
| `MechanicalSystem` | Multi-body mechanical systems |
| `ForkliftSimulator` | Specialized forklift training |
| `CraneSimulator` | Crane operation training |
| `SafetyPhysics` | Safety equipment testing |
| `PerformanceOptimizer` | Mobile optimization |

---

## 📚 Related SDKs from Codexxa

| SDK | Description |
|-----|-------------|
| **[SimAuth SDK](https://github.com/Codexxa-Business-Solution/simauth-sdk)** | AI-powered scenario authoring |
| **[XAPIBridge SDK](https://github.com/Codexxa-Business-Solution/xapibridge-sdk)** | SCORM/xAPI/LTI integration |
| **[TrainNet SDK](https://github.com/Codexxa-Business-Solution/trainnet-sdk)** | Multi-user collaborative training |
| **[IndusSim SDK](https://github.com/Codexxa-Business-Solution/indussim-sdk)** | Industrial training simulator |
| **[MedSim AI SDK](https://github.com/Codexxa-Business-Solution/medsim-ai-sdk)** | AI patient medical training |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **Physics Simulation** — Industrial-grade physics for training simulators
- **Forklift Training** — Realistic forklift operation simulators
- **Crane Simulation** — Overhead and mobile crane training
- **Safety Equipment Testing** — Virtual testing of PPE and safety gear
- **Mobile Optimization** — High-performance physics on mobile devices

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Simulator Solutions:** [codexxa.in/simulator-development](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in)

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>