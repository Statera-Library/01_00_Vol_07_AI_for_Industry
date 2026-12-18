**Volume 00.07. AI for Industry**

# 12. Autonomous Driving

## 12.00 Autonomous Driving Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

자율주행(Autonomous Driving)은 인공지능(Artificial Intelligence), 로보틱스(Robotics), 컴퓨터 비전(Computer Vision), 차량 공학(Vehicle Engineering), 실시간 의사결정(Real-time Decision-making)을 하나의 통합된 교통 시스템으로 결합하는 기술이다. 근본적인 목적은 차량이 주변 환경을 이해하고, 적절한 행동을 결정하며, 다양한 수준의 인간 개입을 통해 주행 작업을 수행하도록 하는 것이다. 기존의 자동차 자동화(Automotive Automation)와 달리 자율주행은 복잡하고 예측하기 어려운 환경에 지속적으로 적응해야 한다.

자율주행의 기반은 인식--의사결정--행동 루프(Perception--Decision--Action Loop)이다. 차량은 센서를 통해 환경 정보를 지속적으로 수집하고, 관측 데이터를 의미 있는 표현(Representation)으로 변환하며, 가능한 주행 전략을 평가하고 물리적인 제어 명령을 생성한다. 이러한 차량의 움직임은 새로운 환경 관측 데이터를 생성하며, 지속적인 피드백 사이클(Feedback Cycle)을 형성하여 시스템이 변화하는 교통 상황에 동적으로 대응할 수 있도록 한다.

주행 자동화(Driving Automation)는 일반적으로 SAE J3016 프레임워크(Framework)에 따라 레벨 0(Level 0)부터 레벨 5(Level 5)까지 총 여섯 단계로 분류된다. 레벨 0은 지속적인 주행 자동화가 없는 상태이며, 레벨 1과 레벨 2는 각각 운전자 지원(Driver Assistance)과 부분 주행 자동화(Partial Driving Automation)를 제공한다. 레벨 3은 조건부 자동화(Conditional Automation)를 도입하며, 레벨 4는 정의된 운영 조건에서 고도 자동화(High Automation)를 구현한다. 레벨 5는 인간 운전자가 대응할 수 있는 모든 조건에서 완전 주행 자동화(Full Driving Automation)를 구현하는 단계이다.

운행설계영역(Operational Design Domain, ODD)은 자동화된 주행 시스템이 작동하도록 설계된 환경적 및 운영적 조건을 정의한다. 이러한 조건에는 지리적 경계, 도로 유형, 차량 속도, 기상 조건, 조명 및 교통 특성 등이 포함될 수 있다. 운행설계영역을 정의하면 측정 가능한 시스템의 한계를 설정할 수 있으며, 적절한 대체 대응 메커니즘(Fallback Mechanism) 없이 자율주행 차량이 검증된 성능 범위를 벗어나 운행하는 것을 방지할 수 있다.

환경 인식(Environmental Perception)은 자율주행 차량이 주변의 물리적 세계를 이해할 수 있도록 한다. 카메라(Camera)는 시각 정보를 제공하고, 라이다(LiDAR)는 3차원 공간 측정 데이터를 생성하며, 레이더(Radar)는 객체의 거리와 상대 속도를 추정한다. 추가적인 센서는 차량 상태 추정(Vehicle State Estimation)과 환경 인식을 지원한다. 센서 융합(Sensor Fusion)은 상호 보완적인 관측 데이터를 결합하여 신뢰성을 향상시키고 개별 센싱 기술에 대한 의존성을 감소시킨다.

인공지능(Artificial Intelligence)은 원시 센서 측정 데이터를 구조화된 환경 표현(Structured Environmental Representation)으로 변환한다. 심층 신경망(Deep Neural Network)은 차량, 보행자, 자전거 이용자, 교통 신호, 도로 경계 및 기타 관련 객체를 식별한다. 객체 추적(Object Tracking)은 시간에 따른 객체의 움직임을 추정하며, 의미론적 분할(Semantic Segmentation)은 서로 다른 환경 영역을 구분한다. 이러한 기능을 통해 자율주행 차량은 단순히 물리적 장애물을 감지하는 것을 넘어 복잡한 장면을 해석할 수 있다.

위치 추정(Localization)은 운행 환경 내에서 자율주행 차량의 위치와 방향을 결정하는 과정이다. 글로벌 위성항법시스템(Global Navigation Satellite System, GNSS), 관성측정장치(Inertial Measurement Unit, IMU), 휠 오도메트리(Wheel Odometry), 환경 관측 데이터는 정확한 위치 추정에 기여한다. 고정밀 지도(High-Definition Map, HD Map)는 도로 형상, 차선 구조, 교차로 및 교통 규제에 관한 추가 정보를 제공할 수 있으며, 이러한 정보가 이용 가능하고 충분히 정확할 경우 신뢰성 높은 내비게이션(Navigation)을 지원한다.

예측(Prediction)은 주변 교통 참여자들의 잠재적인 움직임과 의도를 추정함으로써 환경에 대한 이해를 미래 시점으로 확장한다. 자율주행 차량은 보행자의 도로 횡단, 차량의 차선 변경, 예상치 못한 급제동 및 교차로에서의 상호작용을 예측해야 한다. 확률적 예측 모델(Probabilistic Prediction Model)은 여러 가지 가능한 결과를 표현하여 모든 교통 참여자가 예측 가능한 방식으로 행동한다고 가정하는 대신 불확실성(Uncertainty)을 고려할 수 있도록 한다.

행동 계획(Behavior Planning)은 환경 관측 데이터, 예측된 움직임, 내비게이션 목표 및 교통 규제를 기반으로 적절한 주행 전략을 결정한다. 대표적인 의사결정에는 차선 유지(Lane Keeping), 양보(Yielding), 추월(Overtaking), 정지(Stopping), 합류(Merging), 교차로 통과 등이 포함된다. 계획 시스템(Planning System)은 안전성, 법규 준수, 승객의 승차감 및 교통 효율성 사이의 균형을 유지하면서 선택된 행동이 여전히 적절한지 지속적으로 평가해야 한다.

모션 계획(Motion Planning)은 상위 수준의 주행 의사결정을 물리적으로 실행 가능한 차량 궤적(Vehicle Trajectory)으로 변환한다. 이러한 궤적은 시간에 따른 차량의 목표 위치, 방향, 속도 및 가속도를 정의한다. 차량의 크기, 조향 한계, 제동 성능, 도로 형상 및 장애물의 위치는 계획 과정의 제약조건(Constraint)으로 작용한다. 효과적인 모션 계획은 시스템이 모델링한 운영 조건 내에서 부드럽고 충돌이 없는 궤적(Collision-free Trajectory)을 생성한다.

차량 제어(Vehicle Control)는 계획된 궤적을 조향(Steering), 가속(Acceleration), 제동(Braking) 명령으로 변환한다. 피드백 제어 알고리즘(Feedback Control Algorithm)은 목표 차량 상태와 측정된 차량 상태를 지속적으로 비교하고 편차를 보정한다. 고전적 제어 기법(Classical Control Technique)과 모델 예측 제어(Model Predictive Control, MPC)는 학습 기반 구성요소(Learning-based Component)와 함께 작동할 수 있다. 신뢰성 높은 제어를 위해서는 차량 동역학(Vehicle Dynamics), 타이어 거동, 액추에이터(Actuator)의 한계, 도로 마찰 및 통신 지연을 고려해야 한다.

전통적인 자율주행 아키텍처(Autonomous Driving Architecture)는 인식, 위치 추정, 예측, 계획 및 제어 기능을 전문화된 소프트웨어 모듈로 분리한다. 모듈형 아키텍처(Modular Architecture)는 명확한 인터페이스(Interface)를 제공하고 구성요소 수준의 검증을 향상시키며 결함 진단(Fault Diagnosis)을 단순화한다. 반면 종단간 학습 아키텍처(End-to-End Learning Architecture)는 여러 주행 기능을 신경망 내부에 통합하며, 하이브리드 접근법(Hybrid Approach)은 학습된 환경 표현과 구조화된 계획 및 안전 제약조건을 결합한다.

실시간 컴퓨팅 인프라(Real-time Computing Infrastructure)는 자율주행 의사결정이 차량의 물리적 거동에 직접적인 영향을 미치기 때문에 필수적이다. 임베디드 프로세서(Embedded Processor), 그래픽 처리장치(Graphics Processing Unit, GPU), 특수 목적 인공지능 가속기(AI Accelerator)는 엄격한 시간 제약조건에서 인식 및 계획 알고리즘을 실행한다. 차량 통신 네트워크(Automotive Communication Network)는 센서, 컴퓨팅 플랫폼 및 전자제어장치(Electronic Control Unit, ECU)를 연결한다. 시스템 아키텍처는 연산 성능, 지연시간(Latency), 에너지 소비 및 열 관리(Thermal Management) 사이의 균형을 유지해야 한다.

