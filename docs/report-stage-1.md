# КУРСОВОЙ ПРОЕКТ

по курсу «Автономная навигация беспилотных систем»

**Тема:** «Разработка и исследование алгоритмов локализации и картографирования
колёсного робота по моделируемым измерениям двумерного лидара и СШП-системы
позиционирования»

**Отчёт по этапу 1. Настройка окружения**

Выполнил: студент группы ________________

Проверил: ________________

2026 г.

---

## Реферат

Отчёт содержит одну главу, 4 таблицы, список из 10 источников и одно
приложение. Описана настройка окружения для курсового проекта: подсистема
WSL 2, дистрибутив Ubuntu 24.04, ROS 2 Jazzy, RViz2 и рабочее пространство из
шести пакетов. Приведены команды установки, структура пакетов, проверка
запуска узлов и обмена сообщениями, а также типичные проблемы и способы их
решения.

**Ключевые слова:** WSL 2, Ubuntu, ROS 2 Jazzy, RViz2, colcon, рабочее
пространство, TF, топики.

---

## Список сокращений и обозначений

| Сокращение | Расшифровка |
|---|---|
| ROS | Robot Operating System |
| WSL | Windows Subsystem for Linux |
| TF | преобразование между системами координат |
| CLI | интерфейс командной строки |

---

## Содержание

Реферат

Список сокращений и обозначений

Введение

1. Настройка окружения и структура проекта

Заключение

Список использованных источников

Приложение А. Команды и перечень скриншотов

---

## Введение

Первый этап курсового проекта посвящён подготовке инструментальной среды.
Задания последующих этапов — моделирование робота, локализация, картографирование
и SLAM — выполняются в ROS 2, поэтому от корректности установки зависят все
дальнейшие результаты. Неправильно настроенное окружение приводит к ошибкам,
которые легко принять за ошибки алгоритмов: не подключаются типы сообщений,
не находятся пакеты, RViz не открывает окно, сборка идёт часами.

**Цель этапа** — развернуть WSL 2, ROS 2 Jazzy, RViz и рабочее пространство
проекта, а затем проверить запуск узлов и обмен сообщениями.

Для достижения цели решались задачи: установка WSL 2 и Ubuntu 24.04; установка
ROS 2 Jazzy Desktop и инструментов сборки; создание рабочего пространства из
шести пакетов; настройка launch-файлов и проверка топиков, частот и
TF-преобразований.

**Результат этапа** — воспроизводимое окружение, в котором симуляция
запускается одной командой, а все базовые топики публикуются с ожидаемыми
частотами. Отчёт фиксирует последовательность установки и проверок, чтобы
проект можно было развернуть на другой машине.

## Глава 1. Настройка окружения и структура проекта

### 1.1. Выбор программной платформы

Работа выполнялась на персональном компьютере под управлением Windows 11. Поскольку
основным инструментом курса является ROS 2, а сам ROS 2 штатно работает в Linux,
использовалась подсистема WSL 2 с дистрибутивом Ubuntu 24.04 LTS. Такой выбор
объясняется несколькими причинами. Во-первых, WSL 2 предоставляет полноценное ядро
Linux и не требует второй операционной системы или виртуальной машины с ручной
настройкой. Во-вторых, Windows 11 поддерживает WSLg, поэтому графические приложения
Linux, в том числе RViz2, открываются в отдельном окне без установки стороннего
X-сервера. В-третьих, связка «Ubuntu 24.04 — ROS 2 Jazzy» является официально
поддерживаемой, тогда как ROS 2 Humble рассчитан на Ubuntu 22.04.

Версии программного обеспечения, использованные в работе, приведены в таблице 1.1.

**Таблица 1.1 — Программное окружение проекта**

| Компонент | Версия / параметр |
|---|---|
| Операционная система | Windows 11, WSL 2 |
| Дистрибутив Linux | Ubuntu 24.04 LTS |
| ROS 2 | Jazzy Jalisco |
| Язык программирования | Python 3.12 |
| Библиотеки | NumPy, PyYAML, Matplotlib |
| Сборка | colcon, пакеты `ament_python` и `ament_cmake` |
| Визуализация | RViz2 |
| Оболочка | bash |

Установка выполнялась по шагам, которые затем были оформлены в файле
`WSL_SETUP.md`, чтобы проект можно было развернуть на другой машине. В
PowerShell подсистема ставится командой `wsl --install -d Ubuntu-24.04`, после
перезагрузки проверяется версия:

```powershell
wsl -l -v
```

Команда должна показать `VERSION 2`. Если дистрибутив был установлен в режиме
WSL 1, он переводится командой `wsl --set-version Ubuntu-24.04 2`.

