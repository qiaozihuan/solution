# P13837 GCD 与 LCM 问题 - 副本

## 题目描述

一共有 $t$（ $1 \le t \le 3\times10^5$ ） 组数据。

每组给定一个正整数 $a$（ $1 \le a \le 10^9$ ），请你找出三个正整数 $b,c,d$ （ $1 \le b,c,d \le 49999$ ）使得 $ a+b+c+d=\gcd(a,b)+\text{lcm}(c,d)$。

## 思路分析

可以看到 $t$（ $1 \le t \le 3\times10^5$ ）十分大，说明如果要枚举 $b，c，d$ 的话，只能枚举一个。

现在来具体分析一下。

回到原式 $a+b+c+d=\gcd(a,b)+\text{lcm}(c,d)$ 发现 $a$ 远比 $b,c,d$ 大得多，而 $\gcd(a,b) \le 49999$ 所以 $\text{lcm}(c,d)$ 就得大一些。

移一下项：$\text{lcm}(c,d)=a+b+c+d-\gcd(a,b)$。

考虑最大值 $\text{lcm}(c,d)=10^9+49999\times3-1=1000149996$。

但这似乎对解题没有什么用，所以考虑其性质 $\text{lcm}(c,d)=\frac{c \cdot d}{gcd(c,d)}$。

由此可得 $\gcd(c,d)=\frac{c \cdot d}{\text{lcm}(c,d)}=\frac{49999\times49999}{1000149996} \approx 2.499 \approx 2$ 这就好处理了，因为 $\gcd(c,d)=1$ or $2$。

这时看到还有一个不好处理的 $\gcd(a,b)$ 我们便假设其为 $1$ 这样方便我们计算。

设 $\gcd(c,d)=1$，$\gcd(a,b)=1$:

将其代入原式中：$a+b+c+d=1+\frac{c \cdot d}{1}=1+c \cdot d$。

移项：$b=1+c \cdot d-c-d-a$。

现在可以考虑枚举哪一个了，容易发现如果枚举 $b$ ，就需要处理 $c \cdot d-c-d$ 十分复杂，所以枚举 $c$ 或 $d$ 在本文就枚举 $c$。

于是我们分析 $c$ 与 $b，d$ 之间的关系，可以发现为使 $\gcd(a,b)=1$ 所以 $b$ 可以小一点，这样 $\gcd(a,b)=1$ 的概率才更大，所以对于 $c$，取最小 $c$ 的使 $b$ 大于 $0$ 即可。

以下是推导过程：

 $∵b>0  ∴1+c \cdot d-c-d-a>0$
 
 $∴c \cdot d-c-d>a-1$
 
 $∴d \cdot (c-1)>a+c-1$
 
 $∴d>\frac{(a+c-1)}{(c-1)}$
 
 $∴\min(d)=\frac{(a+c-1)}{(c-1)}+1$

这样便可算出 $b，c，d$ 再检验一下算出来的 $b，c，d$ 是否满足 $\gcd(c,d)=1$，$\gcd(a,b)=1$ 即可。

但是 $cd−c−d$ 在 $\gcd(c,d)=1$ 时必然为奇数，而 $a+b−\gcd(a,b)$ 在 $a$ 为偶数时必然为偶数，此时 $b$ 必然为偶数，这样 $\gcd(a,b)>1$ 不成立故考虑 $\gcd(c,d)=2$ 的情况。

同理，以下是推导过程：

设 $\gcd(c,d)=2$，$\gcd(a,b)=1$:

将其代入原式中：$a+b+c+d=1+\frac{c \cdot d}{2}$。

移项：$b=1+\frac{c \cdot d}{2}-c-d-a$。

 $∵b>0  ∴1+\frac{c \cdot d}{2}-c-d-a>0$
 
 $∴\frac{c \cdot d}{2}-c-d>a-1$
 
 $∴d \cdot (\frac{c}{2}-1)>a+c-1$
 
 $∴d>(a+c-1) \div (\frac{c}{2}-1)$
 
 $∴\min(d)=(a+c-1) \div (\frac{c}{2}-1)+1$
 
这样便可算出 $b，c，d$ 再检验一下算出来的 $b，c，d$ 是否满足 $\gcd(c,d)=2$，$\gcd(a,b)=1$ 即可。

这时只有偶数成立，奇数不成立（大家可以自己证明下）。

