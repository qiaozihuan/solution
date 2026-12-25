Ynoi 中为数不多的小清新题。

第一眼看到这个题感觉这个操作十分抽象，考虑如何转化操作。

手模一下可以发现一个很有意思的事情：对于任意一个被操作过了的点 $x$，在整个操作序列中其恰好被操作 $a_x$ 次且其左右两边的点均不会被操作。

如何证明这个东西呢？因为将 $a_x,a_{x-1},a_{x+1}$ 同时减 $1$ 不会影响这三个数之间的**相对大小**，而你操作了一次 $x$，也就是说**当你操作时**必然有 $a_x>a_{x-1}$ 且 $a_x \ge a_{x+1}$。这样的话你操作其他的数只会让  $a_x$ 与 $a_{x-1}$ 和 $a_{x+1}$ 之间的差变得更大，而不可能让这两个数反超。

所以答案就是每次选出**最前面的最大值**，删除其以及其左右两边的数，最后将所有选出来的数求和。

然后我们意识到这个东西似乎可以合并，于是用线段树维护。那么现在的难点来到了如何合并两个区间。

对于区间 $[l,mid]$ 和区间 $[mid+1,r]$ 来说，这两个区间之间唯一的影响就是你不可以同时选择 $a_{mid}$ 和 $a_{mid+1}$。这种时候我们还需要维护某个区间**除去右端点**或者**除去左端点**或者**都除去**的答案。

于是我们可以考虑对于线段树上的每个节点记录 4 个值。意义如下
- $t_{cur,0}$ 表示 $cur$ 左右端点均未被除去的答案。
- $t_{cur,1}$ 表示 $cur$ 左端点被除去的答案。
- $t_{cur,2}$ 表示 $cur$ 右端点被除去的答案。
- $t_{cur,3}$ 表示 $cur$ 左右端点均被除去的答案。

然后分类讨论合并。合并的过程中我们还需要用到某种情况下左右端点是否被选择，再用两个数组 $f_{cur,0/1/2/3}$ 和 $F_{cur,0/1/2/3}$ 记录一下即可。

代码不到 2k，算是比较好写的了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,a[1000005],q;
struct Segmenttree{
	int t[1000005][4],l[1000005],r[1000005];
	bool f[1000005][4],F[1000005][4];
	void pushup(int cur){
		int mid=l[cur]+r[cur]>>1,lc=cur<<1,rc=cur<<1|1;
		if(a[mid]>=a[mid+1]){//第一种情况，a[mid]>=a[mid+1]
			if(F[lc][0]&&f[rc][0]) f[cur][0]=f[lc][0],F[cur][0]=F[rc][1],t[cur][0]=t[lc][0]+t[rc][1];
			else f[cur][0]=f[lc][0],F[cur][0]=F[rc][0],t[cur][0]=t[lc][0]+t[rc][0];
			if(F[lc][1]&&f[rc][0]) F[cur][1]=F[rc][1],t[cur][1]=t[lc][1]+t[rc][1];
			else F[cur][1]=F[rc][0],t[cur][1]=t[lc][1]+t[rc][0];
			if(F[lc][0]&&f[rc][2]) f[cur][2]=f[lc][0],t[cur][2]=t[lc][0]+t[rc][3];
			else f[cur][2]=f[lc][0],t[cur][2]=t[lc][0]+t[rc][2];
			if(F[lc][1]&&f[rc][2]) t[cur][3]=t[lc][1]+t[rc][3];
			else t[cur][3]=t[lc][1]+t[rc][2];
			return;
		}//分类讨论四种解决
		if(F[lc][0]&&f[rc][0]) f[cur][0]=f[lc][2],F[cur][0]=F[rc][0],t[cur][0]=t[lc][2]+t[rc][0];
		else f[cur][0]=f[lc][0],F[cur][0]=F[rc][0],t[cur][0]=t[lc][0]+t[rc][0];
		if(F[lc][1]&&f[rc][0]) F[cur][1]=F[rc][0],t[cur][1]=t[lc][3]+t[rc][0];
		else F[cur][1]=F[rc][0],t[cur][1]=t[lc][1]+t[rc][0];
		if(F[lc][0]&&f[rc][2]) f[cur][2]=f[lc][2],t[cur][2]=t[lc][2]+t[rc][2];
		else f[cur][2]=f[lc][0],t[cur][2]=t[lc][0]+t[rc][2];
		if(F[lc][1]&&f[rc][2]) t[cur][3]=t[lc][3]+t[rc][2];
		else t[cur][3]=t[lc][1]+t[rc][2];//同上
		return;
	}
	void build(int cur,int lt,int rt){
		l[cur]=lt,r[cur]=rt;
		if(lt==rt){t[cur][0]=a[lt],f[cur][0]=F[cur][0]=true;return;}
		int mid=lt+rt>>1;
		build(cur<<1,lt,mid),build(cur<<1|1,mid+1,rt),pushup(cur);
		return;
	}
	void update(int cur,int lt,int rt,int qx,int val){
		if(lt>qx||rt<qx) return;
		if(lt>=qx&&rt<=qx){t[cur][0]=val;return;}
		int mid=lt+rt>>1;
		update(cur<<1,lt,mid,qx,val),update(cur<<1|1,mid+1,rt,qx,val),pushup(cur);
		return;
	}
}T;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1; i<=n; i++) cin>>a[i];
	T.build(1,1,n);
	cin>>q;
	while(q--){
		int x,y;
		cin>>x>>y;
		a[x]=y;//这里因为你 pushup 的时候用了 a 数组，所以要一起更新
		T.update(1,1,n,x,y);
		cout<<T.t[1][0]<<'\n';
	}
	return 0;
}
```
