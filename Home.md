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

Везде кидаются исключения; добавлены тесты на изменения.

## Запустить встроенные автотесты:

1) перейти в директорию ./roscpp_core/rostime
2) source /opt/ros/kinetic/setup.bash
3) cmake CMakeLists.txt
4) make run_tests_rostime_gtest_rostime-test_time (запустит тесты из test/time.cpp)
5) make run_tests_rostime_gtest_rostime-test_duration (запустит тесты из test/duration.cpp)

Результатом станет [PASSED], если тесты успешно пройдены. ([FAILED] - если тесты не успешны. Но такого не должно быть.)

## Использовать изменения:

1. Устанавливаем ROS, создаем workspace ([http://wiki.ros.org/kinetic/Installation/Source](http://wiki.ros.org/kinetic/Installation/Source) )

2. Заменим исходное ядро на наше: в папке, где создали catkin Workspace, заменим содержимое директории src/roscpp_core на то, что в этом репозитории.

3. Пересобрать всё: 
$ ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release

(Можно не собирать всё два раза. Перед тем, как собрать проект в первый раз (если делать так, как сказано по ссылке, то перед п. 2.1.3), можно заменить папку и собрать)
