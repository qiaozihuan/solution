## P3953 [NOIP2017] 逛公园

### 题目大意
设 $1$ 到 $N$ 的最短路长度为 $D$，求 $1$ 到 $N$ 路径中，长度不超过 $D+K$ 的路径数量。若无穷条输出 `-1`。
### 解题思路
#### 测试点 1,2,7
这 3 个测试点满足 $K=0$。

即求 $1$ 到 $N$ 的最短路径数量。注意要统计是否有 $0$ 环。
#### 测试点 3,4,5,6
考虑设计 dp 状态：$f_{u,t}$ 表示从 $1$ 到 $u$ 的路径，长度为 $t$ 的路径条数。

考虑记忆化搜索，若在访问期间发现访问到了同一个状态，并且该状态还没有计算完成，那么有无穷解，输出 `-1`。否则我们列出转移：$f_{u,t}\to f_{v,t+edge_{u,v}}$。其中 $edge_{u,v}$ 表示 $u\to v$ 的边权。

答案即为 $\sum_{i=D}^{D+K} f_{N,i}$。

这样时间复杂度和空间复杂度都是 $O((D+K)\times N)$。
#### 测试点 8
考虑将上面的 dp 进行优化。

注意到真正有用的状态满足 $t\geq dst_u$，其中 $dst_u$ 表示 $1$ 到 $u$ 的最短路。

于是我们可以将状态优化至：$g_{u,t}$ 表示从 $1$ 到 $u$ 的路径，长度为 $t+dst_u$ 的路径条数。转移改写为：$g_{u,t}\to f_{v,t+dst_u+edge_{u,v}-dst_v}$。

我们发现这样空间复杂度和时间复杂度仍然爆炸。

由不等式 $dst_u+edge_{u,v}\geq dst_v$ 知，$t+dst_u+edge_{u,v}-dst_v\geq t$，我们可以得到 $t\leq K$，否则越变越大的 $t$ 最终会超过 $K$，导致无法产生贡献。

于是我们得到了时空复杂度 $O(NK)$ 的算法。

#### 测试点 9,10
考虑判断无穷解。

我们发现在开头跑一遍 `F(1,0)` 即可。

如果有 $0$ 环，如果这个环包含 $1$，在第一遍就会跑出来。否则在后续过程中显然一定会跑出来。

实现的时候可以考虑在反图上逆序产生贡献，累加 `F(n,i)` 的和。
### 代码
总时间复杂度： $O(TNK)$。记得多测清空！
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for(register ll i=(l);i<=(r);++i)
#define Rep(i,l,r) for(register ll i=(r);i>=(l);--i)
#define all(x) x.begin(),x.end()
#define Set(x,y) memset(x,y,sizeof(x))
#define Cpy(x,y) memcpy(x,y,sizeof(x))
#define cll const long long
using namespace std;
template<class T>
void death(T s){cout<<s<<endl;exit(0);}
cll N=100009;
ll n,m,k,dst[N],P,f[N][55]; bool fail,ok[N],inq[N][55];
#define PLL pair<ll,ll>
#define fi first
#define sc second
vector<PLL> to[N],frm[N];
void Dijkstra(){
	Set(dst,0x3f);Set(ok,0);
	priority_queue<PLL,vector<PLL>,greater<PLL> >q;
	dst[1]=0;
	q.push({0,1}); 
	while(!q.empty()){
		ll u=q.top().sc; q.pop();
		if(ok[u])continue;
		ok[u]=1;
		for(ll i=0;i<to[u].size();++i) {
			ll v=to[u][i].fi,cost=to[u][i].sc;
			if(dst[v]<=dst[u]+cost)continue;
			dst[v]=dst[u]+cost;
			q.push({dst[v],v});
		} 
	} 
} 
ll F(ll u,ll k){
    if(k<0) return 0;
    if(k>50)return 0;
    if(inq[u][k]){fail=1; return 0;}
    if(f[u][k]) return f[u][k];
    inq[u][k]=1; ll ans=0;
    for(ll i=0;i<frm[u].size();i++){
    	ll v=frm[u][i].fi,w=frm[u][i].sc;  
    	(ans+=F(v,dst[u]-dst[v]+k-w))%=P;
        if(fail) return 0;
    }
    inq[u][k]=0;
    return f[u][k]=ans;
}
void niam(){
	Set(f,0),Set(inq,0);fail=0;
	rep(i,1,n)to[i].clear(),frm[i].clear(); n=m=k=P=0;
}
void mian(){
	cin>>n>>m>>k>>P;
	rep(i,1,m){
		ll u,v,w;cin>>u>>v>>w;
		to[u].push_back(make_pair(v,w));
		frm[v].push_back(make_pair(u,w));
	}
	Dijkstra(); 
	F(1,0); f[1][0]=1;
	ll ans=0; 
	rep(i,0,k)(ans+=F(n,i))%=P; 
	cout<<(fail?-1:ans)<<endl;
	niam();
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);//不加好像会 TLE？
	ll T;
	cin>>T;
	while(T--)mian();
	return 0;
}
```
