
If you need to check the operating system before executing some code.
You could use the `$env` property to obtain details of the operating system.

- `{{#if $env.device.os.name === 'ios'}}`: Evals to `true` if the operating system is *iOS*.
- `{{#if $env.device.os.name === 'android'}}`: Evals to `true` if the operating system is *Android*.