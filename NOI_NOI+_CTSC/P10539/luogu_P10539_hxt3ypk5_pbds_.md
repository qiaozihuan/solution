我们充分发扬人类智慧，对于 Alice，给 $[3,5000]$ 的每个节点 $i$ 各随机一个 $[0,59]$ 的权值 $p$，然后如果 $X$ 的二进制第 $p$ 位为 $1$ 则把节点 $i$ 连向节点 $1$，否则连向节点 $2$。但是这样会被交互库卡掉，因为我们把所有节点都连向了节点 $1$ 或 $2$。

继续充分发扬人类智慧，每个节点除了随机权值之外，再随机两个不同的父节点 $f_1$ 和 $f_2$，然后如果 $X$ 的二进制第 $p$ 位为 $1$ 则把节点 $i$ 连向 $f_1$，否则连向 $f_2$。这样交互库看着这一棵像随机生成的树肯定会不知所措，不知道删哪些边。然后对于 Bob，使用相同种子的随机数生成器，这样生成出来的数是相同的，如果有一个节点的权值为 $p$ 且连向了其对应的 $f_1$，则说明 $X$ 的第 $p$ 位一定为 $1$，如果没有一个权值为 $p$ 的节点连向了其对应的 $f_1$，则假设 $X$ 的第 $p$ 位为 $0$，由于树是近似随机生成的，交互库没办法对着卡，正确率非常高。然后就可以通过这道题了。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long setN(int n);
mt19937 rng(114514),rng2(114514);
int f[5005],f1[5005],f2[5005],cnt[105];
vector<pair<int,int>>Alice(){
    long long c=setN(5000);
    vector<pair<int,int>>ans(0);
    ans.push_back({1,2});
    for(int i=3;i<=5000;i++){
        int p=rng()%60,f1=rng()%(i-1)+1,f2=rng()%(i-1)+1;
        while(f1==f2)f2=rng()%(i-1)+1;
        if(c&(1ll<<p))ans.push_back({f1,i});
        else ans.push_back({f2,i});
    }
    return ans;
}
long long Bob(vector<pair<int,int>>g){
    for(int i=3;i<=5000;i++){
        f[i]=rng2()%60,f1[i]=rng2()%(i-1)+1,f2[i]=rng2()%(i-1)+1;
        while(f1[i]==f2[i])f2[i]=rng2()%(i-1)+1;
    }
    for(auto[u,v]:g)if(v>2&&u==f1[v])cnt[f[v]]++;
    long long ans=0;
    for(int i=0;i<=59;i++)if(cnt[i])ans+=1ll<<i;
    return ans;
}
```