Внутри Ubuntu подключается репозиторий ROS 2 и устанавливается метапакет
`ros-jazzy-desktop`, который содержит RViz2 и основные библиотеки. Дополнительно
понадобились `ros-dev-tools` (сборщик colcon), `ros-jazzy-joint-state-publisher`
для статического показа модели и пакеты `python3-numpy`, `python3-yaml`,
`python3-matplotlib`. Проверка установки сводится к одной команде:

```bash
printenv ROS_DISTRO
```

Ожидаемый вывод — `jazzy`.

Отдельно стоит сказать о размещении файлов. Проект должен лежать в файловой
системе Linux, например в `~/navigator_ws`, а не в каталоге `/mnt/c/...`.
Причина в том, что обмен файлами между Windows и WSL 2 идёт через
сетевой протокол, и сборка проекта из `/mnt/c` занимает в несколько раз больше
времени. После переноса в домашний каталог сборка шести пакетов занимает
несколько секунд.

### 1.2. Структура рабочего пространства

Рабочее пространство организовано по ролевому принципу: описание робота,
моделирование, локализация, SLAM и сообщения разделены на самостоятельные
пакеты. Такое разделение позволяет переиспользовать описание робота с реальным
аппаратом, а модели датчиков заменить драйверами без изменения остальных узлов.
Состав пакетов приведён в таблице 1.2.

**Таблица 1.2 — Пакеты рабочего пространства**

| Пакет | Назначение | Этапы задания |
|---|---|---|
| `navigator_description` | URDF-модель робота «Навигатор-М», конфигурация RViz | 2 |
| `navigator_sim` | геометрия полигона, истинное движение, модели СШП и лидара, маркеры | 2–4 |
| `navigator_bringup` | launch-файлы, объединяющие узлы | 1–9 |
| `navigator_localization` | EKF-локализация по дальностям СШП | 5 |
| `navigator_slam` | сетка занятости, выделение ориентиров, EKF-SLAM | 6–8 |
| `navigator_interfaces` | сообщения ориентиров и карты ориентиров | 7–8 |

Пакеты `navigator_description` и `navigator_interfaces` собраны через
`ament_cmake`, остальные — через `ament_python`. Такая схема выбрана потому,
что описание робота и файлы сообщений не содержат Python-кода, а узлы написаны
на Python и не требуют компиляции.

Сборка выполняется стандартной командой:

```bash
cd ~/navigator_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
```

Ключ `--symlink-install` важен для разработки: он создаёт символические ссылки
на исходные файлы, поэтому изменения в Python-модулях и launch-файлах не требуют
повторной сборки. Ожидаемый результат — `Summary: 6 packages finished`.

Для удобства запуска написаны оболочки `run.sh`, `run_visualize.sh`,
`run_localization_metrics.sh`, `run_map_compare.sh` и `run_analysis.sh`. Они
подключают окружение ROS, при необходимости пересобирают проект и запускают
нужный launch-файл. Дистрибутив можно переопределить переменной `ROS_SETUP`,
например `ROS_SETUP=/opt/ros/humble/setup.bash ./run.sh`.

### 1.3. Запуск узлов и проверка обмена сообщениями

Основной сценарий запускается командой:

```bash
ros2 launch navigator_bringup simulation.launch.py use_rviz:=false
```

Аргумент `use_rviz:=false` отключает графическое окно и используется при
headless-прогонах, в том числе при снятии метрик. Без аргумента открывается
RViz2 с заранее подготовленной конфигурацией. В базовом режиме запускаются шесть
узлов: `robot_state_publisher`, `static_transform_publisher`, `motion_node`,
`polygon_markers`, `uwb_model_node` и `lidar_model_node`.

Проверка выполняется во втором терминале, в котором также подключены
`/opt/ros/jazzy/setup.bash` и `install/setup.bash`:

```bash
ros2 pkg list | grep navigator
ros2 node list
ros2 topic list
ros2 topic hz /scan_ideal
ros2 topic hz /uwb/noisy_ranges
ros2 topic echo --once /ground_truth/odom
ros2 run tf2_ros tf2_echo map base_footprint
```

Первая команда должна вывести шесть пакетов, вторая — шесть узлов, третья —
топики из таблицы 1.3. Частоты лидара и СШП составляют около 10 Гц, поза
публикуется с частотой 20 Гц, а TF-цепочка `map → odom → base_footprint`
непрерывно обновляется.

**Таблица 1.3 — Основные топики базовой симуляции**

| Топик | Тип сообщения | Содержимое |
|---|---|---|
| `/ground_truth/odom` | `nav_msgs/Odometry` | истинная поза, курс и скорости |
| `/ground_truth/path` | `nav_msgs/Path` | накопленная истинная траектория |
| `/cmd_vel` | `geometry_msgs/Twist` | заданные линейная и угловая скорости |
| `/joint_states` | `sensor_msgs/JointState` | углы поворота колёс |
| `/scan_ideal`, `/scan_noisy` | `sensor_msgs/LaserScan` | идеальный и зашумлённый сканы лидара |
| `/uwb/ideal_ranges`, `/uwb/noisy_ranges` | `std_msgs/Float32MultiArray` | дальности до якорей A1–A4 |
| `/polygon_markers` | `visualization_msgs/MarkerArray` | стены, препятствия, якоря и ориентиры |
| `/tf`, `/tf_static` | `tf2_msgs/TFMessage` | преобразования координат |

