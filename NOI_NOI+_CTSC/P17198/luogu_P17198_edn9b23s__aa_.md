非常有意思的一道题。
# 思路
这种题不难想到计算 Alice 能走到最左的地方和 Bob 能走到最右的地方。查询做判断大小即可。

我们给出如下定义：
- $g_x$ 表示 Alice 在 $x-1$，Bob 在 $x$，Alice 始终不动，Bob 能到最右边的下标。
- $f_x$ 表示 Alice 初始在 $x$，Bob 初始在 $x+1$，Alice 先在 $x$ 使用一次向左的跳板，之后如何移动不做限制，Alice 能到最左边的下标。

假如我们已经算出了 $f$ 和 $g$，查询是简单的，我们先让 Bob 走到 $b^{\prime}=\max_{i=a+1}^{b} g_i$，这个时候 Bob 走不动了，我们让 Alice 走到 $a^{\prime}=\min_{i=a}^{b^{\prime}-1} f_i$。这个时候 Bob 可能还能再走一次，让他走到 $b^{\prime\prime}=\max_{i=a^{\prime}+1}^{b^{\prime}} g_i$。根据 $f$ 的定义 Alice 不管 Bob 怎么走都走不动了，直接判断大小得出是否可行。

## 计算 $f$ 和 $g$
### $g$ 的计算
这是非常简单的，线段树维护即可。
### $f$ 的计算
这个时候我们可以去掉向右的跳板，把每个向左的跳板表示成 $l_i$、$r_i$。其中 $l_i$ 是终点。
现在通过 $l_i$、$r_i$ 转移 $f_{r_i}$，
现在 Alice 在 $r_i$，Bob 在 $r_i+1$。
根据定义 Alice 跳到 $l_i$，则 Bob 可以跳到 $rmx=\max_{j=l_i+1}^{r_i+1} g_j$。
Bob 跳完之后 Alice 还可以跳。
所以 $f_{r_i}$ 可以从 $\forall j \in [l_i,rmx),\ f_j$ 转移过来。
一个跳板 $l_x$、$r_x$ 的转移顺序一定在 $l_y$、$r_y$ 之前需要 $l_x < l_y$。
跳板按 $l$ 排序，线段树维护 $f$ 即可。

:::info[code&rec]
[rec](https://www.luogu.com.cn/record/297781826)

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int >
using namespace std;
namespace IO {
	char buf[1<<20],*p1=buf,*p2=buf;
	inline char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++;}
	inline void read(int &x){
		x=0;char c=gc();
		while(c<'0'||c>'9')c=gc();
		while(c>='0'&&c<='9')x=x*10+(c-'0'),c=gc();
	}
	char obuf[1<<20];int p3=0;
	inline void flush(){fwrite(obuf,1,p3,stdout);p3=0;}
	inline void write(int x,bool tag){
		int stk[20],top=0;
		if(x==0)stk[++top]=0;
		while(x)stk[++top]=x%10,x/=10;
		while(top)obuf[p3++]=stk[top--]+'0';
		if(tag)obuf[p3++]='\n';
		else obuf[p3++]=' ';
		if(p3>=(1<<19))flush();
	}
}
using IO::read;
using IO::write;
constexpr int N=200005,lgn=20,B=17,NUM=715,W=1e5;
int n,q,m,pre[N],cnt[N];
struct seg_tree{
	struct node{
		int l,r,minn,maxx;
	}tree[4*N];
	void pushup(int x){
		tree[x].minn=min(tree[x*2].minn,tree[x*2+1].minn);
		tree[x].maxx=max(tree[x*2].maxx,tree[x*2+1].maxx);
	}
	void build(int x,int l,int r){
		tree[x]={l,r,l,l};
		if(l==r)return;
		int mid=l+r>>1;
		build(x*2,l,mid);
		build(x*2+1,mid+1,r);
		pushup(x);
	}
	void modify(int x,int idx,int val,int tag){
		if(tree[x].l>idx||tree[x].r<idx)return;
		if(tree[x].l==tree[x].r){
			if(tag==0)tree[x].minn=val;
			else tree[x].maxx=val;
			return;
		}
		modify(x*2,idx,val,tag);
		modify(x*2+1,idx,val,tag);
		pushup(x);
	}
	int ask(int x,int l,int r,int tag){
		if(tree[x].l>r||tree[x].r<l)return tag==0?INT_MAX:INT_MIN;
		if(tree[x].l>=l&&tree[x].r<=r)return tag==0?tree[x].minn:tree[x].maxx;
		int a=ask(x*2,l,r,tag);
		int b=ask(x*2+1,l,r,tag);
		return tag==0?min(a,b):max(a,b);
	}
}seg;
void sol(){
	read(n),read(m);
	if(!n)return ;
	seg.build(1,1,n);
	vector<pii >ve1,ve2;
	for(int i=1;i<=m;++i){
		int a,b;
		read(a),read(b);
		if(a>b){
			ve1.push_back({b,a});
		}
		else{
			int x=seg.ask(1,a,a,1);
			x=max(x,b);
			seg.modify(1,a,x,1);
		}
	}
	for(int i=n;i>=1;--i){
		int x=seg.ask(1,i,i,1);
		x=max(x,seg.ask(1,i,x,1));
		seg.modify(1,i,x,1);
	}
	sort(ve1.begin(),ve1.end());
	for(int i=0;i<ve1.size();++i){
		int a=ve1[i].first,b=ve1[i].second;
		int rmx=seg.ask(1,a+1,b+1,1);
		int lmn=seg.ask(1,a,rmx-1,0);
		seg.modify(1,b,lmn,0);
	}
	read(q);
	while(q--){
		int a,b,x,y;
		read(a),read(b),read(x),read(y);
		b=seg.ask(1,a+1,b,1);
		a=seg.ask(1,a,b-1,0);
		b=seg.ask(1,a+1,b,1);
		if(a<=x&&b>=y){
			cout<<"YES\n";
		}
		else{
			cout<<"NO\n";
		}
	}

}
signed main(){
	//freopen("acrobatics.in","r",stdin);
	//freopen("acrobatics.out","w",stdout);
	int t=1;
	while(t--){
		sol();
	}
}
```

:::
