$ans_u$ 表示只考虑 $u$ 子树的答案。

$f_{u,j}$ 表示 $u$ 子树中 $u$ 处于一个以 $u$ 为根 $j$ 满二叉树中的方案数。

$g_{u,j}$ 表示 $u$ 子树中，需要 $u$ 的父亲给 $u$ 一个以 $fa_u$ 为根的 $j$ 满二叉树的方案数。

$f_{u,j}$ 的计算是简单的，只需要从子节点中选出两个 $f_{v,j-1}$ 拼凑，剩余全部割掉，按 $ans_v$ 计算。

$g_{u,j}$ 分两种讨论，一种是 $g_{v,j+1}f_{w,j}$，$v,w$ 分别为两个不同子节点；一种是 $f_{v,j}$ 直接形成。注意剩余依然要全部割掉按 $ans_v$ 计算。

$ans_u$ 可以直接由 $f_{u,j}$ 拿过来，也可以由 $g_{v,j}f_{x,j-1}f_{y,j-1}$ 拿来，其中 $v,x,y$ 都是 $u$ 的儿子。

记 $sum=\prod_{v\in \text{son}_u}ans_v$。

$$f_{u,j}=sum\sum_{v,w\in \text{son}_u,v<w}\frac{f_{v,j-1}f_{w,j-1}}{ans_vans_w}$$

$$g_{u,j}=sum\sum_{v,w\in \text{son}_u,v\not=w}\frac{g_{v,j+1}f_{w,j-1}}{ans_vans_w}+sum\sum_{v\in\text{son}_u}\frac{f_{v,j}}{ans_v}$$

$$ans_u=\sum_{j}f_{u,j}+sum\sum_j\sum_{v,x,y\in \text{son}_u,v\not=x,v\not=y,x<y}\frac{g_{v,j}f_{x,j-1}f_{y,j-1}}{ans_vans_xans_y}$$

实现 $O(n\log n)$ 的 dp 是简单的。为避免思考以及 $ans_u=0$ 的情况，笔者直接分别对前后缀 dp 后再合并，就不用算逆元了。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pb push_back
using namespace std;
const int N=1e5+5,K=19,P=1e9+7;
struct Int{
    const ll Q=18446743944;
    int x;Int(){x=0;}Int(int a){x=a;}
    int mod(ll x){return x-((__int128(x)*Q)>>64)*P;}
    Int operator-(){return Int(x>0?P-x:0);}
    Int&operator=(const Int b){x=b.x;return*this;}
    Int&operator=(const int b){(x=b)<0?x+=P:0;return*this;}
    Int operator+(const int b){return Int(x+b>=P?x+b-P:x+b);}
    Int operator-(const int b){return Int(x-b<0?x-b+P:x-b);}
    Int operator*(const int b){return mod((ll)x*b);}
    Int operator+(const Int b){return Int(x+b.x>=P?x+b.x-P:x+b.x);}
    Int operator-(const Int b){return Int(x-b.x<0?x-b.x+P:x-b.x);}
    Int operator*(const Int b){return mod((ll)x*b.x);}
    Int&operator+=(const int b){(x+=b)>=P?x-=P:0;return*this;}
    Int&operator-=(const int b){(x-=b)<0?x+=P:0;return*this;}
    Int&operator*=(const int b){x=mod((ll)x*b);return*this;}
    Int&operator+=(const Int b){(x+=b.x)>=P?x-=P:0;return*this;}
    Int&operator-=(const Int b){(x-=b.x)<0?x+=P:0;return*this;}
    Int&operator*=(const Int b){x=mod((ll)x*b.x);return*this;}
    friend istream&operator>>(istream&is,Int&b){is>>b.x;return is;}
    friend ostream&operator<<(ostream&os,const Int&b){os<<b.x;return os;}
}f[N][K],g[N][K],p[N][K][3],q[N][K][3],ans[N];
int T,n,a[N];
vector<int> e[N];
void dfs(int u,int fa){
    int m=0;
	f[u][0]=1;
	for(int v:e[u])if(v!=fa)dfs(v,u);
	for(int v:e[u])if(v!=fa)f[u][0]*=ans[a[++m]=v];
	for(int j=0;j<K;++j)
		p[0][j][0]=q[m+1][j][0]=1;
	for(int i=1;i<=m;++i)
		for(int j=0;j<K;++j)
			p[i][j][0]=p[i-1][j][0]*ans[a[i]],
			p[i][j][1]=p[i-1][j][1]*ans[a[i]]+p[i-1][j][0]*f[a[i]][j],
			p[i][j][2]=p[i-1][j][2]*ans[a[i]]+p[i-1][j][1]*f[a[i]][j];
	for(int i=m;i>=1;--i)
		for(int j=0;j<K;++j)
			q[i][j][0]=q[i+1][j][0]*ans[a[i]],
			q[i][j][1]=q[i+1][j][1]*ans[a[i]]+q[i+1][j][0]*f[a[i]][j],
			q[i][j][2]=q[i+1][j][2]*ans[a[i]]+q[i+1][j][1]*f[a[i]][j];
	ans[u]=f[u][0];
	for(int j=1;j<K;++j)
		ans[u]+=(f[u][j]=p[m][j-1][2]);
	for(int i=1;i<=m;++i){
		for(int j=0;j<K;++j)
			g[u][j]+=f[a[i]][j]*p[i-1][j][0]*q[i+1][j][0],
			g[u][j]+=g[a[i]][j+1]*(p[i-1][j][1]*q[i+1][j][0]+p[i-1][j][0]*q[i+1][j][1]),
			ans[u]+= g[a[i]][j+1]*(p[i-1][j][2]*q[i+1][j][0]+p[i-1][j][0]*q[i+1][j][2]+p[i-1][j][1]*q[i+1][j][1]);
		ans[u]+=g[a[i]][0]*p[i-1][0][0]*q[i+1][0][0];
	}
	for(int i=0;i<=m+1;++i)
		for(int j=0;j<K;++j)
			for(int k=0;k<3;++k)
				p[i][j][k]=q[i][j][k]=0;
}void solve(){
    cin>>n;
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,e[u].pb(v),e[v].pb(u);
	dfs(1,0);
	cout<<ans[1]<<'\n';
	for(int i=1;i<=n;++i){
		for(int j=0;j<K;++j)
			f[i][j]=g[i][j]=0;
		ans[i]=0,e[i].clear();
	}
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
