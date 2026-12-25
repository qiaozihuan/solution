# P10786 [NOI2024] 百万富翁

[题目传送门](https://www.luogu.com.cn/problem/P10786)

## 题解

**免责声明：非选手，因暂时无交互库和数据未知代码正确性，故先不放，但可以预见原理肯定还是正确的**。

题目让你在序列中找最大值，但是询问需要分为若干层，每层询问之间无先后顺序。

~~子任务 $1$ 就是把所有数对枚举一遍，不用我教吧。~~

主要来看子任务 $2$。首先 $T,S$ 的限制让我们想到分治，我们正常分治即可做到 $O(\log n)$ 层，$O(n)$ 次，这是简单的。

然后你会发现很不可思议的是我们要在次数最多增加 $100000$ 次的基础上把层数缩减到 $8$ 层，这直观而言非常不可做。

我们仔细来分析一下每一层。你会发现其实就是你给交互库一个无向图，然后交互库把他重定向，最后你可以把入度不为 $0$ 的点给删了，进入下一层。

不妨认为交互库是自适应的。那么你发现，如果对于一个 $n$ 个点的图，我们还保留了一个以上的点，那么这一定是不优的（仔细想想，感性理解）。而如果我们每次都只保留 $1$ 个点，那么所有询问在之后都是没有意义的。换句话说，不存在重复利用询问的情况。

所以最优解一定是把所有点分为若干个段，每个段都询问完全图。

基于这个我们可以 $dp$（记搜更好）。每次枚举分成几段，然后就变成了一个简单问题：把 $n$ 个点分成 $m$ 段，最大化每一段数量的平方之和。~~直观感受~~肯定是越接近越好，所以我们简单计算即可。

这个复杂度爆的很厉害，我们肯定不能这样写。

**接下来是乱搞部分，想看正解去别的题解。**

我们充分发挥人类智慧，猜测分的段数一定是某个 $\lfloor\dfrac{n}{i}\rfloor$！我们一写，发现跑到了 $1099947$！~~这很好，已经远超大众分了。~~

```cpp
int get(int x,int y) {
    if(y==1) return 0;if(!x) return (int)4e18;if(f[x][y]<(int)1e9) return f[x][y];
    for(int i=1;i<=sqrt(y);i++) {
        int a=y/i,b=y%i,ret=(i-b)*(a*(a-1)/2)+b*((a+1)*a/2)+get(x-1,i);
        if(ret<f[x][y]) f[x][y]=ret,g[x][y]=i;
    }
    for(int ii=2;ii<=sqrt(y);ii++) {
        int i=y/ii,a=y/i,b=y%i,ret=(i-b)*(a*(a-1)/2)+b*((a+1)*a/2)+get(x-1,i);
        if(ret<f[x][y]) f[x][y]=ret,g[x][y]=i;
    }
    return f[x][y];
}
```

你看这个数已经无比接近正解了，那我们再猜测：分的段数一定在某个 $\lfloor\dfrac{n}{i}\rfloor$ 附近！具体的，我们枚举他周围的 $5$ 个数（实测 $3$ 个就够），然后你发现，他就过了！

```cpp
int get(int x,int y) {
    if(y==1) return 0;if(!x) return (int)4e18;if(f[x][y]<(int)1e9) return f[x][y];
    for(int i=1;i<=sqrt(y);i++) {
        int a=y/i,b=y%i,ret=(i-b)*(a*(a-1)/2)+b*((a+1)*a/2)+get(x-1,i);
        if(ret<f[x][y]) f[x][y]=ret,g[x][y]=i;
    }
    for(int ii=2;ii<=sqrt(y);ii++) for(int i=max(y/ii-2,1ll);i<=min(y/ii+2,y-1);i++) {
        int a=y/i,b=y%i,ret=(i-b)*(a*(a-1)/2)+b*((a+1)*a/2)+get(x-1,i);
        if(ret<f[x][y]) f[x][y]=ret,g[x][y]=i;
    }
    return f[x][y];
}
```

输出一下方案，得到 ```mp[8]={1,183,3472,20832,62498,125000,250000,500000};``` 本题结束。

upd：在 qoj 测了一下代码，应该是没问题的，放出来吧。

```cpp
#include<bits/stdc++.h>
#include "richest.h"
using namespace std;
inline int rd() {
    int s=0,m=0;char ch=getchar();
    while(!isdigit(ch)) {if(ch=='-')m=1;ch=getchar();}
    while( isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
    return m?-s:s;
}
int fl[1000005],mp[10]={0,1,183,3472,20832,62498,125000,250000,500000};
int richest(int N,int T,int S) {
    memset(fl,0,sizeof(fl));vector<int> now,a,b,ret;
    for(int i=0;i<N;i++) now.push_back(i);
    for(int ii=8;ii>=1;ii--) {
        a.clear(),b.clear(),ret.clear();
        int x=N/mp[ii],y=N%mp[ii],pos=0;
        for(int i=1;i<=mp[ii]-y;i++,pos+=x) for(int j=pos;j<pos+x;j++) for(int k=pos;k<j;k++)
            a.push_back(now[j]),b.push_back(now[k]);
        for(int i=1;i<=y;i++,pos+=x+1) for(int j=pos;j<=pos+x;j++) for(int k=pos;k<j;k++)
            a.push_back(now[j]),b.push_back(now[k]);
        ret=ask(a,b);for(int i=0;i<ret.size();i++) (ret[i]==a[i]?fl[b[i]]++:fl[a[i]]++);
        ret.clear();for(int i:now) if(!fl[i]) ret.push_back(i);
        now=ret;N=now.size();memset(fl,0,sizeof(fl));
    }
    return now[0];
}
```
