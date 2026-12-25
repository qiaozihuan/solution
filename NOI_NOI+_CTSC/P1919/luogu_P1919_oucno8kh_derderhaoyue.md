# 高精度乘法（加强版）

## 序言 & 简介

这道题是一道高精度运算模板题，高精度乘法一般用于计算非常大的数的乘法，由于数据很大，需要一种比较高级的算法来解决。

## 解决

首先，我们为了应对这道题巨大的数据，需要一种能快速计算两个高精度数乘法的方式，这就需要 FFT，接下来就是 FFT 的讲解了。

不过，在正式开始讲解 FFT 本身之前需要先了解一下前置知识：

### 多项式的表示法

1. 系数表示法
   这种方法算得上是最常见的多项式表示法，一般的时候我们也用得最多，形如 $f(x)=\sum^{n}_{k=0}{a_kx^k}$。
   以这种方式计算多项式乘法时间复杂度为 $\Theta(n^2)$。

2. 点值表示法
   这种方法类似于初中的给几个点求函数解析式的情景，一个 $n$ 次多项式可以使用 $n+1$ 个点来表示出来，即这个多项式被点 $(x_1,y_1),(x_2,y_2),\cdots,(x_{n+1},y_{n+1})$ 唯一表示。
   但是这样计算复杂度仍然为 $\Theta(n^2)$。

   而 FFT 就是在这一种表示法之上进行的，它能将这种计算的复杂度降低到 $\Theta(n\log(n))$。

### 单位根

在讲单位根之前，我们先讲一下单位圆，单位圆就是以坐标轴为原点，半径为 1 的圆。
而单位根就是把一个圆 $n$ 等分，取这 $n$ 个点所表示的复数，就是这个圆的 $n$ 次单位根。
更加形式化的定义：

> 数学上，$n$ 次单位根是 $n$ 次幂为 $1$ 的复数。它们位于复平面的单位圆上，构成正n边形的顶点，其中一个顶点是 $1$。

—— 引用自百度百科。
根据定义，找单位根的方法就有了：
先将一个圆 $n$ 等分，然后从 $(1,0)$（即 $\omega^1_n$）这个点开始逆时针编号，第 $k$ 个点所对应的复数为 $\omega^k_n$。

注：为了便于实现，下文中的 $n$ 将默认为 $2$

而根据复数的乘法法则可得：$(\omega^m_n)^k =\omega^{mk}_n$ 根据每个复数的幅角，可以计算出这个点的坐标，例如 $\omega^k_n$ 所对应的点为 $(\cos\frac{2k\pi}{n},\sin\frac{2k\pi}{n})$，也是复数 $\cos\frac{2k\pi}{n}+sin\frac{2k\pi}{n}\times i$。

接下来是单位根的性质：

1. $\omega^{2k}_{2n}=\omega^{k}_{n}$

证明：

$$\begin{aligned}\omega_{2n}^{2k} & = \cos\frac{4k\pi}{2n}+\sin\frac{4k\pi}{2n}\times i \\ & = \cos\frac{2k\pi}{n}+\sin\frac{2k\pi}{n}\times i \\ & = \omega_{n}^{k}\end{aligned}$$

2. $\omega^{k+n}_{n}=\omega^{k}_{n}$

证明：

$$\begin{aligned}\omega_{n}^{k + n} & = \cos\frac{2(k + n)\pi}{n} + \sin\frac{2(k + n)\pi}{n} \times i \\ & = \cos\frac{2k\pi}{n} + \sin\frac{2k\pi}{n} \times i \\ & = \omega_{n}^{k}\end{aligned}$$

3. $\omega^{k+\frac{n}{2}}_{n}=-\omega^{k}_{n}$

证明：

$$\begin{aligned}\omega^{k+\frac{n}{2}}_{n} & = \cos\frac{2(k+\frac{n}{2})\pi}{n}+\sin\frac{2(k+\frac{n}{2})\pi}{n}\times i \\ & = \cos(\frac{2k\pi}{n}+\pi)+(\sin\frac{2k\pi}{n}+\pi)\times i \\ & = -\cos\frac{2k\pi}{n}-\sin\frac{2k\pi}{n}\times i \\ & = -\omega^{k}_{n}\end{aligned}$$

### 点值相乘

在快速傅里叶变换（FFT）中，多项式的乘法操作可以通过点值相乘来实现。具体而言，给定两个多项式 $A(x)$ 和 $B(x)$，我们可以通过以下三部进行乘法计算：

1. 计算点值表示法：使用 FFT 将多项式 $A(x)$ 和 $B(x)$ 转换为点值表示法，即计算 $A(\omega^k_n)$ 和 $B(\omega^k_n)$，其中 $\omega_n$ 是单位根，$k=0,1,\cdots,n-1$。

2. 点值相乘：对每个 $k$，计算 $F(\omega^k_n) = A(\omega^k_n) \times B(\omega^k_n)$，得到乘积多项式 $F(x)$ 的点值表示法。

