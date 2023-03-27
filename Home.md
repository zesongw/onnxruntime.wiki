---
title: WebNN
description: Instructions to execute ONNX Runtime with the WebNN execution provider
parent: Execution Providers
nav_order: 10
---
{::options toc_levels="2" /}

# WebNN Execution Provider

Accelerate ONNX models on Web with ONNX Runtime and the WebNN execution provider. [(WebNN)](https://github.com/webmachinelearning/webnn-native) is a highly optimized library of floating-point neural network inference operators for Web platforms.

## Contents
{: .no_toc }

* TOC placeholder
{:toc}

## Requirements
Download [Chrome Canary Build](https://www.google.com/chrome/canary/) for Windows or [Chrome Dev channel](https://www.google.com/chrome/dev/?platform=linux&extra=devchannel) for Linux and enable `Experimental Web Platform features` in `chrome://flags`. It requires relaunch Chome afterwards.

## Build

Please see the [Build page](../build/web.md) for instructions on building a package.
The WebNN EP can be included by adding `--use_webnn`

WebNN does not support minimal build for now.

## Test

Under `js/web` edit `karma.config.js`: 
1. change `hostname` to `'localhost'` 
2. add `'--enable-experimental-web-platform-features '` as flag in Chrome

Set the browser with [karma config browser](http://karma-runner.github.io/6.4/config/browsers.html)
```bash
npm run test -- suite1 -b webnn --wasm-enable-proxy true --wasm-enable-simd false --wasm-number-threads 1
```
## Usage

The WebNN EP can be used via the JS API

The WebNN EP must be explicitly registered when creating the inference session. For example:

```JavaScript
session_webnn = await ort.InferenceSession.create(model_path, {
                executionProviders: [{ name: "webnn", deviceType: 1, powerPreference: 1 }],
                logSeverityLevel: 0,
                });
```

### Available Options
1. "deviceType": webnn execute hardware, options: 0 - auto, 1 - gpu, 2 - cpu.
2. "powerPreference": power option for webnn backend, options: 0 - auto, 1 - high-performance, 2 - low-power.



## Supported ops
Following ops are supported by the WebNN Execution Provider,

|Operator|Note|
|--------|------|
|ai.onnx:Add|Only opset7+ is supported|
|ai.onnx:AveragePool|Only 2D Pool is supported.|
|ai.onnx:BatchNormalization|Only opset 7+ is supported|
|ai.onnx:Clip||
|ai.onnx:Concat||
|ai.onnx:Conv|Only 2D Conv is supported.<br/>Weights and bias should be constant.|
|ai.onnx:Gemm|shape of C cannot exceed 1d.|
|ai.onnx:GlobalAveragePool|Only 2D Pool is supported.|
|ai.onnx:GlobalMaxPool|Only 2D Pool is supported.|
|ai.onnx:GRU|Only opset 7+ is supported|
|ai.onnx:LeakyRelu|Only opset 6+ is supported|
|ai.onnx:MatMul||
|ai.onnx:MaxPool|Only 2D Pool is supported.|
|ai.onnx:Relu|Only opset 6+ is supported|
|ai.onnx:Reshape|Only opset 5+ is supported|
|ai.onnx:Resize|Only 2D Resize and opset 11+ is supported.|
|ai.onnx:Sigmoid|Only opset 6+ is supported|
|ai.onnx:Tanh|Only opset 6+ is supported|
|ai.onnx:Transpose||
