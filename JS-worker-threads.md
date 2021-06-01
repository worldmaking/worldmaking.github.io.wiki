Why threads?
- Move heavy or slow or unpredictable processing to a parallel thread, so that it doesn't interrupt important things (e.g. VR rendering) in the main thread.
- Less expensive and less complex to share memory than when using `fork()` to a new process

# Node.js workers

- Docs: https://nodejs.org/api/worker_threads.html

- Data passed to worker is **copied**, not shared

```javascript

const { Worker } = require('worker_threads')

const worker = new Worker('./myworker.js', { name: "Graham" });
worker.on('message', msg => console.log(msg));
worker.on('error', err => console.error(msg));
worker.on('exit', code => {
	if (code !== 0) console.error(`Worker stopped with exit code ${code}`)
});
```

And myworker.js:

```javascript
const { workerData, parentPort } = require('worker_threads')
parentPort.postMessage({ msg: "hello "+workerData.name })
```