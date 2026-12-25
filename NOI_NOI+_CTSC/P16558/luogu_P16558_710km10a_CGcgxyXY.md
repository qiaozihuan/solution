把 $0$ 和 $L$ 也看成两个人 $0$ 和 $n+1$。  
那么记时刻 $t$ 时 $n+2$ 个人的位置分别为 $p_0,p_1,\dots,p_{n+1}$。  
记排序之后的位置为 $q$，所有相邻距离就是 $q_{i+1} - q_i (i \in [0,n])$。


条件是 $\exists i \in [0,n],q_{i+1}-q_i \geq C \land q_i,q_{i+1} \in [0,L]$。  

改成判断 $\forall i \in [0,n],q_{i+1}-q_i<C \land 0 \leq q_i \land q_{i+1} \leq L$。  

然后考虑把相邻的 $q_{i+1}-q_i$ 处理掉。  
可以变成 $q_{x+1}-q_x=\min_{(p_i,i)<(p_j,j) } p_j-p_i$。  
然后显然 $\min$ 也可以换成 $\exists$。

以 $i$ 为第二关键字比较麻烦，考虑直接处理重点。  
只考虑 $p_j>p_i$ 的点，相当于把一段 $0$ 都变成了右边第一个非 $0$ 值。  
然后就出现一个 corner 是 $p_i=L$，再加入一个虚点 $L+x$，只需要让 $x \in (0,C)$ 即可。  

于是就可以计算每个时刻的 $s=\sum_{i \in [0,n]}[p_i \in [0,L]\land \exists p_j \in (p_i,p_i+C) ]$ 和 $c=\sum_{i \in [0,n]}[p_i \in [0,L]]$。   
如果 $s=c$ 答案为 `N`，否则为 `Y`。

考虑枚举每一个 $i \in [0,n]$，计算出 $p_i \in [0,L]  \land \exists p_j>p_i \land p_j-p_i <C$ 的所有时间段。  
先求出 $p_i \in [0,L]$ 的时间段 $[lt,rt]$。  
对 $[lt,rt]$ 的 $c$ 做区间加 $1$。  
枚举每一个 $j$，$p_j>p_i \land p_j-p_i <C$ 显然是一个时间段 $[l,r]$，
由于两个边界点 $0,L$ 的存在，不用判断 $p_j$ 是否在 $[0,L]$ 内。 
 
上面需要求解 $kx+b \in [l,r]$ 的不等式，稍微有一些细节。  
需要特判 $k=0$，处理 $k<0$ 和一些取整。

把解出来的 $[l,r]$ 与 $[lt,rt]$ 取交然后对时间轴做一次区间加即可，可以差分实现。   

然后扫描一下，显然只有 $O(n)$ 段，如果这一段的值 $>0$ 就把这一段的 $s$ 加一。

最后双指针就可以求出来 $s$ 和 $c$。

时间复杂度 $O(n^2\log n+T)$，空间复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=1005;
const ll V=1e9;
int n,q;
ll C,L;
#define fi first
#define se second
pair <ll,int> tmp[N<<2],a[N*N*4],ti[N*2];
int cnt,tot,tim;
void add(ll l,ll r){if(l<=r) tmp[++cnt]={l,1},tmp[++cnt]={r+1,-1};}
void Add(ll l,ll r){if(l<=r) a[++tot]={l,1},a[++tot]={r+1,-1};}
ll fl(ll x,ll y){
	if(x<0) x=-x,y=-y;
	return y<0?-((x-y-1)/-y):x/y;
}
ll ce(ll x,ll y){
	if(x<0) x=-x,y=-y;
	return y<0?-(x/-y):(x+y-1)/y;
}
void get(ll k,ll b,ll &l,ll &r,ll le,ll ri){
	if(!k) le<=b&&b<=ri?(l=0,r=V):(l=V+1,r=-1);
	else if(k>0) l=ce(le-b,k),r=fl(ri-b,k);
	else l=ce(ri-b,k),r=fl(le-b,k);
	l=max(l,0ll),r=min(r,V);
}
ll x[N],v[N],k[N],b[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>C>>L;
	rep(i,1,n) cin>>x[i]>>v[i];
	x[0]=0,v[0]=0;
	x[n+1]=L,v[n+1]=0;
	x[n+2]=L+C-1,v[n+2]=0;
	rep(i,0,n){
		ll lt,rt;
		get(v[i],x[i],lt,rt,0,L);
		if(lt<=rt) ti[++tim]={lt,1},ti[++tim]={rt+1,-1};
		rep(j,0,n+2) k[j]=v[j]-v[i],b[j]=x[j]-x[i];
		cnt=0;
		rep(j,0,n+2) if(j!=i){
			ll l,r;
			get(k[j],b[j],l,r,1,C-1);
			add(max(l,lt),min(r,rt));
		}
		sort(tmp+1,tmp+cnt+1);
		ll s=0,beg=V+1;
		rep(j,1,cnt){
			ll ps=s;
			while(j<cnt&&tmp[j+1].fi==tmp[j].fi) s+=tmp[j++].se;
			s+=tmp[j].se;
			if(s&&!ps) beg=tmp[j].fi;
			if(!s&&ps) Add(max(lt,beg),min(tmp[j].fi-1,rt));  
		}
		if(beg!=V+1&&s) Add(max(beg,lt),rt);
	}
	sort(a+1,a+tot+1);
	sort(ti+1,ti+tim+1);
	cin>>q;
	for(ll t,i=1,j=1,s=0,c=0;q--;cout<<(s==c?"N\n":"Y\n")){
		cin>>t;
		for(;i<=tot&&a[i].fi<=t;) s+=a[i++].se;
		for(;j<=tim&&ti[j].fi<=t;) c+=ti[j++].se;
	}
	return 0;
}
```
