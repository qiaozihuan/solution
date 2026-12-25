解法 1：

观察到一个简单的性质：$\gcd(a_i),\gcd(a_i,a_{i+1}),\dots,\gcd(a_i,a_{i+1},\dots,a_n)$ 中只有 $O(\log V)$（$V$ 为值域）种不同的值。于是可以暴力 $O(\log^2V)$ 维护。

考虑 $\max$，显然可以用单调栈+线段树解决。

于是总复杂度是 $O(n(\log^2V+\log n))$。

---

解法 2：

考虑建出笛卡尔树。于是我们要对每个子树维护上面所说的 $O(\log V)$ 个值。合并是 $O(\log^2V)$ 的，而统计答案时需要枚举左右端点分别在哪里，暴力可以 $O(\log^3V)$，适当优化可以 $O(\log^2V)$。

---

只写了解法 1 的代码。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
struct sgt{
	int f[1000005],lzt[1000005];
	void pushdown(int i,int l,int r){
		(f[i*2]+=lzt[i]*(mid-l+1))%=mod;
		(lzt[i*2]+=lzt[i])%=mod;
		(f[i*2+1]+=lzt[i]*(r-mid))%=mod;
		(lzt[i*2+1]+=lzt[i])%=mod;
		lzt[i]=0; 
	}
	void change(int i,int l,int r,int ql,int qr,int cg){
		if(ql<=l&&r<=qr){
			(lzt[i]+=cg)%=mod;
			(f[i]+=(r-l+1)*cg)%=mod;
			return ;
		}
		pushdown(i,l,r);
		if(ql<=mid) change(i*2,l,mid,ql,qr,cg);
		if(qr>mid) change(i*2+1,mid+1,r,ql,qr,cg);
		f[i]=(f[i*2]+f[i*2+1])%mod;
	}
	int qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(ql>r||qr<l) return 0;
		pushdown(i,l,r);
		return (qry(i*2,l,mid,ql,qr)+qry(i*2+1,mid+1,r,ql,qr))%mod;
	}
}tree;
int smax[200005],pmax[200005],top1;
int lpos[200005],rpos[200005],rg[200005],top2;
signed main(){
	int n; cin>>n;
	int a[n+1],ans=0; for(int i=1;i<=n;i++) cin>>a[i];
	pmax[0]=n+1;
	for(int i=n;i>=1;i--){
		while((top1)&&(smax[top1]<a[i])){
			tree.change(1,1,n,pmax[top1],pmax[top1-1]-1,a[i]-smax[top1]);
			top1--;
		}
		smax[++top1]=a[i],pmax[top1]=i;
		tree.change(1,1,n,i,i,a[i]);
		top2++; lpos[top2]=rpos[top2]=i,rg[top2]=a[i];
		for(int j=1;j<=top2;j++) rg[j]=__gcd(rg[j],a[i]);
		int top3=0;
		for(int j=1;j<=top2;j++){
			if(rg[j]!=rg[top3]){
				rg[++top3]=rg[j];
				lpos[top3]=lpos[j];
				rpos[top3]=rpos[j];
			}
			else{
				lpos[top3]=lpos[j];
			}
		}
		top2=top3;
		for(int j=1;j<=top2;j++){
			(ans+=tree.qry(1,1,n,lpos[j],rpos[j])*rg[j])%=mod;
		}
	}
	cout<<ans;
	return 0;
} 
```
