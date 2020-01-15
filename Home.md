# Threepio Project Roadmap

Threepio is a multi-language library for translating commands between PyTorch, TensorFlow, and TensorFlow.js.
This project consists of three main portions:

## Documentation Web Crawler

This is a [Scrapy](https://scrapy.org/) web crawler which automates the generation of our [API json files](https://github.com/OpenMined/threepio/tree/master/docs-crawler/docs/output). It currently crawls the main documentation pages for [PyTorch](https://pytorch.org/), [Tensorflow Python](https://www.tensorflow.org/overview), and [Tensorflow.js](https://www.tensorflow.org/js).

## Automatic Translation Layer

This is the initial layer of our translation library. It will use the above [API json files](https://github.com/OpenMined/threepio/tree/master/docs-crawler/docs/output) to perform an automatic mapping between commands.

## Manual Translation Layer

If no automatic mapping can be achieved, this layer of the library will implement explicit implementations of APIs that don't yet exist in Tensorflow.js