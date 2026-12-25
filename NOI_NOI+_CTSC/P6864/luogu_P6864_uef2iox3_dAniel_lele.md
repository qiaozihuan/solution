考虑只有 $1$ 操作，不难发现操作 $x$ 次会变成连续 $x$ 个 `()` 拼接而成，其能够括号匹配的非空子串个数为 $\frac{x(x+1)}{2}$。

对于 $2$ 操作，我们不难发现会把整个序列分成两层，也就是说，里面的无法到外面使得其能匹配。于是要么被这个括号包含，要么区间包含这个括号，相当于下一层的区间。

也就是说，如果只有 $1,2$ 操作，我们可以简单维护目前本层有几个括号，记为 $cnt$。新加入一个 $1$ 操作就把 $cnt$ 加一然后把 $cnt$ 加入 $ans$，$2$ 操作就把 $cnt$ 变为 $1$，然后加入 $ans$。

考虑取消操作，首先这个操作将没有任何贡献，如果他是 $2$ 操作那么会合并两层。

考虑用线段树维护，每个点记录这个区间里面的答案，向左边/右边延伸的同层数量与区间长度。合并的时候只需要合并答案，加上中间的贡献，类似最大子段和地合并向左边/右边延伸的同层数量与区间长度即可。

对于最底层，有三类：$1,2$ 和被删除操作。$1$ 的话左右延伸均为 $1$，答案为 $1$，区间长度为 $1$，$2$ 的话左延伸为 $0$，右延伸为 $1$，答案为 $1$，区间长度为 $1$，被删除的话左右延伸，答案，区间长度均为 $0$。

总复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define mid ((l+r)>>1)
#define int long long
using namespace std;
int op[200005],pos[200005],sta[200005];
struct node{
	int tol,tor,tot,tag;
};
node merge(node x,node y){
	node ans;
	ans.tol=(x.tag?x.tol:x.tol+y.tol);
	ans.tor=(y.tag?y.tor:y.tor+x.tor);
	ans.tot=x.tot+y.tot+x.tor*y.tol;
	ans.tag=x.tag|y.tag;
	return ans;
}
struct sgt{
	node f[1000005];
	void change(int i,int l,int r,int pos){
		if(l==r){
			if(sta[l]) f[i].tol=f[i].tor=f[i].tot=f[i].tag=0;
			else{
				if(op[l]==1) f[i].tol=f[i].tor=f[i].tot=1,f[i].tag=0;
				if(op[l]==2) f[i].tor=f[i].tot=f[i].tag=1,f[i].tol=0;
			}
			return ;
		}
		if(pos<=mid) change(i*2,l,mid,pos);
		else change(i*2+1,mid+1,r,pos);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
}tree;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
	int n; cin>>n;
	for(int i=1;i<=n;i++){
		cin>>op[i];
		if(op[i]==3){
			cin>>pos[i];
			if(op[pos[i]]==3) pos[i]=pos[pos[i]];
		}
		else{
			pos[i]=i;
		}
	}
	op[0]=1;
	tree.change(1,0,n,0);
	for(int i=1;i<=n;i++){
		tree.change(1,0,n,pos[i]);
		sta[pos[i]]^=1;
		cout<<tree.f[1].tot<<"\n";
	}
	return 0;
}
```
