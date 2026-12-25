## 题解：P17570 「FAOI-R15」再声 recall

前置知识：线性基，状压 dp。
***
### 题意转化
$n=1$ 时答案显然，考虑剩余情况。不难发现原题可以转化成用若干次覆盖所有点，求最小的总代价。
***
### 线性基实现过程与使用
称一个集合中异或和为 $0$ 的所有点为**免费点**，剩余则为**关键点**。

不妨建立一个数组，用来存储每个线性无关的点，让所有的点权都可以通过数组中的点异或，对于每一个尚未选入线性基的点 $a_x$，判断其是否属于这个线性基，属于则是免费点，不属于则是付费点。

我们可以用多个数组维护线性基的不同状态，又考虑到数据范围可以进行**状态压缩**来存储信息。

在维护完线性基，就可以枚举每一个关键点，利用免费线性基得到选取这个关键点时这个含免费点的子集的最小代价。
***
### 状压 dp 求最小代价
最后，用状压 dp 求最小总代价，$dp_S$ 表示选取集合 $S$ 时的最小代价，通过枚举一个个子集 $T$，通过免费线性基最小化异或和与 SOS DP 取超集最小值获取 $c_t$，即选取集合 $T$ 的最小花费，得到如下一个转移方程：

$$
dp_S=\min_{\varnothing\ne T\subseteq S}
\left(dp_{S\setminus T}+c_T\right).
$$

最终输出 $dp_{2^k-1}$，代表选取图中的所有关键点。每一次 $T$ 只需要包含 $S$ 的最低位就好啦，不难发现总会有子集可以覆盖任何点。
***
### 时间复杂度

时间复杂度 $O(n+2^k+3^k)$，其中 $k$ 为关键点的数量，$n$ 为点数。
***
代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll inf=1e5+10;
ll n,fb[20],vis,who[30],bs[20];
// bs：所有点权的线性基；fb：免费点的线性基
// who[j]：bs[j] 由哪些 ntn 中的原始基点异或得到
// vis：标记能够免费覆盖的原始基点
vector<ll> ntn,key;//原始与关键点
void ins(ll x){//线性基的基本维护
    for(ll i=16;i>=0;--i){
        if(!(x&(1<<i)))continue;
        if(fb[i]){
            x^=fb[i];
        }
        else{
            fb[i]=x;
            break;
        }
    }
}
ll gmin(ll x){//额外添加免费点
    for(ll i=16;i>=0;--i){
        x=min(x,x^fb[i]);
    }
    return x;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n;
    if(n==1){
        ll a;
        cin>>a;
        cout<<0<<'\n';
        return 0;
    }
    for(ll i=1,a,x,mask=0;i<=n;i++){
        cin>>a;
        x=a;
        mask=0;
        for(ll j=16;j>=0;j--){//维护线性基
            if(!(x&(1<<j)))continue;
            if(bs[j]){//消元插入
                x^=bs[j];
                mask^=who[j];
            }else{//直接放入并维护
                ll id=ntn.size();
                ntn.push_back(a);
                bs[j]=x; 
                who[j]=mask^(1<<id);
                break;
            }
        }
        if(x==0)vis|=mask;
    }
    for(ll j=0;j<ntn.size();j++){
        if(vis&(1<<j))ins(ntn[j]);
        else{//未被覆盖的即关键点
            key.push_back(ntn[j]);
        }
    }
    ll k=key.size();
    ll nk=(1<<k);
    vector<ll>cost(nk,0);
    //计算关键点异或和
      for(ll j=1;j<nk;j++){
        ll bit=j&-j;
        ll id=__builtin_ctz(bit);
        cost[j]=cost[j^bit]^key[id];
    }
    for(ll j=0;j<nk;j++){//覆盖免费点
        cost[j]=gmin(cost[j]);
    }
    for(ll j=0;j<k;j++){// sosdp 求最小含集代价
        for (ll s=0;s<nk;s++){
            if(!(s&(1<<j))){
                cost[s]=min(cost[s],cost[s|(1<<j)]);
            }
        }
    }
    vector<ll>dp(nk,0);
    for(ll s=1;s<nk;s++){//枚举子集
        dp[s]=cost[s];
        ll bit=s&-s;
        ll rest=s^bit;
        for(ll suu=rest;;suu=(suu-1)&rest){
            ll t=suu|bit;
            dp[s]=min(dp[s],dp[s^t]+cost[t]);
            if(suu==0)break;
        }
    }
    cout<<dp[nk-1]<<'\n';
    return 0;
}
```
