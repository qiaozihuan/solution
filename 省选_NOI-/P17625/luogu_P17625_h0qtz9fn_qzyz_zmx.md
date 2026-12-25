## Description

给定一个长度为 $n$ 的整数序列 $a$，求 $\bigoplus\limits_{\substack{l=1}}^{n}\bigoplus\limits_{\substack{r=l}}^{n}\operatorname{mex}(l,r)$。

## Solution

记 $M_{i,j}=\operatorname{mex}(i,j)$。

则显然对于 $j \in [1,n-1]$ 有 $M_{i,j} \le M_{i,j+1}$，即 $M_i$ 单调不降。

首先可以考虑对于一个序列删去第一个数后的 $M$ 是怎么变化的。

例如序列 $0,1,2,1,0,2$。

| $M$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $1$ | $1$ | $2$ | $3$ | $3$ | $3$ | $3$ |
| $2$ | - | $0$ | $0$ | $0$ | $3$ | $3$ |
| $3$ | - | - | $0$ | $0$ | $3$ | $3$ |
| $4$ | - | - | - | $0$ | $2$ | $3$ |
| $5$ | - | - | - | - | $1$ | $1$ |
| $6$ | - | - | - | - | - | $0$ |

发现每次将第一个数字删去后，受影响的数字至多到下一个相同数字位置的前一位，且改变后的 $M$ 值是原本 $M$ 值与第一个数的最小值。

形式化的，记 $\text{nex}_i$ 表示下一位与 $a_i$ 相同数字的位置，没有则为 $n+1$。这次删去的数为第 $i$ 个数。

则对于 $j \in [i+1,\text{nex}_i-1]$，有 $M_{i+1,j}=\min(M_{i,j},a_i)$。

而对于 $j \in [\text{nex}_i,n]$，有 $M_{i+1,j}=M_{i,j}$。

那么我们就可以用线段树来维护 $M$，以及异或和。

但由于有 $\min(M_{i,j},a_i)$ 的存在，我们不能把 $[i+1,\text{nex}_i-1]$ 的值直接都替换成 $a_i$。

所以我们要利用开头提到的性质：

对于 $j \in [1,n-1]$ 有 $M_{i,j} \le M_{i,j+1}$，即 $M_i$ 单调不降。

所以我们可以在线段树上二分找到第一个大于 $a_i$ 的位置，然后再把大于 $a_i$ 的部分替换成 $a_i$，具体实现见代码。

时间复杂度 $O(n \log n)$。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
int read();
const int N=1000010;
int n,a[N],b[N],nex[N],c[N],d[N],now,ans;
struct node{
	int tree[N<<2],tag[N<<2],minn[N<<2];
	inline void pushup(int p) {
		tree[p]=tree[p<<1] xor tree[p<<1|1];
		minn[p]=min(minn[p<<1],minn[p<<1|1]);
	}
	inline void pushdown(int p,int l,int mid,int r) {
		if(tag[p]==-1) return;
		tree[p<<1]=tag[p]*((mid-l+1)%2);
		tree[p<<1|1]=tag[p]*((r-mid)%2);
		minn[p<<1]=minn[p<<1|1]=tag[p];
		tag[p<<1]=tag[p<<1|1]=tag[p];
		tag[p]=-1;
	}
	inline void build(int p,int l,int r) {
		if(l==r) return tree[p]=minn[p]=b[l],void();
		int mid=(l+r)>>1;
		tag[p]=-1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
		pushup(p);
	}
	inline void update(int p,int l,int r,int ql,int qr,int d) {
		if(ql<=l && r<=qr) return tree[p]=((r-l+1)%2)*d,tag[p]=minn[p]=d,void();
		int mid=(l+r)>>1;
		pushdown(p,l,mid,r);
		if(ql<=mid) update(p<<1,l,mid,ql,qr,d);
		if(mid<qr) update(p<<1|1,mid+1,r,ql,qr,d);
		pushup(p);
	}
	inline int query(int p,int l,int r,int ql,int qr) {
		if(ql<=l && r<=qr) return tree[p];
		int mid=(l+r)>>1,ans=0;
		pushdown(p,l,mid,r);
		if(ql<=mid) ans=ans xor query(p<<1,l,mid,ql,qr);
		if(mid<qr) ans=ans xor query(p<<1|1,mid+1,r,ql,qr);
		return ans;
	}
	inline int find(int p,int l,int r,int d) {//二分求第一个大于 a_i 的位置
		if(l==r) return l;
		int mid=(l+r)>>1;
		pushdown(p,l,mid,r);
		if(minn[p<<1|1]>d) return find(p<<1,l,mid,d);
		return find(p<<1|1,mid+1,r,d);
	}
}T;
signed main(){
	//freopen(".in", "r", stdin);
	//freopen(".out", "w", stdout);
	n=read();
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=n;i>=1;i--) nex[i]=c[a[i]],c[a[i]]=i;//预处理nex数组
	for(int i=1;i<=n;i++) {//预处理M_1
		d[a[i]]=1;
		while(d[now]) now++;
		b[i]=now;
	}
	T.build(1,1,n);
	ans=ans xor T.query(1,1,n,1,n);
	for(int i=1;i<n;i++) {
		int l=i;
		int r=nex[l];
		if(r==0) r=n+1;
		r--;
		int l1=T.find(1,1,n,a[l])+1;
		l=max(l,l1);//取交集
		if(l<=r) T.update(1,1,n,l,r,a[i]);
		ans=ans xor T.query(1,1,n,i+1,n);
	}
	cout<<ans;
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

[双倍经验 abc470_g](https://atcoder.jp/contests/abc470/tasks/abc470_g)（把异或换成加法即可）。
