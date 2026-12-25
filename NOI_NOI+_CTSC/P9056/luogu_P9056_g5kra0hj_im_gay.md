考虑给定一个点 $x$，如何判断其是否为重心。

重心的性质是，其 **任何一个子树的大小都不超过全树的一半**。

我们可以采用类似摩尔投票的方式判定。具体地，考虑 $(i,x,j)$ 询问可以判定 $i,j$ 是否在同一子树中。这样进行 $\mathcal O(n)$ 次就能找到 $x$ 重子树及其大小。如果 $x$ 不是重心就向重子树移动即可。

> 当然，那些非重子树没有被二次查询的必要，因为它们都在 $x$ 代表子树中。具体可以见代码。

这样最劣询问次数是 $\mathcal O(nm)$ 的，其中 $m$ 为随机点与重心距离。这种朴素做法 $m \approx n$。

考虑随机优化。我们可以再来一次摩尔投票搞出 $x$ 到重子树代表点 $c$ 的路径上的点集，随便跳到一个。这样就是对的。但是如果用刚才求出的 $c$ 会被卡爆，所以我们随机一个新的 $c$ 即可。

这样期望是 $\mathcal O(n)$ 次操作，因为每回会把重心候选集合缩减到一个常数比例。

> 事实上这个做法无法通过 **小数据** 和 **链** 的情况，因为这两个需要更精细的实现。
>
> 对于 $n=3$ 我们发现肯定是一条链，直接询问 $(1,2,3)$，返回值即为重心；
>
> 对于链，先求出端点 $u,v$，然后在中间随机点 $w$，可以递归到 $(u,w)$ 或 $(w,v)$。询问次数仍然期望 $\mathcal O(n)$，因为每回期望会删掉常数比例 $0.25$ 的点。

实际上这个做法挺劣的，所以卡了很久的随机数。

```cpp
#include<bits/stdc++.h>
using namespace std;

extern "C" int ask(int x,int y,int z);
extern "C" int centroid(int id,int N,int M){
    if(id==1)return ask(1,2,3);
    if(id==3||id==5){
        mt19937 rng(19260817);
        int l=1,r=2;
        for(int i=3;i<=N;++i) {
            int u=ask(l,r,i);
            if(l==u)l=i;
            if(r==u)r=i;
        }
        vector<int>a(N);iota(a.begin(),a.end(),1);
        nth_element(a.begin(),a.begin()+N/2,a.end(),[&](int x,int y){
            return ask(x,y,r)==y;
        });
        return a[N/2];
    }
    vector<int>S;
    S.reserve(N);
    for(int i=1;i<=N;i++)S.push_back(i);
    vector<int>w(N+1,1);
    mt19937 rng(19491001);
    int x=S[rng()%S.size()];
    while(1){
        if(S.size()==1)return S[0];
        int c=-1,cnt=0;
        if(M>=3e7)shuffle(S.begin(),S.end(),rng);
        for(int i:S){
            if(i==x)continue;
            if(cnt==0)c=i,cnt=w[i];
            else if(ask(i,x,c)==x){
                cnt-=w[i];
                if(cnt<0)c=i,cnt=-cnt;
            }else cnt+=w[i];
        }
        if(c==-1)return x;
        vector<int>H,P;
        int hw=w[c],lw=w[x];
        H.push_back(c);
        for(int i:S){
            if(i==x||i==c)continue;
            int ret=ask(i,x,c);
            if(ret!=x){
                H.push_back(i);
                hw+=w[i];
                if(ret==i)P.push_back(i);
            }else lw+=w[i];
        }
        if(hw<=N/2)return x;
        w[x]=lw,S=H,S.push_back(x);
        if(P.size())x=P.size()==1?P[0]:P[rng()%P.size()];
        else x=c;
    }
}
```