Отдельно проверялась согласованность систем координат. Кадр `map` является
неподвижным, `odom` совпадает с ним в данной модели, а `base_footprint` — это
проекция корпуса на плоскость пола. Такая цепочка удобна тем, что положение
робота в плоскости задаётся одной парой координат и углом курса, а высоты
звеньев отвечают только за визуализацию.

### 1.4. Возникшие проблемы и их решение

В процессе настройки встретилось несколько типичных ошибок, которые были
зафиксированы в документации, чтобы не повторять их при следующем запуске.
Основные случаи собраны в таблице 1.4.

**Таблица 1.4 — Проблемы при настройке и способы их решения**

| Симптом | Причина | Решение |
|---|---|---|
| `ros2: command not found` | не подключено окружение ROS | выполнить `source /opt/ros/jazzy/setup.bash` |
| `Package 'navigator_bringup' not found` | не подключено рабочее пространство | выполнить `source install/setup.bash` |
| сборка идёт очень долго | проект лежит в `/mnt/c` | перенести в `~/navigator_ws` |
| `message type ... is invalid` | в терминале не видны типы `navigator_interfaces` | подключить `install/setup.bash` |
| RViz не открывается | Windows 10 без WSLg | использовать `use_rviz:=false` или настроить `DISPLAY` |
| `joint_state_publisher` не найден | не установлен отдельный пакет | `sudo apt install ros-jazzy-joint-state-publisher` |

Кроме того, на этапе отладки выяснилось, что имя секции в YAML-файле параметров
должно совпадать с именем узла, заданным в launch-файле. Если имена не совпадают,
ROS 2 не сообщает об ошибке, а просто оставляет значения по умолчанию. Поэтому
`navigator_sim/config/sensors.yaml` содержит две секции — `uwb_model_node` и
`lidar_model_node`, — и обе передаются соответствующему узлу.

### Выводы по главе 1

В результате выполнения первого этапа было развёрнуто рабочее окружение
Windows 11 + WSL 2 + Ubuntu 24.04 + ROS 2 Jazzy, собрано рабочее пространство из
шести пакетов и проверен обмен сообщениями между узлами. Все базовые топики
публикуются с ожидаемыми частотами, TF-цепочка `map → odom → base_footprint`
работает, а RViz2 открывается через WSLg. Подготовленная конфигурация позволяет
запускать симуляцию одной командой и воспроизводить её на другой машине.

## Заключение

В рамках первого этапа курсового проекта было выполнено развёртывание
инструментальной среды и проверена её работоспособность.

Установлена подсистема WSL 2 с дистрибутивом Ubuntu 24.04 LTS. Проверка
`wsl -l -v` подтвердила вторую версию подсистемы. В Ubuntu подключён
официальный репозиторий ROS 2 и установлен метапакет `ros-jazzy-desktop`,
включающий RViz2, а также `ros-dev-tools` и `ros-jazzy-joint-state-publisher`.
Переменная `ROS_DISTRO` принимает значение `jazzy`, что подтверждает
корректность установки.

Создано рабочее пространство `~/navigator_ws` с шестью пакетами:
`navigator_description`, `navigator_sim`, `navigator_bringup`,
`navigator_localization`, `navigator_slam` и `navigator_interfaces`. Сборка
командой `colcon build --symlink-install` завершается сообщением
`Summary: 6 packages finished`. Пакеты разделены по ролям, поэтому описание
робота можно переиспользовать с реальным аппаратом, а модели датчиков —
заменить драйверами.

Проверен запуск базовой симуляции. В режиме без графики поднимаются шесть
узлов: `robot_state_publisher`, `static_transform_publisher`, `motion_node`,
`polygon_markers`, `uwb_model_node` и `lidar_model_node`. Топики
`/ground_truth/odom`, `/ground_truth/path`, `/cmd_vel`, `/joint_states`,
`/scan_ideal`, `/scan_noisy`, `/uwb/ideal_ranges`, `/uwb/noisy_ranges` и
`/polygon_markers` публикуются с ожидаемыми частотами: лидар и СШП — около
10 Гц, поза — 20 Гц. TF-цепочка `map → odom → base_footprint` обновляется,
и `tf2_echo` показывает движение робота по квадрату.

