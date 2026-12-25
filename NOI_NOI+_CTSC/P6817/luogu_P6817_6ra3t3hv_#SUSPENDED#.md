[题目传送门](https://www.luogu.com.cn/problem/P6817)。

## 思路

其他题解的实现看起来很麻烦，这里给出一个简易的实现。

首先钦定 $m=2$，此时余数只能是 $1$ 或 $0$，那么一定有一种数的出现次数超过一半，不妨考虑随机化，每次随机出一个位置 $x$，该位置处于答案的概率大于 $50\%$，假设答案集合为 $S$，那么 $\forall i \in S$，$m\mid (a_i-a_x)$，而我们要求出最大的 $m$，因此 $m=\gcd_{i\in S}(a_i-a_x)$，考虑对每个质因子分类讨论，先求出那些素数使得 $p\mid (a_i-a_x)$ 的 $i$ 的个数最多，然后依 $p$ 求出 $m$，可以做到 $\mathcal O(tn\log V+V)$，$t$ 是随机组数，$V$ 是值域。


```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn=1e5+7,V=1e7+2;
int n;
int a[Maxn];

bitset<V>isp;
vector<int>prm;
int lpf[V],id[V];

mt19937 rnd(19260817);
int ans1,ans2,nowk;

inline void init(int N){
    for(int i=2;i<=N;i++){
        if(!isp.test(i)) prm.emplace_back(i),lpf[i]=i;
        for(auto j:prm){
            const int t=i*j;if(t>N) break;
            isp.set(t);lpf[t]=j;if(!(i%j)) break;
        }
    }
}
inline void work(){
    map<int,int>mp2;
    int x=rnd()%n+1,g=0,te=0;
    for(int i=1;i<=n;i++){
        int y=abs(a[i]-a[x]);
        if(!y) {g++;continue;}
        map<int,int>mp1;
        while(y>1) {mp1[lpf[y]]=1;y/=lpf[y];}
        for(auto j:mp1) mp2[j.first]++;
    }
    int ret=0;
    for(auto [i,j]:mp2) if(j>ret) ret=j;
    for(auto [i,j]:mp2)
        if(j==ret){
            int wh=0;
            for(int k=1;k<=n;k++)
                if(abs(a[k]-a[x])%i==0) wh=__gcd(wh,abs(a[k]-a[x]));
            te=max(te,wh);
        }
    if(ret+g>ans1) ans1=ret+g,nowk=x,ans2=te;
    if(ret+g==ans1) ans2=max(ans2,te);
}

int main(){

    scanf("%d",&n);
    for(int i=1;i<=n;i++) scanf("%d",&a[i]);
    init(1e7);
    for(int t=1;t<=20;t++) work();

    printf("%d %d",ans1,ans2);

    system("pause");
    return 0;
}
```