3. 逆变换：使用逆 FFT（IFFT）将点值表示法转换回系数表示法，得到最终的乘积多项式 $F(x)$ 的系数。

## FFT 推导 & 正确性证明

假设一个 $n$ 次多项式：$F(x)=a_0+a_1\times x+a_2\times x^2\cdots a_{n-1}\times x^{n-1}$ 将它的下标按奇偶性分类，并设：

$$F_1 = a_0+a_2\times x+a_4\times x^2\cdots+a_{n-2}\times x^{\frac{n}{2}-1}$$

$$F_2 = a_1+a_3\times x+a_5\times x^2\cdots+a_{n-1}\times x^{\frac{n}{2}-1}$$

则有：

$$F(x)=F_1(x^2)+xF_2(x^2)$$

分别将 $\omega^k_n$ 与 $\omega^{k+\frac{n}{2}}_{n}$ 代入得

$$\begin{aligned}F(\omega^k_n) & = F_1(\omega^{2k}_n)+\omega^k_nF_2(\omega^{2k}_n) \\ & = F_1(\omega^{k}_{\frac{n}{2}})+\omega^k_nF_2(\omega^{k}_{\frac{n}{2}})\end{aligned}$$

和

$$\begin{aligned}F(\omega^{k+\frac{n}{2}}_{n}) & = F_1(\omega^{2k+n}_{n})+\omega^{k+\frac{n}{2}}_{n}F_2(\omega^{2k+n}_{n}) \\ & = F_1(\omega^{2k}_{n})-\omega^k_nF_2(\omega^{2k+n}_{n})\\ & = F_1(\omega^{k}_{\frac{n}{2}})-\omega^{k}_{n}F_2(\omega^{k}_{\frac{n}{2}})\end{aligned}$$

这两个式子长得极为相像，意味着我们只需要求一半便可得知另一半的结果，如果我们将 $F_1$ 与 $F_2$ 也这么递归地计算下去，就可以得到递归版的代码，由于每层递归计算量是 $\Theta(n)$ 并且递归层数为 $\Theta(\log(n))$，所以总复杂度为 $\Theta(n\log(n))$。

但是，这样写常数巨大，十分的慢，这时候就要请出一个天才般的想法了，接下来，请观察分组前后的数组（以 $n=8$ 为例）：

前：$\{0,1,2,3,4,5,6,7\}$

后：$\{0,4,2,6,1,5,3,7\}$

好像没什么规律？
转化成二进制下试试！

$$\{(000)_2,(001)_2,(010)_2,(011)_2,(100)_2,(101)_2,(110)_2,(111)_2\}$$

$$\{(000)_2,(100)_2,(010)_2,(110)_2,(001)_2,(101)_2,(011)_2,(111)_2\}$$

这不就是将分组前的数组每个数给翻转了吗，这样，我们就可以将翻转后的数组计算出来了。

但，为什么可以这样呢？
证明：
设 $F(m,k)$ 表示一个序列中从 $0$ 到 $2^m-1$ 中第 $k$ 个位置被分组后的位置。
现在将 $k$ 按奇偶性分类讨论：

1. 若 $k$ 为奇数，则将其右移一位，并将它的二进制表示下的第 $n-1$ 位修改成 $1$。

2. 若 $k$ 为偶数，则将其右移一位，并将它的二进制表示下的第 $n-1$ 位修改成 $0$。

于是可得：

$$\begin{aligned} F(m,k) & = (k \operatorname{and} 1) 2^{n - 1} + ((k \gg 1) \operatorname{and} 1) 2^{n - 2} + \cdots + ((k \gg n - 1) \operatorname{and} 1)2^{0} \\ & = \sum_{i = 0}^{n - 1}((k \gg i) \operatorname{and} 1)2^{n - i - 1} \end{aligned}$$

即将 $k$ 的二进制表示翻转。

于是就有了迭代版的代码：

```cpp
for(int i=0;i<lim;i++){
  if(i<r[i]){
      swap(F[i],F[r[i]]);
  }
}
for(int mid=1;mid<lim;mid<<=1){
  comp wn(cos(pie/mid),oper*sin(pie/mid));
  for(int R=mid<<1,j=0;j<lim;j+=R){
      comp w(1.0,0.0);
      for(int k=0;k<mid;k++,w=w*wn){
          comp y=F[j+k],z=w*F[j+mid+k];
          F[j+k]=y+z;
          F[j+mid+k]=y-z;
      }
  }
}
```

但这还没完，还有要将点值表示法转回点值表示法的步骤没有完成，这就需要 IFFT（快速傅里叶逆变换）登场了。

使用矩阵来理解 IFFT 是一种比较简单的理解方式，从矩阵的角度看我们刚才的计算，实际上就是在进行如下操作：

