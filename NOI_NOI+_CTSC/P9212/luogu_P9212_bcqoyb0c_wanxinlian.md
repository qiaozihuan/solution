首先将区间查询改为前缀查询，那么可以离线后扫描线做。

考虑再对问题进行转换，由题意不难看出应在模 $m$ 的意义下计数，将 $x,y\mod m$ 后进行如下分类讨论：
1. $x=y$ 答案一定为零
2. $x<y$ 要检索的值域应是两段区间的并 $[0,m-y)\cup[m-x,m)$
3. $x>y$ 要检索的值域是 $[m-x,m-y)$

观察一下，后两种情况都是再求左右端点为 $m-x,m-y$ 且左闭右开的区间。这样的区间一共有 $\lfloor\frac{n}{m}\rfloor$ 个。考虑根号分治，取阈值 $B$。

当 $m\leq B$ 时，这样两两不同的 $m$ 最多只有 $B$ 个。直接开桶存，由于查询的区间长度也不超过 $m$ 所以直接暴力查询。

当 $m>B$ 时，直接维护整个值域的情况，再单个单个的区间询问，平衡一下使用修改 $O(B)$ 查询 $O(1)$ 的分块维护。单次修改 $O(B)$，单次查询 $O(\frac{n}{B})$。

阈值取 $\sqrt{n}$ 可做到 $(n+q)\sqrt{n}$。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5e5+5,B=316;

bool st;
int n,s,tot;
int a[N],cnt[B+5][B+5];
int pre[B+5][B+5];
int sum[B+5],suff[B+5][B+5];
struct op{int l,r,x,y,m,res;}q[N];
vector<pair<int,int> > g[N];
inline int get_sum(int l,int r) {
	if(l>r) return 0;
	int bell=(l+B-1)/B,belr=(r+B-1)/B;
	int x=l-(bell-1)*B,y=r-(belr-1)*B;
	return suff[bell][x]+pre[belr][y]+sum[belr-1]-sum[bell];
}
bool ed;

signed main() {
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cerr<<1.0*abs(&ed-&st)/1024/1024<<'\n';
	cin>>n>>s;tot=(1e5+B-1)/B;
	for(int i=1;i<=n;i++) {
		cin>>a[i];
	}
	for(int i=1;i<=s;i++) {
		int l,r,x,y,m;
		cin>>l>>r>>x>>y>>m;
		g[l-1].push_back({i,-1});
		g[r].push_back({i,1});
		q[i]={l,r,x,y,m};
	}
	for(int i=1;i<=n;i++) {
		for(int j=1;j<=B;j++) cnt[j][a[i]%j]++;
		int bel=(a[i]+B-1)/B,x=a[i]-B*(bel-1);
		for(int j=1;j<=x;j++) suff[bel][j]++;
		for(int j=x;j<=B;j++) pre[bel][j]++;
		for(int j=bel;j<=tot;j++) sum[j]++;
		for(int j=0;j<g[i].size();j++) {
			int id=g[i][j].first;
			op temp=q[id];
			int l=temp.m-temp.x%temp.m,r=temp.m-temp.y%temp.m;if(l>r) swap(l,r);
			if(temp.m<=B) {
				for(int k=l;k<r;k++) q[id].res+=g[i][j].second*cnt[temp.m][k];
			}else {
				for(int k=1;k<=(1e5+temp.m-1)/temp.m;k++) {
					int ll=l+(k-1)*temp.m,rr=min(100000,r-1+(k-1)*temp.m);
					q[id].res+=g[i][j].second*get_sum(ll,rr);
				}
			}
		}
	}
	for(int i=1;i<=s;i++) {
		int l,r,x,y,m;
		l=q[i].l,r=q[i].r,x=q[i].x,y=q[i].y,m=q[i].m;
		if(x%m==y%m) cout<<0<<'\n';
		else {
			if(x%m<y%m) q[i].res=r-l+1-q[i].res; 
			cout<<q[i].res<<'\n';
		}
	}
	return 0;
}
```
