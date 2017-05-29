### Проект: "[Ros time sliently casts float times after 2038 to invalid secs/nsecs values](https://github.com/ros/ros_comm/issues/425)".

**Постановка задачи**: найти все баги в классах Time и Duration, связанные с неправильным кастованием времени из одного типа в другой; сделать генерацию исключений при неправильных параметрах; написать тесты на исправления.

**Описание готового решения**: исправлены 7 багов: 
* в классе Time в функции fromSec(double t)
* в классе Time в функции operator-(const T &rhs)
* в классе Duration в функции fromSec(double d)
* в классе Duration в функции fromNSec(int64_t t)
* в классе Duration в функции operator+(const T &rhs)
* в классе Duration в функции operator-(const T &rhs)
* в классе Duration в функции operator-()

Везде кидаются исключения; тесты тоже есть.

Сборка:

1. Устанавливаем ROS ([http://wiki.ros.org/kinetic/Installation/Source](http://wiki.ros.org/kinetic/Installation/Source) )

2. Заменим исходное ядро на наше: в папке, где создали catkin Workspace, заменим содержимое директории src/roscpp_core на то, что в этом репозитории.

3. 
