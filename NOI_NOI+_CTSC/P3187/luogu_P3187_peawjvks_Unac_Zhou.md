### $1.50k$ 短代码写法

#### 思路

首先求凸包。

感觉矩形的下边一定为凸包的一条边，否则转一下面积更小。

下面简称凸包的一条边就是 $i\rightarrow i+1$，顺时针凸包。

![](https://cdn.luogu.com.cn/upload/image_hosting/vnusgsep.png)

$w$ 旋转卡壳板子。

$l,r$ 需要判断向量夹角和 $90^\circ$ 的关系，考虑点乘，其正负用蓝色标出。

#### 写法

首先双指针 $w,l,r$，这三个双指针方向显然相同，一个循环处理。

破环（凸包）为链，显然将凸包 $1,...,n$ 复制到 $n+1,...,2n$ 比取模好写。

首先封装向量结构体，定义运算：包括加减，数乘，点乘，叉乘；函数：模长平方（$x^2+y^2$）。

:::success[向量结构体]
```cpp
struct D{
    ld x,y;
    ld f(){return x*x+y*y;}
    D operator+(D o){return {x+o.x,y+o.y};}
    D operator-(D o){return {x-o.x,y-o.y};}
    D operator^(ld o){return {x*o,y*o};}
    ld operator*(D o){return x*o.y-o.x*y;}
    ld operator/(D o){return x*o.x+y*o.y;}
}
:::

![](https://cdn.luogu.com.cn/upload/image_hosting/x3lizj4g.png)

计算 $L$。

将已知向量 $\overrightarrow{il}$ 映射到 $\overrightarrow{iL}$：考虑点乘，$\displaystyle |iL|=\frac{\overrightarrow{il}·\overrightarrow{ij}}{|ij|}$，$\displaystyle\overrightarrow{iL}=\frac{|iL|}{|ij|}·\overrightarrow{ij}$。

综上，$\displaystyle\overrightarrow{iL}=\frac{\overrightarrow{il}·\overrightarrow{ij}}{|ij|^2}·\overrightarrow{ij}$。同理，$\displaystyle\overrightarrow{iR}=-\frac{\overrightarrow{ir}·\overrightarrow{ij}}{|ij|^2}·\overrightarrow{ij}$。

计算 $T$。

$\displaystyle|LT|=|LT'|=\frac{\overrightarrow{iw}\times\overrightarrow{wj}}{|ij|}$。同理，$\displaystyle\overrightarrow{LT'}=\frac{\overrightarrow{iw}\times\overrightarrow{wj}}{|ij|^2}·\overrightarrow{ij}$。

旋转 $90^\circ$ 得到 $\overrightarrow{LT}$。

然后轻松求出四个点和面积。

:::success[核心代码]
```
//h 为凸包两点向量
for(ll i=1;i<=t;i++){
    while(c(i+1,i,w+1)>c(i+1,i,w)) w++;
    D I=h(i,i+1); ld F=I.f();
    while(I/h(l,l+1)>0) l++;
    while(I/h(r,r+1)<0) r++;
    D a1=a[s[i]]+(I^(I/h(i,l)/F));
    D a2=a[s[i]]-(I^(I/h(r,i)/F));
    D A=I^(c(i+1,i,w)/F);
    A.x=-A.x,swap(A.x,A.y);
    ld S=A.f()*(a2-a1).f();
    if(S>as) continue; as=S;
    _1=a1,_2=a2,_3=a2+A,_4=a1+A;
}
printf("%.5Lf\n",sqrt(as));
