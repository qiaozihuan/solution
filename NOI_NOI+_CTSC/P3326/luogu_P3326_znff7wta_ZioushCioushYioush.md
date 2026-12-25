# 立体图 题解

比较考代码能力或思维能力的模拟题。

但阅读这篇题解不需要思维能力，只需要一点点代码能力。

**分类讨论**九条光线。我们发现只需要考虑其照到顶面、前面与右面的情况。

同时发现，模拟光线**能否从某个方块的部分射出**更加方便。

可以建出如下的坐标系。

![image1](https://cdn.luogu.com.cn/upload/image_hosting/ufp0xqx1.png)

设当前处理的是处于 $(i,j)$ 的 $height_{i,j}$ 个方块，只要满足 $\forall (x,y,h)\in P,\ 2\cdot height_{x,y}-height_{i,j}<h$，就说明光线能照到当前面。其中 $P$ 表示若无障碍物，光线能够通过的整点。

使用程序模拟时，可以反向判断。将上述不等式改为 $height_{x,y}-height_{i,j}\ge \Delta h$，或 $height_{x,y}\ge h$，此时将 `flag` 置为 `false`，退出循环即可。本程序代码混乱但有序。混乱体现在上述两个不等式混用，有序表现在混用却不混乱。

### 光线模拟

- 对于垂直光线，无需判断，直接将颜色加到顶面。

- 对于正向光线，
  - 处理顶面光照时，只需要处理光线能否找到 $cube_{i,j,k},k=height_{i,j}$ 这个方块的顶面。（以下使用 F 代替前，B 代替后，L 代替左，R 代替右，$h$ 代替 $\Delta h$）

    $P_{F1}=\{ (i+h,j,k+h)\ |\ (i+h)\in[1,n]\}$
    
    $P_{B1}=\{ (i-h,j,k+h)\ |\ (i-h)\in[1,n]\}$
    
    $P_{L1}=\{ (i,j-h,k+h)\ |\ (j-h)\in[1,m]\}$
    
    $P_{R1}=\{ (i,j+h,k+h)\ |\ (j+h)\in[1,m]\}$

  - 处理前面光照时，发现不只要处理最顶上的那一个方块。要处理这一溜方块。设当前处理 $cube_{i,j,k}$ 这个方块的前面，则

    $P_{F2}=\{ (i+1+h,j,k+h)\ |\ (i+1+h)\in[1,n]\}$

  - 处理右面光照的方法与前面光照相似。不赘述。

  下面不会给出 $P$ 的表达式。以下**起点**表示 $h=0$ 时光线的二维坐标。

- 对于斜向光线，
  - 斜向光线需要一定的空间想象力。但可以通过看样例得出结论。
  
  - 举个例子，想要处理从左后方照射到顶面的光线，就需要分情况讨论。根据样例 1，发现因 $cube_{1,1,2}$ 的遮挡将 $cube_{1,1,1}$ 的顶面**分成两部分**——**左下**面和**右上**面。于是要在处理当前位置光线能否射出的同时，还得处理两部分的光线能否射出。光线起点为：
    
	$S_{LB}\in\{(i,j-1),(i-1,j),(i-1,j-1)\},\Delta h=1$

  - 若是照射到前面的光线，我们举左前方光线的例子。可以发现若左上面不被照射到，那么右下面也不会被照射到。所以可以分**三步**进行，前两步检查整个面的光线能否射出，第三步检查右下面的光线能否射出。起点分别为 $(i+1,j-1),(i+2,j-1),(i+1,j-1)$。前两步 $h=k+1$，最后一步 $h=k$。
  
  - 其他光线类推。

同时要注意，因为要实现九条光线，实现的过程肯定会有大段的相似代码，复制粘贴时一定要修改。我就因为有一个地方没有改，调了好久 qwq。

### 颜色处理

```cpp
class int8{
public:
	using int8_t=signed char;
	int8_t val;
	int8(int val=0):val((int8_t)val){}
};
int8 CTB(char color){/*Char to Binary*/
	switch(color){
		case (Black): return 0b000;
		case (Blue):  return 0b001;
		case (Green): return 0b010;
		case (Cyan):  return 0b011;
		case (Red):   return 0b100;
		case (Pink):  return 0b101;
		case (Yellow):return 0b110;
		case (White): return 0b111;
		default:      return 0b000;
	}
}
char BTC(int8 binary){/*Binary to Char*/
	switch(binary.val){
		case (0b000): return Black;
		case (0b001): return Blue;
		case (0b010): return Green;
		case (0b011): return Cyan;
		case (0b100): return Red;
		case (0b101): return Pink;
		case (0b110): return Yellow;
		case (0b111): return White;
		default:      return Black;
	}
}
class Color{
	int8 binary;
public:
	explicit Color(int8 binary=0):binary(binary){}
	char Char(){return change::BTC(binary);}
	void operator+=(const Color &t){
		this->binary=this->binary.val|t.binary.val;
	}
};
```

我定义了两个类。`int8` 表示八位二进制整数，当然也是为了与 `char` 区分。`Color` 表示颜色。重载的 `+=` 运算符可以很方便的上色。

什么，你问我 `Black,Blue` 哪来的？当然是自定义的枚举类型。

```cpp
enum ColorEnum{
	Blue='B',
	Green='G',
	Red='R',
	Pink='P',
	Cyan='C',
	Yellow='Y',
	Black='K',
	White='W',
};
```

### 输出

首先建立答案数组和缓存数组。答案数组是整个输出的缓存，缓存数组是当前方块的缓存，通过一个刷新缓存的函数存到答案数组中。

其中答案数组的大小为 $(8m+4n)\times(\max(8height_{i,j}+4(n-i+1))),\ i\in[1,n],\ j\in[1,m]$。

我建立了 12 个存储小三角形的坐标的数组。每次上色时，遍历这些数组，在对应位置上色即可。

注意在更新答案时，应保持**从后到前，从左到右，从下到上**的顺序，这样可以直接使用缓存数组**覆盖**答案数组。

当然缓存数组中的空格是不能覆盖到答案数组的！

根据题意，要去除尾空格和末尾换行。可以从后往前遍历得到第一个非空格，将这个非空格的后一位置为 `\0` 再输出。对于末尾空行，当当前输出的行数等于答案数组行数时，就不输出换行。

我的代码大量使用面向对象的技术。写的比较长，也就 870 行，19KB 左右。

[完整代码](https://www.luogu.com.cn/paste/g8foj21e)
