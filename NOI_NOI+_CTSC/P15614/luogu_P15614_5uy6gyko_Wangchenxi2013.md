[题目传送门](https://www.luogu.com.cn/problem/P15614)

## 思路
先设计出一个朴素的 dp，差不多是这样的：
$$dp_i=H_i+\max_{j=1}dp_j+\left\lfloor \frac{i - j}{K} \right\rfloor \times D$$

注意用于转移的 $j$ 需要满足 $j+1 \leq i \leq j+T_j$。

考虑把 $$\left\lfloor \frac{i - j}{K} \right\rfloor \times D$$ 拆成 $(\left\lfloor \frac{i}{K} \right\rfloor-\left\lfloor \frac{j}{K} \right\rfloor-[i\bmod K<j\bmod K])$。

第一种情况，当 $K\leq\sqrt{n}$ 时，$K$ 不会太大，可以考虑把每个 $i$ 按模 $K$ 分类一下，就做完了。

第二种情况，当 $K>\sqrt{n}$ 时 $\left\lfloor \frac{i-j}{K} \right\rfloor$ 不会太大，对于每个 $i$ 考虑 $\left\lfloor \frac{i-j}{K} \right\rfloor$，发现这个东西取相同值的 $j$ 一定是一个区间，于是可以用数据结构维护，做完了。

注意，如果你是用可重集维护的话，在删除时一定不要直接 erase，那样会把全部相同的都删掉。

时间复杂度为 $O(n\sqrt{n}\log n)$

## 代码
```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+10;
const int B=10000;
const ll inf=1e18;
multiset<ll> s[B];
int n,k,d;
ll h[N],t[N],block,f[N];
vector<int> g[N],e[N];
vector<pair<int,int>> gg[N],ee[N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>k>>d;
    block=sqrt(n*log2(n));
    for(int i=1;i<=n;i++){
        cin>>h[i];
    }
    for(int i=1;i<n;i++){
        cin>>t[i];
    }
    // cout<<block<<endl;
    if(k<=block){
        f[1]=h[1];
//        s[1].insert(h[1]+1/k*d);
        g[2].push_back(1);
        e[1+t[1]].push_back(1);
		for(int i=2;i<=n;i++){
            f[i]=-inf;
            for(auto v:g[i])s[v%k].insert(f[v]+v/k*d);
            for(int j=0;j<=(i%k);j++){
                if(s[j].size())f[i]=max(f[i],*prev(s[j].end())-i/k*d+h[i]);
            }
            for(int j=(i%k)+1;j<k;j++){
                if(s[j].size())f[i]=max(f[i],*prev(s[j].end())-i/k*d+d+h[i]);
            }
            for(auto v:e[i])s[v%k].erase(s[v%k].find(f[v]+v/k*d));
            if(i==n)break;
			g[i+1].push_back(i);
            e[i+t[i]].push_back(i);       
        }
        cout<<f[n];
    }
    else{
        f[1]=h[1];
        for(int j=0;;j++){
            int fi=1+max(j*k,1);
            int ls=1+(j+1)*k-1;
            if(fi>1+t[1])break;
            ls=min(1ll*ls,1+t[1]);
            gg[fi].push_back({j,f[1]-j*d});
            ee[ls].push_back({j,f[1]-j*d});
        }
        for(int i=2;i<=n;i++){
            f[i]=-inf;
            for(auto v:gg[i])s[0].insert(v.second);
            if(s[0].size())f[i]=max(f[i],*prev(s[0].end())+h[i]);
            for(auto v:ee[i])s[0].erase(s[0].find(v.second));
            for(int j=0;;j++){
                int fi=i+max(j*k,1);
                int ls=i+(j+1)*k-1;
                ls=min(1ll*ls,i+t[i]);
                if(fi>i+t[i])break;
                gg[fi].push_back({j,f[i]-j*d});
                ee[ls].push_back({j,f[i]-j*d});
            }      
            // cout<<f[i]<<endl;     
        }
        cout<<f[n];
    }
}
```