В процессе настройки были выявлены типичные проблемы: отсутствие подключённого
окружения ROS, работа проекта в `/mnt/c`, отсутствие
`joint_state_publisher`, несовпадение имён секций YAML с именами узлов. Для
каждой проблемы зафиксировано решение, а основные случаи собраны в таблице 1.4
и в файле `WSL_SETUP.md`. Отдельно отмечено, что типы сообщений
`navigator_interfaces` видны только после подключения `install/setup.bash` —
без этого `ros2 topic echo` выдаёт ошибку «message type is invalid».

Таким образом, цель первого этапа достигнута: окружение развёрнуто, рабочее
пространство собрано, запуск узлов и обмен сообщениями проверены. Созданная
среда позволяет перейти к этапу 2 — разработке модели робота и карты полигона.

## Список использованных источников

1. Thrun S., Burgard W., Fox D. Probabilistic Robotics. — Cambridge, MA : MIT
   Press, 2005. — 647 p.
2. Siegwart R., Nourbakhsh I. R., Scaramuzza D. Introduction to Autonomous
   Mobile Robots. — 2nd ed. — Cambridge, MA : MIT Press, 2011. — 472 p.
3. Kalman R. E. A New Approach to Linear Filtering and Prediction Problems //
   Journal of Basic Engineering. — 1960. — Vol. 82, No. 1. — P. 35–45.
4. Montemerlo M., Thrun S., Koller D., Wegbreit B. FastSLAM: A Factored Solution
   to the Simultaneous Localization and Mapping Problem // Proceedings of the
   AAAI National Conference on Artificial Intelligence. — 2002. — P. 593–598.
5. Grisetti G., Stachniss C., Burgard W. Improved Techniques for Grid Mapping
   with Rao-Blackwellized Particle Filters // IEEE Transactions on Robotics. —
   2007. — Vol. 23, No. 1. — P. 34–46.
6. Moravec H., Elfes A. High Resolution Maps from Wide Angle Sonar //
   Proceedings of the IEEE International Conference on Robotics and Automation. —
   1985. — P. 116–121.
7. IEEE Standard for Information Technology — Telecommunications and Information
   Exchange Between Systems — Local and Metropolitan Area Networks — Specific
   Requirements. Part 15.4: Wireless Medium Access Control (MAC) and Physical
   Layer (PHY) Specifications for Low-Rate Wireless Personal Area Networks
   (WPANs). — IEEE Std 802.15.4a-2007. — 2007.
8. ROS 2 Documentation: Jazzy Jalisco [Электронный ресурс]. — URL:
   https://docs.ros.org/en/jazzy/ (дата обращения: 10.11.2026).
9. Windows Subsystem for Linux Documentation [Электронный ресурс]. — URL:
   https://learn.microsoft.com/windows/wsl/ (дата обращения: 10.11.2026).
10. Проектная документация `navigator_ws`: `README.md`,
    `docs/assignment-implementation.md`, `WSL_SETUP.md`,
    `docs/stages7-9-contract.md`. — 2026.

## Приложение А. Команды и перечень скриншотов

### А.1. Установка

```powershell
wsl --install -d Ubuntu-24.04
wsl -l -v
```

```bash
sudo apt update
sudo apt install -y ros-jazzy-desktop ros-dev-tools \
  ros-jazzy-joint-state-publisher
sudo apt install -y python3-numpy python3-yaml python3-matplotlib

echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc
source ~/.bashrc
printenv ROS_DISTRO
```

### А.2. Сборка и запуск

```bash
cd ~/navigator_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash

ros2 launch navigator_bringup simulation.launch.py use_rviz:=false
```

### А.3. Проверка

```bash
ros2 pkg list | grep navigator
ros2 node list
ros2 topic list
ros2 topic hz /scan_ideal
ros2 topic hz /uwb/noisy_ranges
ros2 topic echo --once /ground_truth/odom
ros2 run tf2_ros tf2_echo map base_footprint
```

### А.4. Перечень скриншотов для отчёта

1. PowerShell с результатом `wsl -l -v` — должна быть видна строка
   `VERSION 2`.
2. Терминал Ubuntu с `printenv ROS_DISTRO` — вывод `jazzy`.
3. Терминал со сборкой `colcon build --symlink-install` — строка
   `Summary: 6 packages finished`.
4. Терминал с `ros2 pkg list | grep navigator` — шесть пакетов.
5. Терминал с `ros2 node list` при запущенной симуляции — шесть узлов.
6. Терминал с `ros2 topic list` — перечень топиков.
7. Терминал с `ros2 topic hz /scan_ideal` и `/uwb/noisy_ranges` — около 10 Гц.
8. Терминал с `ros2 run tf2_ros tf2_echo map base_footprint` — движущаяся поза.
9. Окно RViz2 после запуска `simulation.launch.py` — модель робота, полигон,
   траектория и сканы.
10. Терминал с `colcon test-result --verbose` — тесты без ошибок.
