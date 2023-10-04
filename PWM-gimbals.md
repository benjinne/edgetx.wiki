PWM check requires 2 gimbals or remove check to allow one PWM gimbal

```
  // if (_pwm_interrupt_count < 32) {
  //   sticks_pwm_deinit(timer);
  //   return false;
  // }
```