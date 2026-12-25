[![](https://img.shields.io/badge/Luogu-P4691-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P4691) [![](https://img.shields.io/badge/Luogu-P3934-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P3934)  

哈哈哈哈双倍经验可以写题解笑死我了哈哈哈哈。

谨以此题解，纪念我的第一道 Ynoi。

前置知识：[扩展欧拉定理及其应用](https://www.luogu.com.cn/article/z3wix3et)。

## Solution

看到这个幂塔，立马就知道要用扩展欧拉定理进行降幂。

类似于 [P4139 上帝与集合的正确用法](https://www.luogu.com.cn/problem/P4139)，因为欧拉函数衰减得特别快，到 $1$ 的时候就可以停止了。所以我们可以直接暴力递归算。

我们稍微分析一下欧拉函数的衰减。当 $p$ 为偶数时，$\varphi(p)\le\frac{p}{2}$，当 $p$ 为奇数时，$\varphi(p)$ 为偶数。所以，如果暴力将一个 $p$ 一直套欧拉函数直到为 $1$ 是一个 $\log p$ 级别的操作。所以不用担心暴力递归会超时。

至于修改操作，区间加和，可以使用线段树或树状数组计算。还有 $2\times 10^7$ 范围内的 $\varphi$ 需要预处理。总的时间复杂度为 $O(V+m\log p\log n)$，其中 $V$ 为 $p$ 的值域。

代码实现细节较多，需要频繁判断是否取模，如果取模的话幂要加上 $\varphi$。以及需要频繁取模，不然会爆 `long long`。

:::success[code]

由于调的时候心态有点炸，所以码风不是特别好，写成一大坨了，不建议观赏。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,m,opt,l,r,x,p,tree[500005],a[500005],phi[20000005];
vector<int> prime;
bool flag;
int qpow(int a,int b,int mod){
	int res=1;
	while(b){
		if(b&1){
            res*=a;
            if(res>=mod) flag=0,res%=mod;
        }
        a*=a;
        if(a>=mod) flag=0,a%=mod;
		b>>=1;
	}
	return res;
}
int lowbit(int x){return x&-x;}
void update(int x,int y){
	while(x<=n){
		tree[x]+=y;
		x+=lowbit(x);
	}
}
int get_sum(int x){
	int res=0;
	while(x){
		res+=tree[x];
		x-=lowbit(x);
	}
	return res;
}
pair<int,bool> dfs(int now,int mod){
	if(mod==1) return {0,0};
    if(now==r+1) return {1,1};
	int p=phi[mod];
    pair<int,bool> t=dfs(now+1,p);
    flag=1;
    int tt=get_sum(now);
    if(tt>=mod) flag=0,tt%=mod; 
    int ans=qpow(tt,t.first+(t.second?0:p),mod);
	return {ans,flag};
}
signed main(){
    phi[1]=1;
    for(int i = 2;i<=2e7;i++){
        if(!phi[i]) phi[i]=i-1,prime.push_back(i);
        for(auto p:prime){
            if(i*p>2e7) break;
            if(i%p==0){
                phi[i*p]=p*phi[i];
                break;
            }
            phi[i*p]=phi[i]*phi[p];
        }
    }
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i = 1;i<=n;i++) cin>>a[i],update(i,a[i]-a[i-1]);
	while(m--){
		cin>>opt>>l>>r;
		if(opt==1) cin>>x,update(l,x),update(r+1,-x);
		else cin>>p,cout<<dfs(l,p).first<<'\n';
	}
	return 0;
}
