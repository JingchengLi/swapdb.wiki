以下命令是swapdb专有的命令，用于验证swapdb的功能或测试目的。

    storetossdb <key>

该命令用于将某个key从redis手动转存到ssdb。
***

    dumpfromssdb <key>

`该命令用于将某个key从ssdb加载到redis。`
***

    locatekey <key>

`该命令用于查看某个key是在redis还是ssdb中。`
***

    setlfu <key> <lfu_counter>

`该命令用于修改某个key的lfu热度值，热度值为[0-255]的整数。`
***

    listloadingkeys

`该命令用于查看当前正在加载/转存哪些key。`
***
