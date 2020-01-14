# Threepio Project Roadmap

Threepio is a multi-language library for translating commands between PyTorch, TensorFlow, and TensorFlow.js.
This project consists of three main portions:

## Documentation Web Crawler

This is a [Scrapy]() web crawler which automates the generation of our [API json files](). It currently crawls the main documentation pages for [PyTorch](), [Tensorflow Python](), and [Tensorflow.js]().

## Automatic Translation Layer

This is the initial layer of our translation library. It will use the above [API json files]() to perform an automatic mapping between commands.

## Manual Translation Layer

If no automatic mapping can be acheived, this layer of the library will implement explicit implementions of APIs that don't yet exist in Tensorflow.js