$$\begin{bmatrix} F_0 \\ F_1 \\ F_2 \\ \vdots \\ F_{n-1} \end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 & \cdots & 1 \\ 1 & \omega^{1}_{n} & \omega^{2}_{n} & \cdots & \omega^{n-1}_{n} \\ 1 & \omega^{2}_{n} & \omega^{4}_{n} & \cdots & \omega^{2(n-1)}_{n} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & \omega^{n-1}_{n} & \omega^{2(n-1)}_{n} & \cdots & \omega^{(n-1)^2}_{n} \end{bmatrix} \begin{bmatrix} a_0 \\ a_1 \\ a_2 \\ \vdots \\ a_{n-1} \end{bmatrix}$$

现在，我们已经完成了求左边式子的值这个任务，而中间的值在多项式的点值表示法中也是一一对应的，接下来只需要在两边左乘中间矩阵的逆矩阵即可。（因为矩阵乘法不满足交换律，所以把一个矩阵乘在另一个矩阵的左边和右边结果不同，乘在左边就是左乘）
这个矩阵有一个非常好的性质就是每一项取倒数再除以变换的长度 $n$ 就是他的逆矩阵。
在代码实现上就是将原来 FFT 的单位根替换为它的倒数，然后计算出结果再除以 $n$ 就好了。

到此为止，对于大数据运算会 TLE 的问题就解决了，接下来要做的就是把 FFT 装载到一个普通的高精乘板子上，就能完
成这道题目了。

## 实现代码

最后，将我的代码一并献给大家，感谢各位神犇的观看！

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int M=2097153;
constexpr int N=200;
const double pie=acos(-1.0);
char s1[M],s2[M];
int cnt1,cnt2,l,lim=1;
int ans[M],r[M];
struct comp{// 手打复数，避免被卡。
    double real,img;
    comp(double xx=0,double yy=0){
        real=xx;
        img=yy;
    }
    comp operator + (const comp b)const{ 
        return comp(real+b.real , img+b.img);
    }
    comp operator - (const comp b)const{ 
        return comp(real-b.real , img-b.img);
    }
    comp operator * (const comp b)const{ 
        return comp(real*b.real-img*b.img,real*b.img+img*b.real);
    }
}f[M],g[M];
void init(int k){
    int len=1<<k;
	for(int i=0;i<len;i++)
	r[i]=(r[i>>1]>>1)|((i&1)<<(k-1));
}
void fft(comp *F,int oper){// FFT 的主体，oper 是操作类型，为 1 是 FFT,-1 是 IFFT。
    for(int i=0;i<lim;i++){
        if(i<r[i]){
            swap(F[i],F[r[i]]);
        }
    }
    for(int mid=1;mid<lim;mid<<=1){
        comp wn(cos(pie/mid),oper*sin(pie/mid));
        for(int R=mid<<1,j=0;j<lim;j+=R){
            comp w(1.0,0.0);
            for(int k=0;k<mid;k++,w=w*wn){
                comp y=F[j+k],z=w*F[j+mid+k];
                F[j+k]=y+z;
                F[j+mid+k]=y-z;
            }
        }
    }
}
int main(){
    scanf("%s %s",s1,s2);
    int n1=0,n2=0;
    for(int i=0;s1[i]>='0'&&s1[i]<='9';i++){// 高精度输入。
        n1++;
    }
    for(int i=0;s2[i]>='0'&&s2[i]<='9';i++){
        n2++;
    }
    for(int i=n1-1;i>=0;i--){
        f[cnt1++].real=s1[i]-48;
    }
    for(int i=n2-1;i>=0;i--){
        g[cnt2++].real=s2[i]-48;
    }
    while(lim<=n1+n2){// 走 FFT 标准流程。
        lim<<=1;
        l++;
    }
    for(int i=0;i<=lim;i++){
        r[i]=(r[i>>1]>>1)|(i&1)<<(l-1);
    }
    fft(f,1);
    fft(g,1);
    for(int i=0;i<=lim;i++){
        f[i]=f[i]*g[i];
    }
    fft(f,-1);
    for(int i=0;i<=lim;i++){
        ans[i]+=(int)(f[i].real/lim+0.5);
        if(ans[i]>=10){
            ans[i+1]+=ans[i]/10;
            ans[i]%=10;
            lim+=(i==lim);
        }
    }
    while(!ans[lim]&&lim>=1){
        lim--;
    }
    lim++;
    if(lim==-1){// 输出部分。
        printf("0");
    }
    while(--lim>=0){
        printf("%d",ans[lim]);
    }
    return 0;
}
```

## 参考资料

[oi wiki](https://oi-wiki.org/math/poly/fft/) （部分内容参考与代码参考）。

[_不会dp不改名_大佬的文章](https://ltnotfty.blog.csdn.net/article/details/143757440?spm=1001.2101.3001.6650.3&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-3-143757440-blog-114287897.235%5Ev43%5Econtrol&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-3-143757440-blog-114287897.235%5Ev43%5Econtrol&utm_relevant_index=5) （位逆序置换证明参考）。
