#### planify([options])

Creates a plan with the `given` options.

Available options:

- `reporter`: The reporter to be used which can be a string or a reporter object, defaults to `blocks`.
- `exit`: True to exit automatically after running, defaults to `false`. If the plan fails with an error that has `err.exitCode`, the program will exit with that code.


```js
const planify = require('planify');
const plan = planify({ exit: true, reporter: 'spec' });
```

### .step(label, [options], fn)

Adds a step with `label`, executing `fn` when it's time for the step to run.

The `fn` function will receive the plan `data` as the first argument which allows you to pass data to other steps.
As show above, `fn` may return a promise or use callbacks to do asynchronous stuff.

Available options:

- `fatal`: False to continue executing if this step fails, defaults to `true`.
- `mute`: True to mute stdout and stderr completely during the execution of this step independently of the reporter being used , defaults to `false`; stdout and stderr can be muted independently by passing an object, e.g.: `{ stdout: true, stderr: false }`.
- `slow`: Amount of time in ms to consider this step slow, defaults to `200`.


```js
const planify = require('planify');
const plan = planify();

plan.step('Some cool step', { fatal: false }, (data) => {
    throw new Error('This will fail but continue to the next step');
});
plan.step('Some cool step', { mute: true }, (data) => {
    console.log('This will not be logged');
});
plan.step('Some cool step', { slow: 500 }, (data, done) => {
    // Will be considered slow
    setTimeout(done, 600);
});
```

### .phase(label, fn)

Adds a phase with `label` to the plan, executing `fn` with a `phase` object to define the phase plan.

The `phase` object has the `step` and `phase` methods, allowing you to build a hierarchy of other phases and steps.


```js
const planify = require('planify');
const plan = planify();

plan.phase('Phase 1', (phase) => {
    phase.step('Inner step', () => {});
    phase.phase('Inner phase', () => {});
});
```

### .run([data])

Runs the plan.
Returns a promise that will be resolved when the plan succeeds or rejected if any of the steps failed.
You may pass a callback as the second argument instead.


```js
const planify = require('planify');
const plan = planify();

plan.step('Some cool step', (data) => {
    /* ... */
});

plan.run({ initial: 'data' })
.then(() => process.exit(0), () => process.exit(1));

// or you may use callback style
plan.run({ initial: 'data' }, (err) => {
    process.exit(err ? 1 : 0);
});
```

### .getReporter()

Returns the configured reporter.

### .getNode()

Returns the plan node, giving access to the plan tree. Use this at your own risk.