안전 공학(Safety Engineering)은 자율주행이 신뢰할 수 있는 산업 기술로 발전하기 위한 조건을 확립한다. 기능 안전(Functional Safety), 의도된 기능의 안전성(Safety of the Intended Functionality, SOTIF), 사이버보안(Cybersecurity), 이중화(Redundancy), 결함 관리(Fault Management)는 서로 다른 운영 위험 요인에 대응한다. 시뮬레이션(Simulation), 시나리오 기반 시험(Scenario-based Testing), 통제된 실험(Controlled Experiment), 실제 환경 검증(Real-world Validation)은 시스템의 성능을 평가하고 한계를 식별하기 위한 상호 보완적인 근거를 제공한다.

궁극적으로 자율주행은 체화된 지능(Embodied Intelligence)과 물리적 인공지능(Physical AI)의 대표적인 응용 분야로서 컴퓨팅 기반 지능(Computational Intelligence)과 물리적인 교통 시스템을 연결한다. 자율주행의 산업적 성공은 고도화된 인공지능 모델뿐만 아니라 신뢰성 높은 차량 아키텍처, 포괄적인 검증(Comprehensive Validation), 규제 준수(Regulatory Compliance), 경제적으로 지속 가능한 배치(Deployment)에 달려 있다. 이러한 기반 기술은 더욱 높은 성능과 신뢰성을 갖춘 자동화 교통 시스템(Automated Transportation System)을 개발하기 위한 토대를 형성한다.

## 12.01 Perception for Autonomous Driving

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

인식(Perception)은 자율주행 차량(Autonomous Vehicle)이 주변 환경을 이해하고 물리적 세계와 안전하게 상호작용할 수 있도록 하는 핵심 능력이다. 인식은 원시 센서 측정 데이터(Raw Sensor Measurement)를 도로, 장애물, 교통 참여자 및 환경 조건에 관한 의미 있는 표현(Representation)으로 변환한다. 기존의 센싱 시스템(Sensing System)과 달리 자율주행 인식은 불확실하고 빈번하게 변화하는 운영 조건에서 동적인 장면을 지속적으로 해석해야 한다.

자율주행 차량은 상호 보완적인 환경 정보를 수집하기 위해 다양한 센싱 기술(Sensing Technology)을 활용한다. 카메라(Camera)는 시각적 외형, 색상, 질감 및 의미론적 정보(Semantic Information)를 제공하며, 라이다(Light Detection and Ranging, LiDAR)는 주변 구조물을 표현하는 3차원 포인트 클라우드(3D Point Cloud)를 생성한다. 레이더(Radio Detection and Ranging, Radar)는 객체의 거리와 상대 속도를 측정하며, 가시성이 낮거나 열악한 기상 조건에서도 유용한 관측 정보를 제공한다.

카메라 기반 인식(Camera-based Perception)은 컴퓨터 비전(Computer Vision)과 딥러닝(Deep Learning) 알고리즘을 광범위하게 활용한다. 합성곱 신경망(Convolutional Neural Network, CNN)과 비전 트랜스포머(Vision Transformer, ViT)는 이미지에서 계층적 시각 특징(Hierarchical Visual Feature)을 추출하여 차량, 보행자, 자전거 이용자, 교통 표지판 및 도로 표시를 인식할 수 있도록 한다. 단안 비전(Monocular Vision)과 스테레오 비전(Stereo Vision)은 환경의 깊이를 추정할 수 있지만, 정확도는 조명, 보정 상태, 장면 특성 및 관측 거리에 따라 달라진다.

라이다 기반 인식(LiDAR-based Perception)은 레이저 펄스(Laser Pulse)를 방출하고 반사되어 돌아오는 시간을 계산함으로써 직접적인 공간 측정 정보를 제공한다. 이를 통해 생성된 포인트 클라우드(Point Cloud)는 주변 객체와 기반시설의 3차원 기하학적 구조를 표현한다. 딥러닝 아키텍처(Deep Learning Architecture)는 이러한 비정형 공간 측정 데이터를 처리하여 장애물을 식별하고, 객체의 크기를 추정하며, 주행 가능한 표면(Traversable Surface)을 구분한다. 그러나 라이다의 성능은 열악한 대기 조건에서 저하될 수 있다.

레이더 기반 인식(Radar-based Perception)은 전자기파(Electromagnetic Wave) 측정을 통해 환경에 대한 이해를 향상시킨다. 차량용 레이더 시스템(Automotive Radar System)은 객체의 거리, 상대 속도 및 각도 위치를 추정하여 충돌 회피(Collision Avoidance)와 움직임 추정(Motion Estimation)을 지원한다. 레이더는 일반적으로 어둠, 안개 및 강수 조건에서도 유용한 센싱 능력을 유지하지만, 제한된 공간 해상도(Spatial Resolution)와 다중경로 반사(Multipath Reflection)는 복잡한 교통 환경의 해석을 어렵게 만들 수 있다.

센서 융합(Sensor Fusion)은 다양한 센싱 모달리티(Sensing Modality)에서 획득한 관측 데이터를 보다 포괄적인 환경 표현(Environmental Representation)으로 통합한다. 초기 융합(Early Fusion)은 원시 측정 데이터 또는 최소한으로 처리된 측정 데이터를 결합하고, 중간 융합(Intermediate Fusion)은 추출된 특징을 통합하며, 후기 융합(Late Fusion)은 독립적으로 생성된 검출 결과를 결합한다. 효과적인 센서 융합을 위해서는 이기종 센서(Heterogeneous Sensor) 간의 공간 보정(Spatial Calibration), 시간 동기화(Temporal Synchronization), 불확실성 추정(Uncertainty Estimation) 및 일관된 좌표 변환(Coordinate Transformation)이 필요하다.

객체 검출(Object Detection)은 주행 환경 내에서 관련 객체를 식별하고 위치를 결정하는 기술이다. 2차원 객체 검출(2D Object Detection)은 이미지 좌표계에서 경계 상자(Bounding Box)를 생성하는 반면, 3차원 객체 검출(3D Object Detection)은 물리적 공간에서 객체의 위치, 크기 및 방향을 추정한다. 현대적인 객체 검출 아키텍처(Detection Architecture)는 실시간 차량 운행에 필요한 충분히 낮은 추론 지연시간(Inference Latency)을 유지하면서 다양한 거리, 관측 각도 및 가려짐(Occlusion) 조건에서 객체를 인식해야 한다.

의미론적 분할(Semantic Segmentation)은 개별 이미지 픽셀(Pixel) 또는 공간상의 점에 환경 범주를 할당하는 기술이다. 이를 통해 도로, 보도, 식생, 차량, 보행자, 건물 및 기타 관련 요소를 구분할 수 있다. 인스턴스 분할(Instance Segmentation)은 동일한 의미론적 범주에 속하는 개별 객체를 추가적으로 분리한다. 이러한 표현 방식은 환경의 경계, 주행 가능한 표면 및 주변 객체 간의 관계를 식별함으로써 상세한 장면 이해(Scene Understanding)를 지원한다.

다중 객체 추적(Multi-Object Tracking, MOT)은 연속적인 센서 관측 데이터에서 검출된 객체의 식별 정보(Identity)를 일관되게 유지하는 기술이다. 추적 알고리즘(Tracking Algorithm)은 일시적인 가려짐과 검출 실패를 관리하면서 객체의 위치, 속도, 가속도 및 이동 이력을 추정한다. 칼만 필터(Kalman Filter), 확률적 연관 기법(Probabilistic Association Method) 및 신경망 기반 추적 아키텍처(Neural Tracking Architecture)는 후속 움직임 예측(Motion Prediction)과 행동 계획(Behavior Planning)을 지원하는 안정적인 시간적 표현(Temporal Representation)을 형성하는 데 기여한다.

