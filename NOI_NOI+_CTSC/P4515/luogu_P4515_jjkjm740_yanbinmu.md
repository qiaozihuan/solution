# P4515 [COCI2009-2010#6] XOR题解
upd 24.10.21 订正一处错误。
## 题目

坐标系下有若干个等腰直角三角形，且每个等腰直角三角形的直角顶点都在左下方，两腰与坐标轴平行。被奇数个三角形覆盖的面积部分为灰色，被偶数个三角形覆盖的面积部分为白色，如下图所示：

![img](https://cdn.luogu.com.cn/upload/pic/18669.png)

已知 $N$ 个等腰直角三角形的顶点坐标及腰长，求灰色部分面积。

$N<10$，等腰直角三角形的横纵坐标及腰长 $\leq 10^6$。

## 分析

**下文中的三角形均为等腰三角形**。

对于两个三角形来说，其总面积为两个三角形的面积减去两倍的相交部分的面积。

减去两倍则是因为相交后就变成了白色了，所以我们不要，计算了两遍自然减去两遍。

一个三角形由三条直线围成，如：

![image-20240821192118860](https://cdn.luogu.com.cn/upload/image_hosting/m5v0xr1k.png)

设 $X,Y,R$，令：

$x=X$

$y=Y$

若 $R$ 则是等腰三角形的腰，

则那条斜线则可以表示为 $x+y=X+Y+R$：

![无标题](https://cdn.luogu.com.cn/upload/image_hosting/hbvkhzbw.png)

那我们就可以用一组 $(X, Y, R)$ 来表示一个三角形。

若有两个三角形 $(x_1, y_1, r_1)$ 和 $(x_2, y_2, R_2)$，那他们相交的部分是什么呢？

首先竖着的边一定是靠右的，而横着的则是靠上的，相应的，斜边也是靠左下的。

所以相交得到的三角形的横竖两条边就是 $(\max(x_1, x_2), \max(y_1, y_2))$。

那斜边呢？显然是 $\min(x_1+y_2+r_1, x_2+y_2+r_2)$。

![image-20240821194319648](https://cdn.luogu.com.cn/upload/image_hosting/naq2mnd3.png)

又因为斜边是 $x+y=X+Y+R$，
所以新三角形的 $R=\min(x_1+y_2+r_1, x_2+y_2+r_2) - \max(x_1, x_2) - \max(y_1, y_2)$。

那么我们就得出了两个三角形相交得出的三角形。

而面积也就很好算了：
$$
S=\frac{R^2}{2}
$$
那如果没有交点，自然得到的 $R\leq0$，特判一下就好了。

下面我们要去解决 $n$ 个三角形的总面积，请出容斥原理：

普通的对于集合而言是这样的：

$|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|B\cap C|-|C\cap A|+|A\cap B\cap C|$

![容斥原理 - venn 图示例](https://oi-wiki.org/math/combinatorics/images/incexcp.png)

但是我们的并操作并不一样，所以要变一下，如果 $A, B, C$ 分别表示三个三角形，$|A|$ 为其面积：

$|A \cup B \cup C| = |A| + |B| + |C| - 2|A \cap B| - 2|A\cap C| - 2|B \cap C| + 4|A \cap B \cap C|$

因为 $|A \cap B \cap C|$ 这部分加了三遍又减了六遍，我们最终要留下一遍，所以加的是四遍。

同理：
$$
|A \cup B \cup C \cup D| = \\
|A| + |B| + |C| + |D|\\
- 2|A \cap B| - 2|A\cap C| - 2|A \cap D| - 2|B \cap C| - 2|B \cap D| - 2|C \cap D|\\
+ 4|A \cap B \cap C|+ 4|A \cap B \cap D| + 4|A \cap C \cap D| + 4|B \cap C \cap D|\\
- 8|A \cap B \cap C \cap D|
$$
那么我们总结规律：
$$
\begin{split} \left|\bigcup_{i=1}^{n}S_i\right|=
&\sum_{i}|S_i|-2\sum_{i<j}|S_i\cap S_j|
+4\sum_{i<j<k}|S_i\cap S_j\cap S_k|-\cdots\\
&+(-2)^{m-1}\sum_{a_i<a_{i+1} }\left|\bigcap_{i=1}^{m}S_{a_i}\right|+\cdots
+(-2)^{n-1}|S_1\cap\cdots\cap S_n| \end{split}
$$
简单来说就是乘上 $-2$ 的 去参与交的那部分的三角形数减一，比如两个数的交集就、乘上 $(-2)^{(2-1)}=-2$。


## Code

那我们通过二进制位去枚举参与计算的三角形，然后去 $\Theta(N)$ 枚举就好。

然后我们为了方便，在计算面积时先不除二，到最后再去除。

算法复杂度：$\Theta(n2^n)$。

```C++
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

struct tri{
    int x, y, r;
}a[15], tmp;

ll size(tri t){
    return 1ll * t.r * t.r;
}
tri merge(tri a, tri b){
    tri t;
    t.x = max(a.x, b.x);
    t.y = max(a.y, b.y);
    t.r = min(a.x + a.y + a.r, b.x + b.y + b.r) - t.x - t.y;
    if(t.r <= 0) return (tri){0, 0, 0};
    //如果这里没有相交的地方，那已有也不会有了，直接一个 （0，0，0）
    return t;
}
int main(){
    int n;
    scanf("%d", &n);
    for(int i = 1;i <= n;i ++ ){
        scanf("%d %d %d", &a[i].x, &a[i].y, &a[i].r);
    }
    ll ans = 0;
    for(int t = 1;t < (1 << n);t ++ ){//枚举三角形组合
        int cnt = 0;
        for(int i = 1;i <= n;i ++ ){//计算总面积
            if(t & (1 << (i - 1))){
                if(cnt == 0) tmp = a[i];//如果是第一次，直接赋值
                else tmp = merge(tmp, a[i]);//计算并集
                cnt ++ ;//记录有几个三角形
            }
        }
        ll siz = size(tmp);
        cnt -- ;
        siz <<= cnt;//乘上2
        if(cnt & 1) siz = -siz;//如果(cnt-1)是奇数，那么-2的幂次是负的
        ans += siz;//累加面积
    }
    printf("%lld.%lld", ans >> 1, (ans & 1) * 5);//如果乘二后二进制位最后一位是一那就是有0.5
    return 0;
}

```
