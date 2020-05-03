As kindly pointed out by https://github.com/sergachev/spi_mem_programmer, the Micron N25Qxxx.v has an issue when run using iverilog causing the DQ1 output to be stuck to 'X'.

See [https://github.com/steveicarus/iverilog/issues/131](https://github.com/steveicarus/iverilog/issues/131)