조감도 기반 인식(Bird\'s-eye View Perception, BEV Perception)은 다양한 센서의 관측 데이터를 주변 환경에 대한 통합된 하향식 표현(Top-down Representation)으로 변환한다. 이러한 표현은 객체, 도로 구조 및 주행 가능한 영역을 공통 좌표계(Common Coordinate System)에서 표현함으로써 공간적 추론(Spatial Reasoning)을 단순화한다. 트랜스포머 기반 아키텍처(Transformer-based Architecture)는 다중 카메라 특징(Multi-camera Feature)과 시간적 관측 데이터를 통합하여 자율주행 의사결정에 적합한 조감도 표현(BEV Representation)을 구성할 수 있다.

점유 예측(Occupancy Prediction)은 3차원 공간의 특정 영역이 점유 상태(Occupied), 자유 상태(Free) 또는 불확실한 상태(Uncertain)인지를 추정함으로써 기존 객체 검출의 기능을 확장한다. 객체 중심 표현(Object-centric Representation)과 달리 점유 모델(Occupancy Model)은 명시적인 분류 없이도 불규칙한 장애물과 이전에 알려지지 않은 객체 범주를 표현할 수 있다. 동적 점유 표현(Dynamic Occupancy Representation)은 환경의 움직임을 추가적으로 추정하여 충돌 회피와 궤적 생성(Trajectory Generation)에 더욱 풍부한 공간 정보를 제공한다.

시간적 인식(Temporal Perception)은 개별 센서 프레임(Sensor Frame)을 넘어 환경에 대한 이해를 향상시키기 위해 과거의 관측 데이터를 활용한다. 순차 신경망(Sequential Neural Network), 시간적 트랜스포머(Temporal Transformer) 및 특징 집계 메커니즘(Feature Aggregation Mechanism)은 움직임 패턴을 포착하고 맥락 정보(Contextual Information)를 유지한다. 일시적인 가시성 제한과 측정 잡음(Measurement Noise)을 보완함으로써 시간적 인식은 더욱 일관된 장면 해석(Scene Interpretation)을 지원하지만, 누적되는 추정 오차(Estimation Error)는 신중하게 관리되어야 한다.

신뢰성 높은 인식을 구현하기 위해서는 불확실성(Uncertainty)과 환경 변동성(Environmental Variability)을 명시적으로 관리해야 한다. 열악한 기상 조건, 센서 오염, 비정상적인 객체, 변화하는 조명 및 익숙하지 않은 도로 구조는 모델의 성능을 저하시킬 수 있다. 신뢰도 보정(Confidence Calibration), 분포 외 데이터 검출(Out-of-Distribution Detection, OOD Detection), 센서 상태 모니터링(Sensor Health Monitoring) 및 중복 센싱(Redundant Sensing)은 신뢰하기 어려운 관측 데이터를 식별하는 데 도움을 준다. 이러한 메커니즘은 후속 시스템이 상황에 적합한 보수적 주행 전략(Conservative Driving Strategy)을 채택할 수 있도록 한다.

산업용 인식 기술 개발(Industrial Perception Development)은 광범위한 데이터 수집(Data Collection), 데이터 주석(Annotation), 학습(Training) 및 검증(Validation) 파이프라인에 의존한다. 실제 주행 데이터셋(Real-world Driving Dataset)은 다양한 환경 조건을 수집하며, 시뮬레이션(Simulation)과 합성 데이터 생성(Synthetic Data Generation)은 드물거나 위험한 시나리오를 보완한다. 성능 평가(Evaluation)는 검출 정확도, 공간 추정 오차, 추적 일관성, 추론 지연시간 및 강건성(Robustness)을 고려한다. 평균 정확도만으로는 운영 안전성(Operational Safety)을 입증할 수 없으므로 시나리오 기반 검증(Scenario-based Validation)이 필수적이다.

궁극적으로 자율주행 인식(Autonomous Driving Perception)은 위치 추정(Localization), 행동 계획(Behavior Planning), 모션 계획(Motion Planning) 및 차량 제어(Vehicle Control)를 위한 환경적 기반을 제공한다. 인식 기술의 효과는 센싱 하드웨어(Sensing Hardware), 인공지능 모델(Artificial Intelligence Model), 실시간 컴퓨팅 인프라(Real-time Computing Infrastructure) 및 안전 공학(Safety Engineering)의 유기적인 통합에 달려 있다. 미래의 인식 시스템은 더욱 신뢰성 높은 물리적 지능(Physical Intelligence)을 지원하기 위해 멀티모달 학습(Multimodal Learning), 시간적 추론(Temporal Reasoning) 및 공간적 세계 모델(Spatial World Model)을 점차 통합하는 방향으로 발전할 것이다.

## 12.02 Localization and HD Maps

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

위치 추정(Localization)과 고정밀 지도(High-Definition Map, HD Map)는 자율주행 시스템(Autonomous Driving System)의 핵심 구성요소로서 차량이 주변 환경 내에서 자신의 위치, 방향 및 공간적 관계를 파악할 수 있도록 한다. 인식(Perception)이 객체와 환경 구조물을 식별하는 역할을 수행한다면, 위치 추정은 차량이 지리적 기준 좌표계(Geographical Reference Frame) 내에서 어디에 존재하는지를 결정한다. 정확한 위치 추정은 신뢰성 높은 내비게이션(Navigation), 궤적 계획(Trajectory Planning) 및 안전한 차량 제어(Vehicle Control)를 위해 필수적이다.

자율주행 위치 추정(Autonomous Driving Localization)은 기존 내비게이션 시스템보다 훨씬 높은 정확도와 신뢰성을 요구한다. 일반적인 위성항법(Satellite Navigation)은 대략적인 도로 위치를 식별하는 데 충분한 정보를 제공할 수 있지만, 자동화된 주행은 흔히 차선 수준 위치 추정(Lane-level Positioning) 또는 서브미터 수준 위치 추정(Sub-meter Positioning)을 요구한다. 위치 추정 시스템은 변화하는 환경 조건에서도 일관된 성능을 유지하면서 차량의 위치와 방향을 지속적으로 추정해야 한다.

글로벌 위성항법시스템(Global Navigation Satellite System, GNSS)은 항법 위성(Navigation Satellite)에서 송신하는 신호를 통해 절대적인 지리적 위치 정보를 제공한다. 실시간 이동측위(Real-Time Kinematic, RTK)와 정밀 단독측위(Precise Point Positioning, PPP)와 같은 기술은 보정 데이터(Correction Data)와 고도화된 추정 기법(Estimation Method)을 활용하여 위치 추정 정확도를 향상시킬 수 있다. 그러나 위성 신호 차단(Satellite Signal Obstruction), 대기 교란(Atmospheric Disturbance) 및 다중경로 반사(Multipath Reflection)는 위치 추정의 신뢰성을 크게 저하시킬 수 있다.

관성측정장치(Inertial Measurement Unit, IMU)는 선형 가속도(Linear Acceleration)와 각속도(Angular Velocity)를 측정하여 차량의 움직임을 추정한다. 관성항법(Inertial Navigation)은 외부 환경 관측 데이터나 위성 신호에 의존하지 않고 지속적인 움직임 정보를 제공한다. 그러나 관성 측정값을 적분하는 과정에서는 센서 잡음(Sensor Noise)과 편향(Bias)으로 인해 오차가 누적된다. 관성항법과 외부 위치 측정 데이터를 결합하면 장기적인 추정 드리프트(Estimation Drift)를 보정하는 데 도움이 된다.

휠 오도메트리(Wheel Odometry)는 바퀴의 회전 측정값과 차량 운동학 모델(Vehicle Kinematic Model)을 활용하여 차량의 이동 거리와 방향 변화를 추정한다. 특히 위성 신호를 일시적으로 사용할 수 없는 상황에서 유용한 단기 움직임 정보를 제공한다. 그러나 바퀴 미끄러짐(Wheel Slip), 타이어 변형(Tire Deformation), 불균일한 도로 표면 및 보정 오차(Calibration Error)는 추정 정확도를 저하시킬 수 있다. 따라서 신뢰성 높은 위치 추정을 위해서는 오도메트리(Odometry)와 독립적인 센싱 기술(Sensing Technology)을 결합해야 한다.

시각적 위치 추정(Visual Localization)은 카메라 이미지에서 환경 특징(Environmental Feature)을 식별하고 추적함으로써 차량의 위치를 결정한다. 도로 표시, 건물, 교통 표지판 및 기타 안정적인 구조물은 차량의 움직임과 지리적 위치를 추정하기 위한 공간적 기준(Spatial Reference)을 제공한다. 시각적 오도메트리(Visual Odometry)와 시각적 동시 위치 추정 및 지도 작성(Visual Simultaneous Localization and Mapping, Visual SLAM)은 위성 신호를 사용할 수 없는 환경(Satellite-denied Environment)에서 내비게이션을 지원하지만, 성능은 조명 조건과 특징점의 가용성에 따라 달라진다.

라이다 기반 위치 추정(LiDAR-based Localization)은 3차원 환경 측정 데이터를 사전에 구축된 지도 또는 연속적인 센서 관측 데이터와 비교하여 차량의 위치를 추정한다. 반복 최근접점(Iterative Closest Point, ICP)과 정규분포 변환(Normal Distributions Transform, NDT)을 포함하는 포인트 클라우드 정합 알고리즘(Point Cloud Registration Algorithm)은 측정된 구조물을 기준 데이터(Reference Data)와 정렬한다. 이러한 기술은 충분히 구별 가능한 환경 특징이 존재할 경우 높은 공간적 정확도(Spatial Accuracy)를 달성할 수 있다.

고정밀 지도(High-Definition Map, HD Map)는 기존 내비게이션 지도의 기능을 넘어 도로 환경에 대한 상세한 디지털 표현(Digital Representation)을 제공한다. 고정밀 지도는 차선 경계(Lane Boundary), 도로 형상(Road Geometry), 교차로(Intersection), 교통 표지판, 고도 변화(Elevation Change) 및 주행 제한(Driving Restriction) 등을 표현한다. 이러한 정보는 자율주행 차량에 실시간 인식(Real-time Perception)을 보완하는 구조화된 환경 지식(Structured Environmental Knowledge)을 제공하며, 예측 기반 주행 의사결정(Predictive Driving Decision)을 지원한다.

고정밀 지도는 일반적으로 기하학적(Geometric), 의미론적(Semantic), 위상학적(Topological) 및 규제적(Regulatory) 특성을 표현하는 여러 정보 계층(Information Layer)으로 구성된다. 기하학적 계층(Geometric Layer)은 물리적인 도로 구조를 표현하고, 의미론적 계층(Semantic Layer)은 의미 있는 환경 요소를 식별한다. 위상학적 계층(Topological Layer)은 차선과 도로 구간 사이의 연결성을 표현하며, 규제 계층(Regulatory Layer)은 교통 규칙을 부호화한다. 이러한 계층들은 공간적 추론(Spatial Reasoning)과 맥락 인식 내비게이션(Context-aware Navigation)을 지원한다.

지도 기반 위치 추정(Map-based Localization)은 관측된 환경 특징을 고정밀 지도에 저장된 대응 특징과 정합(Map Matching)함으로써 차량의 위치를 결정한다. 카메라(Camera), 라이다(LiDAR) 및 레이더(Radar)는 이러한 정합 과정에 상호 보완적인 관측 데이터를 제공할 수 있다. 확률적 추정 알고리즘(Probabilistic Estimation Algorithm)은 가능한 차량 위치 후보를 평가하고 불확실성(Uncertainty)을 정량화한다. 정확한 지도 정합은 센서 측정 데이터의 품질과 저장된 지도 정보의 유효성 모두에 의존한다.

다중 센서 위치 추정(Multisensor Localization)은 위성 위치 측정, 관성 측정, 휠 오도메트리 및 환경 관측 데이터를 하나의 통합된 차량 상태 추정(Vehicle State Estimation)으로 결합한다. 확장 칼만 필터(Extended Kalman Filter, EKF), 입자 필터(Particle Filter) 및 팩터 그래프 최적화(Factor Graph Optimization)는 서로 다른 불확실성 특성을 가진 측정 데이터를 결합하기 위해 널리 활용된다. 효과적인 통합을 위해서는 정밀한 센서 보정(Sensor Calibration), 시간 동기화(Temporal Synchronization) 및 일관된 좌표계 변환(Coordinate Frame Transformation)이 필요하다.

동시 위치 추정 및 지도 작성(Simultaneous Localization and Mapping, SLAM)은 자율주행 차량이 주변 환경에 대한 표현을 구축하거나 갱신하면서 동시에 자신의 위치를 추정할 수 있도록 한다. SLAM은 공간적 일관성(Spatial Consistency)을 유지하기 위해 움직임 추정(Motion Estimation), 환경 특징 연관(Environmental Feature Association) 및 지도 최적화(Map Optimization)를 결합한다. 루프 폐쇄 검출(Loop Closure Detection)은 이전에 방문했던 위치를 다시 인식할 때 누적된 드리프트를 보정하는 데 도움을 주며, 기존 지도를 사용할 수 없거나 지도 정보가 오래된 환경에서의 내비게이션을 지원한다.

산업적 규모(Industrial Scale)에서 고정밀 지도를 유지하는 것은 도로 환경이 지속적으로 변화하기 때문에 상당한 운영상의 어려움을 수반한다. 도로 공사, 일시적인 차선 폐쇄, 변경된 교통 규제 및 기반시설 개발은 이전에 기록된 정보의 유효성을 저하시킬 수 있다. 차량군 기반 지도 작성 시스템(Fleet-based Mapping System)은 분산된 차량에서 관측 데이터를 수집하고, 환경 변화(Environmental Change)를 검출하며, 중앙 집중식 처리(Centralized Processing)와 검증(Validation)을 통해 지도 갱신(Map Update)을 지원한다.

위치 추정 무결성(Localization Integrity)은 위치 추정 결과가 자율주행 의사결정에 활용될 수 있을 만큼 충분한 신뢰성을 유지하도록 하는 데 필수적이다. 시스템은 추정 불확실성(Estimation Uncertainty)을 모니터링하고, 일관되지 않은 측정값을 검출하며, 위치 추정 오류가 차량의 안전성을 저해하기 전에 이를 식별해야 한다. 위치 추정 정확도가 운영 요구사항(Operational Requirement)을 충족하지 못하는 경우, 적절한 대체 대응 전략(Fallback Strategy)에는 주행 속도 감소, 주행 기동 제한 또는 더욱 안전한 운영 상태로의 제어된 전환(Controlled Transition)이 포함될 수 있다.

현대적인 자율주행 아키텍처(Autonomous Driving Architecture)는 고비용 지도 구축 인프라에 대한 의존성을 줄이기 위해 지도 경량화(Map-light) 및 무지도 내비게이션(Mapless Navigation) 기술을 점차 활발하게 연구하고 있다. 신경망(Neural Network)은 센서 관측 데이터로부터 도로 형상, 차선 연결성(Lane Connectivity) 및 국소적인 환경 구조(Local Environmental Structure)를 직접 추론할 수 있다. 이러한 접근법은 지리적 확장성(Geographical Scalability)을 향상시킬 수 있지만, 다양한 운영 조건에서 신뢰성 높은 공간적 추론, 불확실성 관리(Uncertainty Management) 및 안전성을 입증해야 한다.

궁극적으로 위치 추정(Localization)과 고정밀 지도(HD Map)는 환경 인식(Environmental Perception)을 행동 계획(Behavior Planning), 모션 계획(Motion Planning) 및 차량 제어(Vehicle Control)와 연결하는 공간적 기반(Spatial Foundation)을 형성한다. 이러한 기술의 산업적 효과는 정확한 센싱, 강건한 추정 알고리즘(Robust Estimation Algorithm), 신뢰성 높은 지도 유지관리(Map Maintenance) 및 실시간 컴퓨팅 인프라(Real-time Computing Infrastructure)에 달려 있다. 미래의 시스템은 확장 가능한 자율주행 교통 시스템(Scalable Autonomous Transportation System)을 지원하기 위해 학습 기반 공간 표현(Learned Spatial Representation), 협력적 지도 작성(Collaborative Mapping) 및 적응형 위치 추정(Adaptive Localization)을 점차 통합하는 방향으로 발전할 것이다.

## 12.03 Behavior Planning

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

행동 계획(Behavior Planning)은 자율주행 차량이 주변 환경에 어떻게 대응하고 내비게이션 목표(Navigation Objective)를 달성해야 하는지를 결정하는 의사결정 계층(Decision-making Layer)이다. 행동 계획은 환경 인식(Environmental Perception), 위치 추정(Localization) 및 움직임 예측(Motion Prediction)을 실행 가능한 주행 전략(Driving Strategy)과 연결한다. 조향이나 제동 명령을 직접 생성하는 대신 교통 상황, 운영 제약조건(Operational Constraint) 및 안전 요구사항(Safety Requirement)을 기반으로 적절한 주행 기동(Maneuver)을 선택한다.

행동 계획의 근본적인 목적은 환경에 대한 이해를 상황에 적합한 주행 의사결정(Contextually Appropriate Driving Decision)으로 변환하는 것이다. 자율주행 차량은 현재 차선을 유지할 시점, 차선을 변경할 시점, 다른 교통 참여자에게 양보할 시점, 교차로에서 정지할 시점 또는 교통 흐름에 합류할 시점을 결정해야 한다. 이러한 의사결정을 위해서는 환경 조건, 예측된 상호작용(Predicted Interaction), 차량의 성능 및 대안적 행동(Alternative Action)의 잠재적 결과를 지속적으로 평가해야 한다.

행동 계획은 계층적 자율주행 아키텍처(Hierarchical Autonomous Driving Architecture) 내에서 작동한다. 경로 계획(Route Planning)은 목적지까지의 전체적인 내비게이션 경로를 결정하며, 행동 계획은 해당 경로를 따라 수행할 전술적 주행 기동(Tactical Driving Maneuver)을 선택한다. 이후 모션 계획(Motion Planning)은 선택된 행동에 대응하는 물리적으로 실행 가능한 궤적(Physically Feasible Trajectory)을 생성한다. 이러한 계층적 구성은 전략적 내비게이션(Strategic Navigation), 전술적 의사결정(Tactical Decision-making) 및 운영 수준의 차량 움직임(Operational Vehicle Movement)을 분리한다.

환경 표현(Environmental Representation)은 신뢰성 높은 행동 계획에 필요한 정보를 제공한다. 객체 검출(Object Detection), 객체 추적(Object Tracking), 의미론적 분할(Semantic Segmentation), 위치 추정(Localization) 및 고정밀 지도(High-Definition Map, HD Map)는 주변 차량, 보행자, 도로 구조 및 교통 규제를 종합적으로 표현한다. 행동 계획기(Behavior Planner)는 이러한 표현을 현재 차량 상태(Vehicle State)와 통합하여 상황 인식(Situational Awareness)을 확립하고, 실행 가능한 주행 기회와 잠재적 위험 요소(Potential Hazard)를 식별한다.

움직임 예측(Motion Prediction)은 주변 교통 참여자들이 주행 의사결정에 지속적으로 영향을 미치기 때문에 행동 계획에서 핵심적인 역할을 수행한다. 예측 알고리즘(Prediction Algorithm)은 차량, 보행자 및 자전거 이용자의 가능한 미래 궤적(Future Trajectory), 의도(Intention) 및 상호작용(Interaction)을 추정한다. 인간의 행동은 본질적으로 불확실하므로 확률적 예측(Probabilistic Prediction)은 자율주행 차량이 단일한 결정론적 예측(Deterministic Forecast)에 의존하는 대신 여러 가지 잠재적 결과를 평가할 수 있도록 한다.

규칙 기반 행동 계획(Rule-based Behavior Planning)은 명시적으로 정의된 조건, 논리적 규칙(Logical Rule) 및 의사결정 구조(Decision Structure)를 통해 주행 지식을 표현한다. 유한 상태 기계(Finite State Machine, FSM)는 주행 행동을 차선 추종(Lane Following), 차선 변경(Lane Changing), 양보(Yielding) 및 정지(Stopping)와 같은 이산적 상태(Discrete State)로 구성한다. 상태 간 전이(State Transition)는 지정된 조건이 충족될 때 발생한다. 이러한 접근법은 해석 가능성(Interpretability)과 예측 가능한 실행을 제공하지만, 다양한 교통 환경에서는 복잡성이 점차 증가한다.

행동 트리(Behavior Tree, BT)는 재사용 가능한 행동 구성요소(Reusable Behavioral Component)를 통해 주행 의사결정을 구성하는 계층적 접근법(Hierarchical Approach)을 제공한다. 조건(Condition), 행동(Action), 시퀀스(Sequence) 및 대체 대응 메커니즘(Fallback Mechanism)을 활용하면 단순한 의사결정 단위로부터 복잡한 주행 전략을 구성할 수 있다. 기존의 유한 상태 기계와 비교하여 행동 트리는 모듈성(Modularity)과 유지보수성(Maintainability)을 향상시킬 수 있다. 또한 계층적 구조는 안전 조건과 운영 우선순위(Operational Priority)에 대한 지속적인 평가를 지원한다.

최적화 기반 행동 계획(Optimization-based Behavior Planning)은 수학적 목적함수(Mathematical Objective Function)와 운영 제약조건(Operational Constraint)을 활용하여 대안적인 주행 기동을 평가한다. 행동 후보(Candidate Behavior)는 충돌 위험(Collision Risk), 교통 효율성(Traffic Efficiency), 승객의 승차감(Passenger Comfort), 이동 시간(Travel Time) 및 규제 준수(Regulatory Compliance)를 기준으로 평가될 수 있다. 행동 계획기는 필수적인 안전 제약조건(Safety Constraint)을 충족하고 환경적 불확실성을 고려하면서 이러한 목표 사이의 균형을 유지하여 적절한 행동을 선택한다.

확률적 의사결정 프레임워크(Probabilistic Decision-making Framework)는 환경 정보와 미래 결과를 정확하게 결정할 수 없는 상황에 대응한다. 마르코프 의사결정 과정(Markov Decision Process, MDP)과 부분 관측 마르코프 의사결정 과정(Partially Observable Markov Decision Process, POMDP)은 불확실성(Uncertainty)하에서 행동을 평가하기 위한 수학적 기반을 제공한다. 이러한 프레임워크는 가능한 상태 전이(State Transition), 관측(Observation) 및 장기적 결과(Long-term Consequence)를 고려하여 복잡한 주행 시나리오에서 더욱 적응적인 의사결정(Adaptive Decision-making)을 지원한다.

학습 기반 행동 계획(Learning-based Behavior Planning)은 기계학습(Machine Learning)을 활용하여 시범 데이터(Demonstration Data), 시뮬레이션(Simulation) 및 상호작용 데이터(Interaction Data)로부터 주행 전략을 습득한다. 모방학습(Imitation Learning)은 자율주행 시스템이 인간의 주행에서 관찰된 행동 패턴을 재현할 수 있도록 하며, 강화학습(Reinforcement Learning)은 보상(Reward)과 환경 피드백(Environmental Feedback)을 통해 행동을 최적화한다. 이러한 접근법은 복잡한 의사결정 패턴을 학습할 수 있지만, 일반화 능력(Generalization Capability)과 안전성에 대한 포괄적인 평가가 필요하다.

상호작용 기반 행동 계획(Interactive Behavior Planning)은 자율주행 차량이 여러 독립적인 의사결정 에이전트(Decision-making Agent)가 존재하는 환경에서 작동한다는 사실을 고려한다. 차량의 주행 기동은 주변 교통 참여자들에게 영향을 미치며, 이들의 반응은 다시 자율주행 차량에 영향을 미친다. 게임 이론 기반 모델(Game-theoretic Model)과 다중 에이전트 학습(Multi-agent Learning) 기법은 이러한 상호 영향 관계(Reciprocal Interaction)를 표현하는 데 도움을 주며, 특히 교통 합류, 차선 변경, 교차로 통과 협상(Intersection Negotiation) 및 기타 협력적 주행 상황(Cooperative Driving Situation)에서 유용하다.

위험 인식 행동 계획(Risk-aware Behavior Planning)은 불확실성과 잠재적 위험에 대한 명시적인 평가를 주행 기동 선택 과정에 통합한다. 충돌 예상 시간(Time-to-Collision, TTC), 예측 점유 상태(Predicted Occupancy), 정지 거리(Stopping Distance) 및 확률적 충돌 추정(Probabilistic Collision Estimation)은 운영 위험(Operational Risk)을 평가하는 데 유용한 지표를 제공한다. 환경 정보의 신뢰성이 저하되거나 예측된 상호작용이 위험해지는 경우, 행동 계획기는 보수적인 행동(Conservative Behavior)을 우선시하고 적절한 안전 여유(Safety Margin)를 유지해야 한다.

교통 규제(Traffic Regulation)와 사회적으로 수용 가능한 주행 행동(Socially Acceptable Driving Behavior)은 자율주행 의사결정에 추가적인 요구사항을 부과한다. 차량은 교통 신호(Traffic Signal), 속도 제한(Speed Limit), 통행 우선권 규칙(Right-of-Way Rule), 횡단보도(Pedestrian Crossing) 및 차선 제한(Lane Restriction)을 준수해야 한다. 그러나 실제 주행에서는 모호한 상황과 비공식적인 상호작용에 대한 맥락적 해석(Contextual Interpretation)도 필요하다. 따라서 효과적인 행동 계획은 법규 준수(Legal Compliance), 안전성(Safety), 예측 가능성(Predictability) 및 협력(Cooperation) 사이의 균형을 유지해야 한다.

현대적인 행동 계획 아키텍처(Behavior Planning Architecture)는 구조화된 의사결정(Structured Decision-making)을 신경망(Neural Network), 트랜스포머(Transformer) 및 학습 기반 세계 모델(Learned World Model)과 점차 통합하고 있다. 하이브리드 접근법(Hybrid Approach)은 명시적인 안전 제약조건과 해석 가능한 의사결정 메커니즘(Interpretable Decision-making Mechanism)을 유지하면서 학습된 표현(Learned Representation)을 활용하여 복잡한 교통 상호작용을 해석할 수 있다. 지속적인 재계획(Continuous Replanning)은 새로운 관측 데이터로 인해 이전의 가정이나 예측 결과가 유효하지 않게 되었을 때 시스템이 선택된 행동을 수정할 수 있도록 한다.

산업적 배치(Industrial Deployment)를 위해서는 대표적인 주행 시나리오와 대응하기 어려운 주행 시나리오 전반에 걸쳐 행동 계획을 포괄적으로 검증해야 한다. 시뮬레이션(Simulation), 폐쇄형 시험장 시험(Closed-course Testing), 기록된 주행 데이터(Recorded Driving Data) 및 통제된 실제 환경 실험(Controlled Real-world Experiment)은 상호 보완적인 평가 방법을 제공한다. 성능 지표(Performance Indicator)에는 충돌 회피(Collision Avoidance), 규제 준수(Regulatory Compliance), 주행 기동 완료(Maneuver Completion), 의사결정 안정성(Decision Stability), 승객의 승차감 및 예상치 못한 환경 변화에 대한 적절한 대응 등이 포함된다.

궁극적으로 행동 계획(Behavior Planning)은 환경에 대한 이해와 물리적인 차량 움직임을 연결하는 전술적 지능(Tactical Intelligence)을 확립한다. 행동 계획의 효과는 정확한 인식(Accurate Perception), 신뢰성 높은 예측(Reliable Prediction), 불확실성 관리(Uncertainty Management), 연산 효율성(Computational Efficiency) 및 강건한 안전 공학(Robust Safety Engineering)에 달려 있다. 미래의 자율주행 시스템은 복잡한 교통 환경에서 신뢰성 높은 운영을 지원하기 위해 적응형 추론(Adaptive Reasoning), 상호작용 기반 예측(Interactive Prediction) 및 학습 기반 의사결정(Learning-based Decision-making)을 점차 통합하는 방향으로 발전할 것이다.

## 12.04 Motion Planning and Control

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

모션 계획(Motion Planning)과 제어(Control)는 전술적 주행 의사결정(Tactical Driving Decision)을 실행 가능한 물리적 차량 움직임으로 변환하는 자율주행(Autonomous Driving)의 핵심 구성요소이다. 행동 계획(Behavior Planning)이 어떤 주행 기동(Maneuver)을 수행해야 하는지를 결정한다면, 모션 계획은 해당 기동을 어떻게 안전하고 효율적으로 실행할 수 있는지를 계산한다. 이후 차량 제어(Vehicle Control)는 계획된 움직임을 조향(Steering), 가속(Acceleration) 및 제동(Braking) 명령으로 변환한다.

모션 계획은 내비게이션 목표(Navigation Objective), 환경 제약조건(Environmental Constraint) 및 차량의 성능을 충족하는 궤적(Trajectory)을 생성한다. 궤적은 시간에 따른 차량의 목표 위치(Position), 방향(Orientation), 속도(Velocity) 및 가속도(Acceleration)를 표현한다. 주로 공간적 경로를 결정하는 기하학적 경로 계획(Geometric Path Planning)과 달리, 궤적 계획(Trajectory Planning)은 시간적 정보(Temporal Information)를 통합하여 동적인 교통 상황 및 예측된 장애물과 차량의 움직임을 조율한다.

차량 운동학(Vehicle Kinematics)과 차량 동역학(Vehicle Dynamics)은 모션 계획 및 제어의 물리적 기반을 확립한다. 운동학 모델(Kinematic Model)은 힘을 명시적으로 고려하지 않고 차량의 위치, 방향, 속도 및 조향 기하학(Steering Geometry) 사이의 관계를 표현한다. 동역학 모델(Dynamic Model)은 차량 질량(Vehicle Mass), 관성(Inertia), 타이어 힘(Tire Force) 및 도로 마찰(Road Friction)을 추가적으로 고려한다. 적절한 모델의 선택은 운행 속도, 주행 기동의 복잡성 및 요구되는 제어 정확도(Control Accuracy)에 따라 달라진다.

환경 제약조건(Environmental Constraint)은 자율주행 차량이 운행할 수 있는 실행 가능 영역(Feasible Region)을 결정한다. 도로 경계(Road Boundary), 차선 구조(Lane Structure), 정적 장애물(Static Obstacle), 이동 차량, 보행자 및 교통 규제(Traffic Regulation)는 이용 가능한 궤적을 제한한다. 모션 계획기(Motion Planner)는 인식 결과(Perception Result), 위치 추정 결과(Localization Estimate) 및 예측된 객체 움직임을 통합하여 불확실성(Uncertainty)하에서도 적절한 안전 여유(Safety Margin)를 유지하면서 충돌 없는 모션 후보(Collision-free Motion Candidate)를 식별한다.

탐색 기반 모션 계획(Search-based Motion Planning)은 실행 가능한 경로를 식별하기 위해 주행 환경의 이산적 표현(Discrete Representation)을 탐색한다. A\\\* 알고리즘(A\\\* Algorithm), 하이브리드 A\\\*(Hybrid A\\\*) 및 상태 격자 계획(State Lattice Planning)과 같은 알고리즘은 차량의 상태 구성 후보(Candidate Vehicle Configuration)와 이에 관련된 전이 비용(Transition Cost)을 평가한다. 하이브리드 A\\\*는 연속적인 차량 상태(Continuous Vehicle State)와 운동학적 제약조건(Kinematic Constraint)을 통합하므로 주차(Parking), 저속 기동(Low-speed Maneuvering) 및 기하학적으로 제한된 환경에서의 내비게이션에 특히 유용하다.

샘플링 기반 모션 계획(Sampling-based Motion Planning)은 차량의 운영 공간(Operating Space) 내에서 가능한 상태 구성을 탐색하여 후보 궤적(Candidate Trajectory)을 생성한다. 급속 탐색 랜덤 트리(Rapidly-exploring Random Tree, RRT)와 그 확장 알고리즘은 가능한 모든 상태 구성을 전수 평가하지 않고도 복잡한 환경에서 실행 가능한 경로를 발견할 수 있다. 그러나 차량 동역학, 승객의 승차감(Passenger Comfort) 및 실시간 실행 요구사항(Real-time Execution Requirement)을 충족하기 위해서는 추가적인 최적화(Optimization)와 평활화(Smoothing)가 필요한 경우가 많다.

최적화 기반 모션 계획(Optimization-based Motion Planning)은 궤적 생성을 수학적 최적화 문제(Mathematical Optimization Problem)로 정식화한다. 목적함수(Objective Function)는 이동 효율성(Travel Efficiency), 장애물 이격거리(Obstacle Clearance), 궤적 평활성(Trajectory Smoothness), 에너지 소비(Energy Consumption) 및 승객의 승차감을 평가한다. 제약조건(Constraint)은 차량 동역학, 도로 경계, 액추에이터 한계(Actuator Limitation) 및 충돌 회피 요구사항(Collision Avoidance Requirement)을 표현한다. 수치 최적화 기법(Numerical Optimization Method)은 실행 가능한 운영 영역 내에서 상충하는 목표 사이의 균형을 유지하는 궤적을 식별한다.

다항식 및 스플라인 기반 궤적 생성(Polynomial and Spline-based Trajectory Generation)은 차량 움직임에 대한 연속적인 수학적 표현(Continuous Mathematical Representation)을 제공한다. 3차 스플라인(Cubic Spline), 5차 다항식(Quintic Polynomial) 및 베지어 곡선(Bézier Curve)은 위치, 속도, 가속도 및 곡률(Curvature) 특성이 제어된 부드러운 궤적을 생성할 수 있다. 이러한 표현 방식은 예측 가능하고 편안한 차량 움직임이 요구되는 차선 변경(Lane Changing), 고속도로 주행(Highway Driving) 및 구조화된 도로 환경(Structured Road Environment)에서 특히 유용하다.

속도 계획(Velocity Planning)은 선택된 공간적 경로(Spatial Path)를 따라 적절한 차량 속도를 결정한다. 속도 프로파일(Speed Profile)은 도로 곡률(Road Curvature), 교통 규제, 주변 차량의 움직임, 정지 거리(Stopping Distance) 및 이용 가능한 타이어와 도로 사이의 마찰력(Tire-road Friction)을 고려해야 한다. 가속도 제약조건(Acceleration Constraint)과 저크 제약조건(Jerk Constraint)은 급격한 차량 움직임을 방지하고 승객의 승차감을 향상시키는 데 도움을 준다. 횡방향 계획(Lateral Planning)과 종방향 계획(Longitudinal Planning)의 유기적인 조율은 복잡한 주행 기동의 일관된 실행을 지원한다.

차량 제어(Vehicle Control)는 목표 차량 상태(Desired Vehicle State)와 실제 측정된 차량 상태(Measured Vehicle State)를 지속적으로 비교함으로써 계획된 궤적을 실행한다. 횡방향 제어(Lateral Control)는 기준 궤적(Reference Trajectory)으로부터의 편차를 최소화하기 위해 조향을 조절하며, 종방향 제어(Longitudinal Control)는 목표 속도와 차간 거리(Following Distance)를 유지하기 위해 가속 및 제동을 조절한다. 피드백 메커니즘(Feedback Mechanism)은 외란(Disturbance), 모델링 부정확성(Modeling Inaccuracy), 액추에이터 지연(Actuator Delay) 및 변화하는 환경 조건을 보상한다.

고전적 제어 알고리즘(Classical Control Algorithm)은 연산 효율성(Computational Efficiency)과 해석 가능성(Interpretability)으로 인해 자율주행 시스템에 여전히 광범위하게 적용될 수 있다. 비례--적분--미분 제어기(Proportional--Integral--Derivative Controller, PID Controller)는 추종 오차(Tracking Error)를 조절하며, 순수 추종 제어기(Pure Pursuit Controller)와 스탠리 제어기(Stanley Controller)는 차량의 기하학적 구조와 궤적 편차(Trajectory Deviation)를 기반으로 조향 명령을 계산한다. 이러한 제어기의 효과는 적절한 매개변수 조정(Parameter Tuning), 운영 조건 및 기반 차량 모델의 정확도에 따라 달라진다.

모델 예측 제어(Model Predictive Control, MPC)는 수학적 차량 모델(Mathematical Vehicle Model)을 활용하여 유한한 계획 시간 범위(Finite Planning Horizon)에서 미래의 시스템 거동(System Behavior)을 예측한다. 각 제어 주기(Control Cycle)에서 최적화 알고리즘(Optimization Algorithm)은 물리적 및 운영적 제약조건을 준수하면서 추종 오차를 최소화하는 제어 명령을 계산한다. 계산된 제어 명령 중 현재 시점의 제어 행동(Control Action)만 적용한 후 갱신된 측정 데이터를 활용하여 최적화 과정을 반복함으로써 적응적이고 유기적으로 조율된 차량 제어를 구현한다.

학습 기반 모션 계획 및 제어(Learning-based Motion Planning and Control)는 신경망(Neural Network), 모방학습(Imitation Learning) 및 강화학습(Reinforcement Learning)을 활용하여 데이터와 환경적 상호작용(Environmental Interaction)으로부터 주행 능력을 습득한다. 학습된 모델(Learned Model)은 후보 궤적을 생성하고, 복잡한 차량 동역학을 추정하거나, 변화하는 조건에 맞게 제어 정책(Control Policy)을 적응시킬 수 있다. 그러나 이러한 기술을 안전 필수 시스템(Safety-critical System)에 통합하기 위해서는 엄격한 검증(Rigorous Validation), 불확실성 모니터링(Uncertainty Monitoring) 및 독립적인 안전 메커니즘(Independent Safety Mechanism)이 필요하다.

실시간 실행(Real-time Execution)을 위해서는 모션 계획 및 제어 알고리즘이 예측 가능한 연산 완료 기한(Computational Deadline) 내에서 작동해야 한다. 계획 시스템(Planning System)은 새로운 환경 관측 데이터가 확보됨에 따라 궤적을 반복적으로 갱신하며, 제어 시스템(Control System)은 일반적으로 안정적인 차량 거동을 유지하기 위해 더 높은 주파수(Frequency)에서 작동한다. 통신 지연시간(Communication Latency), 스케줄링 지연(Scheduling Delay), 센서 동기화(Sensor Synchronization) 및 액추에이터 응답시간(Actuator Response Time)은 전체 시스템 아키텍처(System Architecture)에 걸쳐 고려되어야 한다.

안전 지향 모션 계획(Safety-oriented Motion Planning)은 충돌 검사(Collision Checking), 비상 궤적 생성(Emergency Trajectory Generation), 제약조건 모니터링(Constraint Monitoring) 및 대체 대응 메커니즘(Fallback Mechanism)을 통합한다. 독립적인 안전 모니터(Independent Safety Monitor)는 계획된 궤적을 평가하고 안전하지 않은 조건이 검출되었을 때 적절한 개입(Intervention)을 시작할 수 있다. 산업적 검증(Industrial Validation)은 대표적인 주행 시나리오 전반에 걸쳐 궤적 추종 정확도(Trajectory Tracking Accuracy), 횡방향 편차(Lateral Deviation), 정지 성능(Stopping Performance), 가속도 한계(Acceleration Limit), 저크(Jerk), 연산 지연시간(Computational Latency) 및 강건성(Robustness)을 고려한다.

궁극적으로 모션 계획(Motion Planning)과 제어(Control)는 자율주행 지능(Autonomous Driving Intelligence)의 물리적 실행 계층(Physical Execution Layer)을 확립한다. 이러한 기술의 효과는 정확한 환경 표현(Environmental Representation), 신뢰성 높은 차량 모델(Vehicle Model), 효율적인 최적화 알고리즘(Optimization Algorithm) 및 강건한 피드백 메커니즘(Robust Feedback Mechanism)에 달려 있다. 미래의 자율주행 아키텍처(Autonomous Driving Architecture)는 신뢰성 높고 적응 가능한 차량 운행을 구현하기 위해 학습 기반 궤적 생성(Learning-based Trajectory Generation), 예측 제어(Predictive Control) 및 검증 가능한 안전 제약조건(Verifiable Safety Constraint)을 점차 통합하는 방향으로 발전할 것이다.

## 12.05 Safety Validation and Regulation

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

안전성(Safety), 검증(Validation) 및 규제(Regulation)는 실제 교통 환경에서 자율주행 시스템(Autonomous Driving System)을 배치하기 위한 기반을 확립한다. 기존의 소프트웨어 애플리케이션(Software Application)과 달리 자율주행 차량은 물리적 시스템과 인간의 안전에 직접적인 영향을 미친다. 따라서 자율주행 시스템의 개발에는 체계적인 위험 관리(Systematic Risk Management), 포괄적인 검증(Verification), 운영 유효성 검증(Operational Validation) 및 관련 자동차 표준과 규제 요구사항(Regulatory Requirement)의 준수가 필요하다.

기능 안전(Functional Safety)은 차량 내부의 전기 및 전자 시스템(Electrical and Electronic System)의 오작동으로 인해 발생하는 위험원(Hazard)을 다룬다. ISO 26262 표준은 자동차 개발 수명주기(Automotive Development Lifecycle) 전반에 걸쳐 위험원을 식별하고, 위험을 평가하며, 안전 요구사항(Safety Requirement)을 정의하고, 보호 메커니즘(Protective Mechanism)을 구현하기 위한 구조화된 프레임워크(Structured Framework)를 제공한다. 근본적인 목적은 체계적 고장(Systematic Failure)과 무작위 하드웨어 결함(Random Hardware Fault)으로 인해 발생하는 불합리한 위험(Unreasonable Risk)을 감소시키는 것이다.

위험원 분석 및 위험 평가(Hazard Analysis and Risk Assessment, HARA)는 잠재적으로 위험한 차량 거동(Vehicle Behavior)을 식별하고 관련 위험을 평가한다. 심각도(Severity), 노출도(Exposure) 및 제어 가능성(Controllability)은 안전 관련 요구사항에 적용되는 자동차 안전 무결성 수준(Automotive Safety Integrity Level, ASIL)을 ASIL A부터 ASIL D까지 결정한다. 이러한 분류는 요구되는 개발 엄격성(Development Rigor), 아키텍처 보호조치(Architectural Safeguard), 검증 활동(Verification Activity) 및 안전 관리 프로세스(Safety Management Process)의 기준을 제공한다.

ISO 21448에서 다루는 의도된 기능의 안전성(Safety of the Intended Functionality, SOTIF)은 기존의 시스템 고장이 아닌 기능적 불충분성(Functional Insufficiency)으로 인해 발생하는 위험원에 초점을 맞춘다. 자율주행 시스템은 설계된 방식에 따라 정상적으로 작동하면서도 익숙하지 않은 환경을 잘못 해석할 수 있다. 따라서 의도된 기능의 안전성은 인식 한계(Perception Limitation), 불충분한 의사결정 능력(Decision-making Capability), 유발 조건(Triggering Condition) 및 합리적으로 예측 가능한 오용(Reasonably Foreseeable Misuse)을 다룬다.

운행설계영역(Operational Design Domain, ODD)은 자동화된 주행 시스템이 작동하도록 의도된 조건을 확립한다. 지리적 영역(Geographical Region), 도로 특성(Road Characteristic), 기상 조건(Weather Condition), 조명, 교통 밀도(Traffic Density) 및 속도 범위(Speed Range)는 운영 경계(Operational Boundary)를 정의한다. 안전 메커니즘(Safety Mechanism)은 이러한 조건을 지속적으로 모니터링하고 차량이 검증된 운영 한계(Validated Operating Limit)에 접근하거나 이를 초과하는 경우 적절한 대응을 시작해야 한다.

이중화(Redundancy)와 결함 허용 아키텍처(Fault-tolerant Architecture)는 구성요소 고장(Component Failure)에 대한 시스템 복원력(System Resilience)을 향상시킨다. 독립적인 센싱 채널(Independent Sensing Channel), 이중화 컴퓨팅 플랫폼(Redundant Computing Platform), 대체 통신 경로(Alternative Communication Path) 및 예비 전원 공급장치(Backup Power Supply)는 개별 구성요소에 대한 의존성을 감소시킬 수 있다. 고장 후 작동 유지 아키텍처(Fail-operational Architecture)는 지정된 고장이 발생한 이후에도 필수적인 주행 기능을 유지하는 것을 목표로 하며, 대체 대응 메커니즘(Fallback Mechanism)은 더욱 안전한 운영 상태로의 전환을 지원한다.

검증(Verification)과 유효성 검증(Validation)은 자율주행 개발의 상호 보완적인 측면을 다룬다. 검증은 시스템 구성요소가 명시된 기술적 요구사항(Technical Requirement)을 충족하는지를 확인하는 반면, 유효성 검증은 통합된 시스템이 의도된 운영 목적(Intended Operational Purpose)을 달성하는지를 평가한다. 두 활동은 개발 수명주기(Development Lifecycle) 전반에 걸쳐 하드웨어(Hardware), 소프트웨어(Software), 인공지능 모델(Artificial Intelligence Model), 통신 네트워크(Communication Network) 및 전체 차량 거동을 포괄해야 한다.

시나리오 기반 유효성 검증(Scenario-based Validation)은 체계적으로 정의된 교통 및 환경 조건에서 자율주행 성능을 평가한다. 기능적 시나리오(Functional Scenario)는 일반적인 주행 상황을 설명하고, 논리적 시나리오(Logical Scenario)는 매개변수 범위(Parameter Range)를 지정하며, 구체적 시나리오(Concrete Scenario)는 실행 가능한 시험 조건(Test Condition)을 정의한다. 이러한 방법론(Methodology)은 위험한 상호작용(Hazardous Interaction), 환경적 변동(Environmental Variation), 희귀 사건(Rare Event) 및 운영 경계 조건(Operational Boundary Condition)에 대한 체계적인 탐색을 가능하게 한다.

시뮬레이션(Simulation)은 도로 이용자를 불필요한 물리적 위험에 노출하지 않으면서 자율주행 시스템을 평가할 수 있는 확장 가능한 환경(Scalable Environment)을 제공한다. 가상 환경(Virtual Environment)은 차량 동역학(Vehicle Dynamics), 센서 관측(Sensor Observation), 도로 구조, 기상 조건 및 교통 상호작용(Traffic Interaction)을 재현한다. 합성 시나리오 생성(Synthetic Scenario Generation)과 가속 시험(Accelerated Testing)은 유효성 검증 범위(Validation Coverage)를 확장하지만, 시뮬레이션 충실도(Simulation Fidelity)는 대표적인 실제 환경 측정 데이터(Real-world Measurement)를 기준으로 평가되어야 한다.

소프트웨어 인 더 루프(Software-in-the-Loop, SIL), 하드웨어 인 더 루프(Hardware-in-the-Loop, HIL) 및 차량 인 더 루프(Vehicle-in-the-Loop, VIL) 시험은 상호 보완적인 유효성 검증 환경(Validation Environment)을 제공한다. SIL은 시뮬레이션된 시스템 내에서 소프트웨어 거동(Software Behavior)을 평가하며, HIL은 실제 전자제어장치(Electronic Control Unit, ECU)와 통신 인터페이스(Communication Interface)를 통합한다. VIL은 실제 차량 거동과 통제된 가상 시나리오(Controlled Virtual Scenario)를 결합하여 시스템 타이밍(System Timing), 통합(Integration) 및 물리적 응답(Physical Response)에 대한 평가를 지원한다.

폐쇄형 시험장 시험(Closed-course Testing)과 통제된 공공도로 유효성 검증(Controlled Public-road Validation)은 물리적 운영 조건에서 자율주행 성능에 대한 필수적인 근거를 제공한다. 시험 프로그램(Test Program)은 인식 정확도(Perception Accuracy), 위치 추정 신뢰성(Localization Reliability), 주행 기동 실행(Maneuver Execution), 비상 제동(Emergency Braking) 및 대체 대응 행동(Fallback Behavior)을 평가한다. 안전 운전자(Safety Driver), 원격 감독(Remote Supervision), 운영 제한(Operational Restriction) 및 사고 보고 절차(Incident Reporting Procedure)는 적용되는 승인 요구사항(Authorization Requirement)에 따라 시험을 지원할 수 있다.

안전성 평가(Safety Evaluation)는 누적 주행 거리(Accumulated Driving Distance)와 평균 모델 정확도(Average Model Accuracy)를 넘어서는 성능 지표(Performance Indicator)를 요구한다. 충돌 빈도(Collision Frequency), 아차 사고(Near-miss Event), 최소 안전 여유(Minimum Safety Margin), 개입률(Intervention Rate) 및 위험 시나리오 검증 범위(Hazardous Scenario Coverage)는 상호 보완적인 근거를 제공한다. 전체 시스템 안전성을 평가할 때 통계적 분석(Statistical Analysis)은 운영 노출도(Operational Exposure), 시나리오 다양성(Scenario Diversity), 불확실성(Uncertainty) 및 이용 가능한 데이터셋(Dataset)의 한계를 고려해야 한다.

사이버보안(Cybersecurity)은 연결형 차량(Connected Vehicle)이 소프트웨어, 통신 네트워크 및 외부 정보 서비스(External Information Service)에 의존하기 때문에 자율주행 안전성의 필수적인 구성요소이다. ISO/SAE 21434는 자동차 사이버보안 공학(Automotive Cybersecurity Engineering)을 위한 프레임워크를 제공한다. 보안 통신(Secure Communication), 인증(Authentication), 소프트웨어 무결성 검증(Software Integrity Verification), 침입 탐지(Intrusion Detection) 및 통제된 소프트웨어 업데이트(Controlled Software Update)는 무단 개입(Unauthorized Interference)으로부터 안전 필수 차량 기능(Safety-critical Vehicle Function)을 보호하는 데 기여한다.

규제 프레임워크(Regulatory Framework)는 자동화된 주행 시스템의 개발, 시험, 승인 및 배치에 관한 법적 요구사항(Legal Requirement)을 확립한다. 유엔 유럽경제위원회(United Nations Economic Commission for Europe, UNECE)의 규정은 정의된 적용 범위 내에서 사이버보안, 소프트웨어 업데이트(Software Update) 및 자동 차선 유지 시스템(Automated Lane Keeping System, ALKS)과 같은 영역을 다룬다. 각국의 규제 당국(National Authority)은 운행 허가(Operating Permission), 운전자 책임(Driver Responsibility), 보험(Insurance), 법적 책임(Liability), 데이터 보호(Data Protection) 및 보고 의무(Reporting Obligation)에 관한 추가적인 요구사항을 확립한다.

안전성 입증 체계(Safety Case)는 자율주행 시스템이 정의된 운영 조건 내에서 수용 가능한 수준의 안전성(Acceptable Level of Safety)을 달성한다는 것을 입증하기 위한 구조화된 논증(Structured Argument)과 이를 뒷받침하는 근거(Supporting Evidence)를 제공한다. 이러한 체계는 위험원 분석(Hazard Analysis), 아키텍처 평가(Architectural Assessment), 검증 결과(Verification Result), 유효성 검증 근거(Validation Evidence) 및 운영 절차(Operational Procedure)를 통합한다. 지속적인 안전성 보증(Continuous Safety Assurance)은 모니터링과 통제된 업데이트(Controlled Update)를 통해 이러한 활동을 상업적 운영(Commercial Operation) 단계까지 확장한다.

궁극적으로 자율주행 안전성(Autonomous Driving Safety)은 공학 표준(Engineering Standard), 인공지능 유효성 검증(Artificial Intelligence Validation), 규제 준수(Regulatory Compliance) 및 운영 거버넌스(Operational Governance)의 유기적인 통합에 달려 있다. 어떠한 개별 시험(Test), 성능 지표(Performance Metric) 또는 인증(Certification)도 가능한 모든 주행 조건에서 포괄적인 안전성(Comprehensive Safety)을 확립할 수는 없다. 지속 가능한 배치(Sustainable Deployment)를 위해서는 지속적인 위험 평가(Continuous Risk Assessment), 투명한 책임성(Transparent Accountability), 수명주기 관리(Lifecycle Management) 및 근거 기반 개선(Evidence-based Improvement)이 필요하다.
