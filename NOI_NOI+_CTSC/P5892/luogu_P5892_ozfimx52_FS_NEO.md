决策单调性练手题。

------------------

显然行走时至多折一次，于是我们将路径拆成两个部分，覆盖了两次的路径，以及覆盖了一次的路径。两段路径分居出发点量两侧。

设 $f_i$ 表示游玩 $i$ 天收获的最大价值，假如其中 $j$ 天用于走路，则收益就是覆盖区间内前 $i-j$ 大的点权值和。这个 DP 满足决策单调性，下面给出简要证明。

设 $f_i$ 最优时覆盖到的端点为 $x$，则显然 $x$ 被游览了，否则不应浪费时间走到 $x$。对于 $f_{i+1}$，假设其最远的最优端点 $y < x$，则可将 $f_i$ 决策点也调整到 $y$，选择 $f_{i+1}$ 所选择的最小与次小点，由于 $f_{i+1}$ 的最优性，我们发现 $f_i' > f_i$，矛盾，故 $f_{i+1}$ 必定存在等于或远于 $x$ 的最优决策端点。

区间前 $k$ 大和用主席树解决，代码需要仔细考虑细节：

```cpp
/*

		2025.9.18

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define ll long long
#define _int int
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
typedef pair<int,int>P;
const int MAXN=100005;const ll inf=0x3f3f3f3f3f3f3f3f;
_int n,m,t,a[MAXN],cnt,root[MAXN];
ll ans,f[250005][2],g[250005][2],b[MAXN];
struct node{
	_int l,r,w;
	ll s;
}tree[MAXN*50];
int neo(int x){tree[++cnt]=tree[x];return cnt;}
int add(int x,int l,int r,int tl,ll t){
	x=neo(x);
	if(l==r){
		tree[x].w+=t,tree[x].s+=t*b[l];
		return x;
	}
	int mid=(l+r)>>1;
	if(tl<=mid)tree[x].l=add(tree[x].l,l,mid,tl,t);
	else tree[x].r=add(tree[x].r,mid+1,r,tl,t);
	tree[x].w=tree[tree[x].l].w+tree[tree[x].r].w;
	tree[x].s=tree[tree[x].l].s+tree[tree[x].r].s;
	return x;
}
ll gt(int x,int y,int l,int r,int t){
	if(t<=0)return 0;
	if(l==r)return b[l]*min(t,tree[y].w-tree[x].w);
	int mid=(l+r)>>1;
	if(tree[tree[y].r].w-tree[tree[x].r].w<t)return tree[tree[y].r].s-tree[tree[x].r].s+gt(tree[x].l,tree[y].l,l,mid,t-tree[tree[y].r].w+tree[tree[x].r].w);
	else return gt(tree[x].r,tree[y].r,mid+1,r,t);
}
ll gt(int x,int m,ll op){
	m-=op*(x-t);
	if(m<0)return -inf;
	return gt(root[t-1+(op==2)],root[x],1,n,m);
}
void dp1(int l,int r,int tl,int tr,int op){
	if(l>r)return ;
	int mid=(l+r)>>1;
	int k=tl;ll ans=-inf;
	for(int i=tl;i<=tr;i++)if(gt(i,mid,op)>ans)ans=gt(i,mid,op),k=i;
	f[mid][op-1]=ans;
	dp1(l,mid-1,tl,k,op);
	dp1(mid+1,r,k,tr,op);
}
ll gt2(int x,int m,ll op){
	m-=op*(t-x);
	if(m<0)return -inf;
	return gt(root[x-1],root[t-(op==2)],1,n,m);
}
void dp2(int l,int r,int tl,int tr,ll op){
	if(l>r)return ;
	int mid=(l+r)>>1;
	int k=tl;ll ans=-inf;
	for(int i=tl;i<=tr;i++)if(gt2(i,mid,op)>=ans)ans=gt2(i,mid,op),k=i;
	g[mid][op-1]=ans;
	dp2(l,mid-1,k,tr,op);
	dp2(mid+1,r,tl,k,op);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	memset(f,-0x3f,sizeof(f));memset(g,-0x3f,sizeof(g));
	cin>>n>>t>>m;t++;
	for(int i=1;i<=n;i++)cin>>a[i],b[i]=a[i];
	sort(b+1,b+1+n);int tn=unique(b+1,b+1+n)-(b+1);for(int i=tn+1;i<=n;i++)b[i]=0;
	for(int i=1;i<=n;i++)a[i]=lower_bound(b+1,b+1+tn,a[i])-b;
	for(int i=1;i<=n;i++)root[i]=add(root[i-1],1,n,a[i],1);
	dp1(1,m,t,n,1);dp1(0,m,t,n,2);
	dp2(1,m,1,t,1);dp2(0,m,1,t,2);
	for(int i=0;i<=m;i++)ans=max(ans,max(f[i][0]+g[m-i][1],f[i][1]+g[m-i][0]));
	cout<<ans;
	return 0;
}
```
