[Ad-hoc Master II](https://uoj.ac/problem/1014) 超级弱化版，以下部分内容摘自 https://www.cnblogs.com/axbyc/articles/19265256

## C 6pts

首先考虑如何判断一个点 $u$ 深度（根为 $0$）$\le x$：$ask(u,h+x)=0$。

对于 $h=2$，找到根 $rt$ 后 $ask(rt,1)+ask((rt+1)\bmod 3+1,1)$ 即为答案。

[submission](https://uoj.ac/submission/805078)

## C 9.12pts

下称深度为 $1$ 的两个点分别为 $x,y$。

考虑找出 $rt$ 后直接用 $ask(rt,d)$ 得出深度为 $d$ 点的答案 $s_d$，但是无法求出 $s_0$。

注意到 $ask(x,1)+ask(y,1)=2s_0+s_2$，故 $s_0=\frac{ask(x,1)+ask(y,1)-s_2}{2}$。

[submission](https://uoj.ac/submission/805126)

## C 12.48pts

之前做法对 $rt$ 问的次数太多了。

考虑先用 $n\log\log n$ 次求出每个点的深度，然后对所有深度为 $d$ 的点 $u$ 用 $ask(u,1)$ 得出 $s_{d-1}+s_{d+1}$，可以将每个 $s$ 解出来。

[submission](https://uoj.ac/submission/805175)

## C 28.56pts

考虑 $\sum ask(u,1)=3ans-s_0-2s_{h-1}$，把 $s_0,s_{h-1}$ 用 $rt,x,y$ 求出即可。

[submission](https://uoj.ac/submission/805175)

## C 36.08pts

先判断 $de\le 1$，然后判断是不是 $rt$，这样只需要 $2n+O(1)$ 次。

但是被卡了 $1$ 次，根据可能性大力剪枝可以省掉。

[submission](https://uoj.ac/submission/806043)

## C 52.96pts

实际上不需要局限于求出 $\sum ask(u,1)$，只要能凑出答案就行了。

还是先找出 $rt,x,y$，然后用 $rt$ 直接问可以得到 $1$ 层，$x,y$ 交叉可以得到相邻 $2$ 层。

手玩不难得到 $h\le 8$ 的处理方法，由于单点次数限制无法处理更大范围。可以通过 $5\le h\le 8$。

[submission](https://uoj.ac/submission/806166)

## C 59.07pts

手玩得到 $h=3,99\%$ 和 $h=4,100\%$ 的策略。

[submission](https://uoj.ac/submission/806220)

## C 59.2pts

手玩得到 $h=3,100\%$  的策略。

[submission](https://uoj.ac/submission/806405)

## C 71.2pts

之前的策略在大范围下至少也要 $2n$，并且满二叉树最下面几层的点太多了，考虑让最下面若干层的点只询问 $1$ 次用来判断深度，然后用顶部的点去凑。

单点次数限制卡的比较死，手玩只玩出来能干掉 $2$ 层的策略，次数是 $1.75n+O(1)$。

[submission](https://uoj.ac/submission/806530)

## P15061 琥峪枫

本题修改的地方有：

- 满分限制：全局查询次数限制 $2n+3$，单点查询次数限制 $4$。

直接套用 C 52.96pts 代码中最后一部分，将 $ask(rt,h-1)$ 替换为 $ask(x,h)+ask(y,h)$ 即可符合限制。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
typedef long long ll;
constexpr int N=1e6+5;
constexpr int H=40;
long long ask(int u, int d);
int csi,h,n,qc[N];ll vis[N][H];
inline ll ASK(int u,int d){if(vis[u][d]==-1)qc[u]++,vis[u][d]=ask(u,d);return vis[u][d];}
inline bool check(int u,int x){return !ASK(u,h+x);}
ll solve(int csi_,int h_){
    csi=csi_,h=h_,n=(1<<h)-1;rep(i,1,n){qc[i]=0;rep(j,0,h*2)vis[i][j]=-1;}
    int rt=0,x=0,y=0,c1=0;
    rep(i,1,n)if((c1+n-i<3)||(c1<3&&check(i,1))){c1++;
        if((c1==3&&!rt)||(!rt&&check(i,0)))rt=i;
        else if(!x)x=i;else y=i;
    }
    ll s=0;rep(i,1,n)s+=ASK(i,1);s+=(ASK(x,1)+ASK(y,1)-ASK(rt,2))/2+(ASK(x,h)+ASK(y,h))*2;
    return s/3;
}
/*
g++ -O2 -std=c++14 -static grader.cpp A.cpp -o A.exe
A.exe
*/
```
:::
