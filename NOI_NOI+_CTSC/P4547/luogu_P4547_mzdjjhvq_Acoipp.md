做这道题就要敢设状态。

首先，把期望转化为每一种完美匹配出现的概率的和，然后再考虑解决此问题。

全 $0$ 的数据可以直接 $f_{i,S}$ 表示左边匹配了 $1 \sim i$ 号点，右边匹配了 $S$ 中的点的所有方案概率之和，这样做是 $O(2^nn^2)$ 左右的时间复杂度。

但是有 $1,2$ 的数据使得上面的方法不可取，大胆一点，直接设状态 $f_{S,T}$ 表示左边匹配了 $S$ 集合，右边匹配了 $T$ 集合的所有方案概率之和。

- 对于 $0$ 集合，可以直接加入，并且乘上 $\frac 12$。
- 对于 $1$ 集合，可以分开加入两条边，分开的概率是 $\frac 12$；或者同时加入这两条边，概率是 $\frac 14$。

计算一下，如果最终包含了 $1$ 集合的一条边，那么答案就会乘上 $\frac 12$；如果最终包含了 $1$ 集合的两条边，那么根据上述的计算方法，可以两条边分开加，一共的概率是 $\frac 12 \times \frac 12$；或者两条边一起加，概率为 $\frac 14$，总的概率为 $\frac 12$，符合题目要求。

- 对于 $2$ 集合，同 $1$ 集合的计算方式，但是同时加入这两条边的概率应该是 $-\frac 14$。

我们计算一下状态总数 $\sum_{i=0}^n (C_n^i)^2$，约等于 $1.5 \times 10^8$，但是因为我们钦定了加边的顺序，即每次添加边的时候一定要添加二分图左边编号最大的节点所在的边，状态数量就会大大减少。

最终我们用记忆化搜索实现即可。

代码如下，仅供参考：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mod 1000000007
#define N 305
using namespace std;
inline ll qmi(ll a,ll b,ll p){
	ll res = 1%p,t = a;
	while(b){
		if(b&1) res=res*t%p;
		t=t*t%p;
		b>>=1;
	}
	return res;
}
struct node{ll a,b;}p[N];
ll n,m,i,temp,inv2,inv4,ans;
struct hsh_table{
	ll val[2000005],val2[2000005],ne[2000005],head[2000005],tot=0;
	void clear(){
		for(ll i=1;i<=tot;i++) head[val[i]%1999997]=0,ne[i]=0;
		tot=0;
	}
	void insert(ll x,ll y){
		ll p = x%1999997;
		tot++;
		ne[tot] = head[p],head[p] = tot,val[tot] = x,val2[tot] = y;
	}	
	ll found(ll x){
		ll p = x%1999997;
		for(ll i=head[p];i;i=ne[i]) if(val[i]==x) return val2[i];
		return -1;
	}
}op;
inline ll dfs(ll S){
	if(S==((1<<(2*n))-1)) return 1;
	ll temp = op.found(S);
	if(temp!=-1) return temp;
	ll maxn = -1,ans = 0;
	for(ll i=n-1;i>=0;i--) if(!((S>>i)&1)){maxn=i;break;}
	for(ll i=1;i<=m;i++) if(((p[i].a>>maxn)&1)&&(!(S&p[i].a))) ans = (ans+dfs(S|p[i].a)*p[i].b)%mod;
	return op.insert(S,ans),ans;
}
int main(){
	ios::sync_with_stdio(false);
	inv2 = qmi(2,mod-2,mod),inv4 = qmi(4,mod-2,mod);
	cin>>n>>m;
	for(i=1;i<=m;i++){
		ll opt,a,b,c,d;
		cin>>opt>>a>>b,p[++temp]=(node){(1<<a-1)|(1<<b-1+n),inv2};
		if(opt>=1){
			cin>>c>>d,p[++temp]=(node){(1<<c-1)|(1<<d-1+n),inv2};
			if(a!=c&&b!=d) p[++temp]=(node){(1<<a-1)|(1<<b-1+n)|(1<<c-1)|(1<<d-1+n),opt==1?inv4:(mod-inv4)%mod};
		}
	}
	m = temp,ans = dfs(0);
	cout<<ans*qmi(2,n,mod)%mod<<endl;
	return 0;
}
```
