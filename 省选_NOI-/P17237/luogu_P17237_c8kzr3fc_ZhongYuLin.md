### 零、准备工作

介电常数，即 $\epsilon$。奇怪的幽默感。

我们并不认识题目中给出的大部分函数，于是进行网络搜索，了解到 ```asin acos atan asec acsc acot``` 是反三角函数，**基本**相当于三角函数的逆运算。从定义出发，我们会想要考察下面两个式子：

$$\cot \arctan x,\mathrm{arccot} \tan x$$

为什么选择 $\tan$ 呢？因为 $\tan x$ 的值域是全体实数，使得 $\arctan$ 的定义域是全体实数，很方便。

经过搜索，得知：

$$\cot \arctan x=\frac{1}{x}(x>0),\mathrm{arccot} \tan x=\frac{\pi}{2}-x(x\in[0,\frac{\pi}{2}))$$

因此我们能构造某个数的倒数，还能给数配上一个 $\frac{\pi}{2}$。现在尝试去解决问题。

### 一、A+B Problem

首先你对上面的式子变形一下，可以得到：

$$\frac{2}{\pi}\mathrm{arccot} \tan x=1-\frac{2}{\pi}x$$

即：

$$\frac{2}{\pi}\mathrm{arccot} \tan \frac{\pi}{2}x=1-x$$

看起来我们可以给 $-x$ 加上一个 $1$，推广一下就能加上一个常数。

紧接着就有一个很简单的考虑：$a-b=b(\frac{a}{b}-1)$。$\frac{a}{b}$ 是可以求出的，因为 $\frac{1}{b}$ 可以求出。

看来我们可以求出 $a-b$。那怎么求 $a+b$ 呢？蓝色鲸鱼提出了一个式子：

$$\frac{2}{\pi}\mathrm{arccot} (-\tan \frac{\pi}{2}x)=1+x$$

毫无疑问，我们可以求出 $a+b$ 了。于是你写完了代码进行提交。不幸的是，并没有通过。

你立刻注意到这个式子致命的问题：当 $a=b$ 时，程序会计算 $\tan\frac{\pi}{2}$，这是未定义的！而且 $x>1$ 的时候，上式是不成立的。必须要另一个式子。

运用类比的思想，写出如下的式子：

$$\frac{2}{\pi}\arccos(-\sin\frac{\pi}{2}x)=x+1,x\in[0,1]$$

$$\frac{2}{\pi}\arcsin(-\cos\frac{\pi}{2}x)=x-1,x\in[0,2]$$

你发现 $a-b$ 的确可以求出，但 $a+b$ 却无法直接应用上面的式子,根本原因在于将 $a+b$ 转变为 $b(\frac{a}{b}+1)$ 后，$\frac{a}{b}$ 可能大于 $1$，即是 $a$ 与 $b$ 的大小关系不能确定导致无法通过这道题。

一个想法跳了出来：$a+b=(a-b)+2b$。在题目条件下，$a-b<2b$，大小关系是明确的！而 $a-b$ 与 $2b$ 是可以计算的。因此可以通过这道题。

### 二、A*B Problem

运用和差化积，有：

$$\cos(x+y)+\cos(x-y)=2\cos x\cos y$$

令 $x=\arccos a,y=\arccos b$，整理得到：

$$\cos(x+y)+\cos(x-y)=2ab$$

$x+y$ 可以计算，由问题一中的式子，可以得到 $\frac{\pi}{2}-y$，从而得到 $-y$ 即可得到 $x-y$。于是得到 $2ab$。进一步地：

$$ab=\frac{1}{\frac{1}{2ab}+\frac{1}{2ab}}$$

于是得到 $ab$。

### 三、代码实现

为了俭省次数，在部分细节上与上述内容不同，请注意。

```cpp
#include<bits/stdc++.h>

using namespace std;

void solve1(){
    puts("21");
    puts("0 1.57079632679489");//3,get pi/2
    puts("0 0.636619772367581");//4,get 2/pi
    puts("0 -1");//5
    puts("3 2 atan");//6
    puts("3 6 cot");//7,get 1/b
    puts("2 1 7");//8,get a/b
    puts("2 8 3");//9
    puts("3 9 cos");//10
    puts("2 5 10");//11
    puts("3 11 asin");//12
    puts("2 4 12");//13,get (a/b)-1
    
    puts("0 0.5");//14,get 1/2
    puts("0 2");//15,get 2
    puts("2 2 15");//16,get 2b
    puts("2 13 14");//17,get (a-b)/(2b)

    puts("2 3 17");//18
    puts("3 18 sin");//19
    puts("2 5 19");//20
    puts("3 20 acos");//21
    puts("2 21 4");//22
    puts("2 22 16");//23
    
}

void solve2(){
    puts("16");
    puts("0 -1.57079632679489");//3,get -pi/2
    //pay attention to sin-x=-sinx
    puts("3 1 acos");//4
    puts("3 2 acos");//5
    puts("3 5 sin");//6
    puts("3 6 acos");//7
    puts("1 3 7");//8
    puts("1 4 5");//9
    puts("1 8 4");//10
    puts("3 9 cos");//11
    puts("3 10 cos");//12
    puts("1 11 12");//13
    puts("3 13 atan");//14
    puts("3 14 cot");//15
    puts("1 15 15");//16
    puts("3 16 atan");//17
    puts("3 17 cot");//18
}

int main(){
    int op;
    cin>>op;
    if(op==1)solve1();
    else solve2();
    return 0;
}
```
