## Для чего предназначается эта библиотека:
Быстрая разработка программного обеспечения для любых микроконтроллеров на основе интерфейсов и готовых отлаженных логических блоков.

## Для чего НЕ предназначается эта библиотека:
Реализация работы с регистрами и периферией конкретных микроконтроллеров.

Для этой задачи есть HAL от производителей микроконтроллеров, CMSIS и т.д.

## Простой пример:
Библиотека предоставляет более высокий уровень абстракций над периферией микроконтроллера с помощью интерфейсов.
Конкретная реализация интерфейса остаётся за пользователем библиотеки, готовые примеры есть в разделе McuSpecific.

Пример реализации интерфейса ввода-вывода [`m::ifc::mcu::IPin`](https://github.com/MaxMelekesov/m/blob/main/Interfaces/Mcu/IPin.hpp) для STM32:

```C++
class Pin_F4 final : public m::ifc::mcu::IPin {
 public:
  Pin_F4(...){
      // Init peripheral
  }
  ~Pin_F4(){
      // Deinit peripheral
  }

  void write(bool state) override {
    if (state){
       HAL_GPIO_WritePin(port_, static_cast<uint32_t>(pin_num_), GPIO_PIN_SET);
    } else {
      HAL_GPIO_WritePin(port_, static_cast<uint32_t>(pin_num_), GPIO_PIN_RESET);
    }
  }

  bool read() const override {
    return HAL_GPIO_ReadPin(port_, static_cast<uint32_t>(pin_num_));
  }

  void toggle() override {
    HAL_GPIO_TogglePin(port_, static_cast<uint32_t>(pin_num_));
  }

 private:
  ...
};
```
В данном примере реализуются три основные функции для простых портов ввода-вывода `write()`,`read()`, `toggle()`.
Инициализация периферии реализуется в конструкторе класса с помощью любого удобного способа, будь то  HAL, CMSIS или прямая запись в регистры.

Такой подход позволяет отделить реализацию работы с аппаратной частью конкретного микроконтроллера от остальной логики и работать в дальнейшем уже только со ссылкой на интерфейс:
```C++
class Relay {
 public:
  Relay(m::ifc::mcu::IPin& pin) : pin_(pin) {}

  bool someLogic() {
    pin_.toggle();
    return pin_.read()
  }

 private:
  m::ifc::mcu::IPin& pin_;
};

Pin_F4 pa_0{...};
Relay relay{pa_0};

auto value = relay.someLogic();
```

При этом если меняется аппаратная платформа или даже архитектура микроконтроллера, то логика класса Relay остаётся не изменной, а портируется только реализация класса `Pin_F4` под конкретную платформу, ведь функции `write()`,`read()`, `toggle()` можно реализовать на любом микроконтроллере.
