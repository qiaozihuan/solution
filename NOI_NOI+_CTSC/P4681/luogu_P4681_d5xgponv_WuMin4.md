## 思路

一个数平方取模若干次后一定会进入循环，并且对于一个模数，我们可以确定每个数进入循环的最多次数和循环节长度。当然这可以使用数学方法求出，但是打表显然更简单。

通过打表可得，对于题目中的所有模数，每个数最多进行 $11$ 次操作后一定会进入长度不超过 $60$ 的循环节。

当一个数未进入循环时，我们可以使用树状数组维护区间和。修改时直接遍历区间暴力修改，但是直接遍历会超时，于是我们可以使用 `set` 维护所有未进入循环的数。此时每个数最多只会被遍历 $11$ 遍。

当一个数进入循环时，把这个数加入线段树，考虑使用线段树维护一段区间整体被平方 $x$ 次后的区间和 $nxt_{x,u}$ 和一个平方次数的标记 $lz_u$，可以发现 $nxt_{0,u}$（我的代码中是 $nxt_{1,u}$）即为区间和。上传对每个 $x$ 将左右子树的区间和加起来，下传时将 $nxt_{x,u}$ 循环左移 $lz_u$ 位即可。

## 代码

```cpp
#include <bits/stdc++.h>
#define ls (u<<1)
#define rs ((u<<1)|1)
using namespace std;
int fpow(int x,int y,int p){
	int res=1,t=x;
	while(y){
		if(y&1) res=(res*t)%p;
		t=(t*t)%p,y>>=1;
	}
	return res;
}
int n,m,md,bs=1,val[100005],cnt[100005];
int nxt[61][400005],tmp[61],lz[400005];
int C[100005];
void ADD(int x,int v){
	while(x<=n)
		C[x]=C[x]+v,x+=(x&-x);
}
int QU(int x){
	int res=0;
	while(x) res=res+C[x],x-=(x&-x);
	return res;
}
void push_up(int u){
	for(int i=1;i<=bs;i++)
		nxt[i][u]=nxt[i][ls]+nxt[i][rs];
}
void lz_tag(int u,int v){
	lz[u]=(lz[u]+v-1)%bs+1;
	for(int i=1;i<=v;i++)
		tmp[i]=nxt[i][u];
	for(int i=1;i<=bs-v;i++)
		nxt[i][u]=nxt[i+v][u];
	for(int i=bs-v+1;i<=bs;i++)
		nxt[i][u]=tmp[i-bs+v];
}
void push_down(int u){
	if(lz[u]){
		lz_tag(ls,lz[u]);
		lz_tag(rs,lz[u]);
		lz[u]=0;
	}
}
void anew(int u,int l,int r,int x,int v){
	if(l==r){
		int xx=v;
		for(int i=1;i<=bs;i++)
			nxt[i][u]=xx,xx=1ll*xx*xx%md;
		return;
	}
	push_down(u);
	int mid=(l+r)/2;
	if(x<=mid) anew(ls,l,mid,x,v);
	else anew(rs,mid+1,r,x,v);
	push_up(u);
}
void add(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y){
		lz_tag(u,1);
		return;
	}
	push_down(u);
	int mid=(l+r)/2;
	if(x<=mid) add(ls,l,mid,x,y);
	if(mid<y) add(rs,mid+1,r,x,y);
	push_up(u);
}
int qu(int u,int l,int r,int x,int y){
	if(x<=l&&r<=y)
		return nxt[1][u];
	push_down(u);
	int mid=(l+r)/2,res=0;
	if(x<=mid)
		res=res+qu(ls,l,mid,x,y);
	if(mid<y)
		res=res+qu(rs,mid+1,r,x,y);
	return res;
}
map<int,int> lp;
set<int> s;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>n>>m>>md;
	for(int i=1;i<=n;i++){
		cin>>val[i],ADD(i,val[i]);
		lp.clear();
		int c=0,x=val[i];
		while(!lp[x]){
			lp[x]=++c;
			x=1ll*x*x%md;
		}
		bs=lcm(bs,c+1-lp[x]);
		s.insert(i);
	}
	while(m--){
		int op,l,r;
		cin>>op>>l>>r;
		if(op==1){
			add(1,1,n,l,r);
			auto L=s.lower_bound(l),R=s.upper_bound(r);
			vector<int> del;
			for(auto it=L;it!=R;it++){
				int i=*it;
				if(i>=l){
					cnt[i]++;
					ADD(i,-val[i]);
					val[i]=1ll*val[i]*val[i]%md;
					ADD(i,val[i]);
					if(cnt[i]==11){
						ADD(i,-val[i]);
						anew(1,1,n,i,val[i]);
						val[i]=0;
						del.push_back(i);
					}
				}
			}
			for(int v:del)
				s.erase(v);
		}
		else{
			cout<<QU(r)-QU(l-1)+qu(1,1,n,l,r)<<"\n";
		}
	}
	return 0;
}
```
