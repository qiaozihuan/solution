[题目传送门](https://www.luogu.com.cn/problem/P2087)。

## 思路

容易发现最初状态只有 $1$ 个，而每次修改最多只会产生 $2$ 个新的状态，那么每次查询暴力即可，接下来的问题就是如何判断是否为新的状态。

考虑和哈希，定义 Hash 函数 $h(S)=\sum_{x\in S} x^6\bmod 998244353$，若 $h(S)=h(T)$，那么 $S,T$ 大概率是相等的，否则大概率是不相等的。

此时我们用一个 `map` 记录该状态是否出现过，用 `set` 维护有贡献的位置，那么这道题就做完了。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Mod=998244353;
const int Maxn=2e5+6;
mt19937 rnd(time(0));
int n,m,Q;
set<int>s;
map<int,int>mp;
int val[Maxn],pos[Maxn],sz[Maxn],t[Maxn];

inline int ghs(int x){
    return 1ll*t[x]*t[x]%Mod*t[x]%Mod*t[x]%Mod*t[x]%Mod*t[x]%Mod;
}

int main(){
    scanf("%d%d%d",&n,&m,&Q);
    for(int i=1;i<=n;i++)
        t[i]=(rnd()%Mod)*(rnd()%Mod)%Mod,val[1]=(val[1]+ghs(i))%Mod,pos[i]=1,sz[1]++;
    s.insert(1);
    
    while(Q--){
        char opt;int x,y;
        cin>>opt>>x>>y;
        if(opt=='C'){
            int now=pos[x]; s.erase(now);
            if(s.find(y)!=s.end()) s.erase(y);
            val[now]=(val[now]-ghs(x)+Mod)%Mod;
            val[y]=(val[y]+ghs(x))%Mod;
            if(!mp.count(val[now])) s.insert(now);
            if(!mp.count(val[y])) s.insert(y);
            sz[now]--,sz[y]++; pos[x]=y;
        }
        else{
            int ans=0;
            vector<int>del;
            for(auto it=s.lower_bound(x);it!=s.end() and *it<=y;it++)
                ans=(ans+sz[*it]),del.emplace_back(*it),mp[val[*it]]=1;
            for(auto i:del) s.erase(i);
            printf("%d\n",ans);
        }
    }

    system("pause");
    return 0;
}
```
