（1）```list.index(item): item not in list```

 - list中无此值

(2) ```'NoneType' object is not subscriptable```

 - 尝试对一个空值操作时会引发此错误

(3) ```unexpected token '<newline>'```

 - 通常是在def行尾部没有":"造成的

(4) ```global name 'xx' is not defineV```

 - 使用了未定义过的变量

(5) ```syntax error```

 - 语法错误，可能是由于输入了两个"."而引起的

(6) ```EOL while scanning single-quoted string```

 - 字符串没有用引号引起来

(7) ```unexpected token 'x'```

 - 符号错误，检查是否多余/缺失符号

(8) ```Non-ASCII character '\xxx' in file xxx```

 - 编码错误，请使用utf8编码