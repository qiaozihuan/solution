第三次遇到这玩意了。

考虑维护答案 $x$，初始为 $1$。每次对于一个还没使用的数 $t\le x$，因为 $0\sim x-1$ 都能表示，于是得到 $0\sim x+t-1$ 都能表示，于是 $x$ 更新为 $x+t$，并标记使用 $t$。一直下去直到找不到，此时的 $x$ 即为答案。

着看着不太好维护，考虑找性质。

重要性质：存在 $c$，满足最后某个数被标记当且仅当 $t\le 2^c$。

证明：设最大选择的数为 $g$，则此时 $x\ge 2g$，如果上述结论不成立，则有 $p$ 满足 $p\le 2^c$，并且 $g>2^{c-1}$，$x\ge2^c$，容易看出 $p$ 必须选了。

于是乎结论成立。

一个想法就是按照 $t$ 在哪个 $c$ 满足 $2^{c-1}<t\le2^c$ 之内，我们从小到大枚举 $c$，如果当前的 $x$ 能吞下 $2^{c-1}+1$ 以上的最小值，那么就能取到 $c$，$x$ 改为 $2^c$ 以内所有数和加一，否则直接报告 $x$。

$O(\log V)$ 颗线段树维护即可。

时间复杂度 $O(n\log n\log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl "\n"
struct st{
	int l,r;
	int sum,mi;
};
int n;
struct seg{
	st f[800009];
	int T,P;
	void pushup(int t){
		if(f[t].l!=f[t].r){
			f[t].sum=f[2*t].sum+f[2*t+1].sum;
			f[t].mi=min(f[2*t].mi,f[2*t+1].mi);
		}
	}
	void build(int t,int l,int r){
		f[t].l=l,f[t].r=r;
		f[t].sum=0,f[t].mi=1e9+7;
		if(l==r){
			return;
		}
		int mid;
		mid=f[t].l+f[t].r;
		mid>>=1;
		build(2*t,l,mid),build(2*t+1,mid+1,r);
		pushup(t);
	}
	void cg(int t,int k,int x){
		if(f[t].l==f[t].r){
			f[t].sum=(x<=P?x:0ll);
			f[t].mi=(x<=P&&x>T?x:1000000007ll);
			return;
		}
		int mid;
		mid=f[t].l+f[t].r;
		mid>>=1;
		if(k<=mid)
		cg(2*t,k,x);
		else
		cg(2*t+1,k,x);
		pushup(t);
	}
	int querymi(int t,int l,int r){
		if(f[t].l==l&&f[t].r==r){
			return f[t].mi;
		}
		int mid;
		mid=f[t].l+f[t].r;
		mid>>=1;
		if(r<=mid){
			return querymi(2*t,l,r);
		}else if(l>mid){
			return querymi(2*t+1,l,r);
		}else{
			return min(querymi(2*t,l,mid),querymi(2*t+1,mid+1,r));
		}
	}
	int querysum(int t,int l,int r){
		if(f[t].l==l&&f[t].r==r){
			return f[t].sum;
		}
		int mid;
		mid=f[t].l+f[t].r;
		mid>>=1;
		if(r<=mid){
			return querysum(2*t,l,r);
		}else if(l>mid){
			return querysum(2*t+1,l,r);
		}else{
			return querysum(2*t,l,mid)+querysum(2*t+1,mid+1,r);
		}
	}
}f[20];
signed main(){
	f[0].T=0;
	for(int i=1;i<20;i++)f[i].T=(1<<(i-1));
	for(int i=0;i<20;i++)f[i].P=(1<<i);
	
	int n,q;
	cin>>n>>q;
	for(int i=0;i<20;i++)f[i].build(1,1,n);
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		for(int j=0;j<20;j++)f[j].cg(1,i,x);
	}
	while(q--){
		int op;
		cin>>op;
		if(op==1){
			int k,x;
			cin>>k>>x;
			for(int i=0;i<20;i++)f[i].cg(1,k,x);
		}else{
			int l,r;
			cin>>l>>r;
			int ans;
			ans=1;
			for(int i=0;i<20;i++){
				int w;
				w=f[i].querymi(1,l,r);
				if(w<=ans){
					ans=f[i].querysum(1,l,r)+1;
				}
			}
			cout<<ans<<endl;
		}
	}
	return 0;
}
```
