不难想到一个平方 DP：设 $f_{i,j}$ 表示到第 $i$ 个士兵，还有 $j$ 个攻击区间还能向右延展的最大答案。发现这个状态有很多位对当前位置答案没有影响，而后续影响显然可以在后面的点处理。尝试干掉第二维。

若一个位置 $b_i>0$，则我们希望它被选上，即 $j\ge a_i$；反之，我们希望 $j < a_i$。$f_i$ 向 $f_{i+1}$ 转移时，要么 $j$ 维持原状，要么变成 $a_i$ 或 $a_i -1$ 来让当前位置优。重新定义状态，设 $f_i$ 表示处理到第 $i$ 个位置，且第 $i$ 个位置需要变化可延展区间数量才能优的最大答案。设其未显式设出的 $j$ 为 $c_i=a_i - [b_i < 0]$ ，容易得到转移：

$$

f_i= \max (f_j + \max(0,b_i) - m \max(0,c_i - c_j) + \sum_{k=j+1}^{k<i}(b_k [a_k \le c_j]) \; )

$$

离散化，以 $c$ 为下标开两棵线段树即可维护。

```cpp
/*

		2026.2.5

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pb push_back
#define RG register
using namespace std;
const int MAXN=5000005,inf=0x3f3f3f3f3f3f3f3f;
int n,tn,m,a[MAXN],b[MAXN],c[MAXN],f[MAXN],fs[MAXN];
struct sg{
	struct node{
		int l,r,w,d;
	}tree[MAXN*4];
	void build(int x,int l,int r){
		tree[x].l=l,tree[x].r=r;tree[x].w=-inf,tree[x].d=0;
		if(tree[x].l==tree[x].r)return ;
		int mid=(l+r)>>1;
		build(x*2,l,mid);build(x*2+1,mid+1,r);
	}
	void down(int x){
		tree[x*2].w+=tree[x].d,tree[x*2+1].w+=tree[x].d;
		tree[x*2].d+=tree[x].d,tree[x*2+1].d+=tree[x].d;
		tree[x].d=0;
	}
	void add(int x,int l,int r,int t){
		if(tree[x].l>=l&&tree[x].r<=r){tree[x].w+=t,tree[x].d+=t;return ;}
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)add(x*2,l,r,t);
		if(r>mid)add(x*2+1,l,r,t);
		tree[x].w=max(tree[x*2].w,tree[x*2+1].w);
	}
	void change(int x,int l,int t){
		if(tree[x].l==tree[x].r){tree[x].w=max(tree[x].w,t);return ;}
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1;
		if(l<=mid)change(x*2,l,t);else change(x*2+1,l,t);
		tree[x].w=max(tree[x*2].w,tree[x*2+1].w);
	}
	int ask(int x,int l,int r){
		if(tree[x].l>=l&&tree[x].r<=r)return tree[x].w;
		if(tree[x].d)down(x);
		int mid=(tree[x].l+tree[x].r)>>1,ans=-inf;
		if(l<=mid)ans=max(ans,ask(x*2,l,r));
		if(r>mid)ans=max(ans,ask(x*2+1,l,r));
		return ans;
	}
}tr1,tr2;
int gt(int x){return lower_bound(fs+1,fs+1+tn,x)-fs;}
void solve(){
	cin>>n>>m;tn=0;fs[++tn]=0;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		fs[++tn]=a[i],fs[++tn]=a[i]-1;
	}
	sort(fs+1,fs+1+tn);tn=unique(fs+1,fs+1+tn)-(fs+1);
	for(int i=1,t;i<=n;i++)t=a[i],a[i]=gt(t),c[i]=gt(t-(b[i]<0));
	a[0]=c[0]=1;
	tr1.build(1,1,tn),tr2.build(1,1,tn);
	f[0]=0;tr1.change(1,1,0),tr2.change(1,1,0);
	for(int i=1;i<=n;i++){
		f[i]=max(-m*fs[c[i]]+tr1.ask(1,1,c[i]),tr2.ask(1,c[i],tn));
		tr1.change(1,c[i],f[i]+m*fs[c[i]]),tr2.change(1,c[i],f[i]);
		tr1.add(1,a[i],tn,b[i]);tr2.add(1,a[i],tn,b[i]);
	}
	cout<<tr2.ask(1,1,tn)<<"\n";
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