这时就可以写出一版基础的代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int read() {
    int num = 0, f = 1;
    char s = getchar_unlocked();
    while (!isdigit(s)) {
        if (s == '-') f = -1;
        s = getchar_unlocked();
    }
    while (isdigit(s)) {
        num = (num << 1) + (num << 3) + (s ^ 48);
        s = getchar_unlocked();
    }
    return num * f;
}
inline void write(int x) {
    if (x < 0) putchar('-'), x = -x;
    if (x > 9) write(x / 10);
    putchar(x % 10 + '0');
}
signed main() {
    int t=read();
    while(t--){
        int a=read();
        int c,d,b;
        if(a&1){
            //注意c从sqrt(a)开始枚举会比较快
            for (c=max(sqrt(a),2.0);;c++) {
                d=a/(c-1)+2;
                b=(c-1)*(d-1)-a;
                if(__gcd(b,a%b)==1&&__gcd(c,d)==1)break;
            }
        }else{
            //注意c从sqrt(2*a)开始枚举会比较快，而且这里的c,d必须为偶数
            for (c=max((int)(sqrt(2*a)+1)/2*2,4ll);;c+=2) {
                d=((a+c)/(c/2-1)+1+1)/2*2;
                b=c*d/2-c-d-a+1;
                if(__gcd(b,a%b)==1&&__gcd(c/2,d/2)==1)break;
            }
        }
        cout<<b<<" "<<c<<" "<<d<<'\n';
    }
    return 0;
}
```
然而这么写我们只能拿到可怜的[58分](https://www.luogu.com.cn/record/233146238)

~~（其实卡常是可以过的）~~。
## 优化

为什么会超时，仔细看可以发现 $\gcd$ 的操作十分耗时，考虑优化互质的操作。

在这里我选择使用将质因数压成二进制的形式，如 $60=1\times2\times2\times3\times5$ 就可以压成 $11101$ 的形式，为什么这么做是因为在 $\sqrt{49999} \approx 233$ 中的质数只有 $48$ 个，开一个 $\text{unsigned long long}$ 足以，这样就可以 $O(1)$ 判断互质。

但还有两种特殊情况：

1. $49999=1\times49999$ 二进制压不下，可以单独储存大于233的质数，在判断其是否相等，这个在代码中会更清晰。

2. $1 \le a \le 10^9$ 我没法预处理那么大，又不能每次都算一遍 $a$ 的质因数，所以用辗转相除法：$\gcd(a,b)=\gcd(b,a \bmod b)$ 强行将 $a$ 压到 $1 \le a \bmod b \le 49999$。

接下来看最终代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
// #define int long long
#define ll unsigned long long
int read() {
    int num = 0, f = 1;
    char s = getchar_unlocked();
    while (!isdigit(s)) {
        if (s == '-') f = -1;
        s = getchar_unlocked();
    }
    while (isdigit(s)) {
        num = (num << 1) + (num << 3) + (s ^ 48);
        s = getchar_unlocked();
    }
    return num * f;
}
inline void write(int x) {
    if (x < 0) putchar('-'), x = -x;
    if (x > 9) write(x / 10);
    putchar(x % 10 + '0');
}
int zhi[50005],ct=0,yu[50005];bool ff[50005];
//zhi:1-233的质数，ct:质数的数量，yu:>233的质数
ll st[50005]={0};
//st:将1-49999的质因数压成二进制

//预处理
void pre(){
    //线性筛质数
    for(int i=2;i<=223;i++){
        if(!ff[i])zhi[++ct]=i;
        for(int j=1;j<=ct&&i*zhi[j]<=223;j++){
            ff[i*zhi[j]]=1;
            if(i%zhi[j]==0)break;
        }
    }ll oo=2;
    //预处理yu和st
    for(int i=1;i<50000;i++)yu[i]=i,st[i]=1;
    for(int j=1;j<=ct;j++){
        //枚举质数会更快，类似于埃氏筛
        for(int i=zhi[j];i<50000;i+=zhi[j]){
            st[i]|=oo;
            while(yu[i]%zhi[j]==0)yu[i]/=zhi[j];
        }
        oo<<=1;
    }
}
//判断互质的函数
bool hz(int x,int y){
    //一些特殊情况
    if(x==0)return (y==1);
    if(x==1||y==1)return 1;
    if(x%y==0||y%x==0)return 0;
    //如果两者都<=49999就直接判断
    if(yu[x]==1&&yu[y]==1)return ((st[x]&st[y])==1);
    //否则判断剩下来的质数是否相等
    return ((st[x]&st[y])==1)&&(yu[x]!=yu[y]);
}
signed main() {
    //别忘了预处理
    pre();
    int t=read();
    while(t--){
        int a=read();
        int c,d,b;
        if(a&1){
            //从哪开始枚举真是玄学呢））
            for (c=max(sqrt(1.5*a),2.0)+17;;c++) {
                d=(a+c)/(c-1)+1;
                b=(c-1)*(d-1)-a;
                if(hz(a%b,b)&&hz(c,d))break;
            }
        }else{
            //从哪开始枚举真是玄学呢））
            for (c=max((int)(sqrt(2*a)+1)/2*2,4);;c+=2) {
                d=((a+c)/(c/2-1)+1+1)/2*2;
                b=c*d/2-c-d-a+1;
                if(hz(a%b,b)&&hz(c/2,d/2))break;
            }
        }
        write(b);putchar(' ');
        write(c);putchar(' ');
        write(d);putchar('\n');
    }
    return 0;
}
```
最后我们以[334ms](https://www.luogu.com.cn/record/233250797)的良好成绩通过。

时间复杂度约为 $O(T)$。

~~（时间复杂度比较抽象作者不会算）~~。
