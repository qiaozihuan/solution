### Solution

比较暴力的 2log 做法，但是经过各种卡常成功过了。

我们考虑开一个优先队列装一个三元组 $(i,k,val_k)$ 表示距离点 $(x_i,y_i)$ 第 $k$ 远的点距离为 $val_k$，然后每次取出 $val$ 最小的点，然后再把 $(i,k+1,val_{k+1})$ 塞进去即可。

需要注意的一点是，这样子一条线段 $(x_i,y_i)-(x_j,y_j)$ 会被记两遍，但是我们实际上只能输出一遍，解决方案是，我们只输出第奇数次取出的 $val$ 即可。

则现在关键问题是，然后找到距离点 $(x,y)$ 第 $k$ 远的点。

我们考虑曼哈顿转切比雪夫，然后二分，看一下 $[x-mid,x+mid]-[y-mid,y+mid]$ 间是否有 $\ge k$ 个点，主席树显然能做。

然后就做完了，复杂度 $\Theta((n+k)\log{V}\log{n})$。

再说一下如何卡常：

1. 超级快读 & 快输。
2. 查询 $[x-mid,x+mid]-[y-mid,y+mid]$ 点的数量时要把两个历史版本的树同时递归，这样子能少 $\frac{1}{2}$ 的常数。
3. 对于每个节点记一个值 $f$ 表示距离第 $k$ 远的点的距离，下一次二分就从 $l=f$ 开始。
4. 同理记一下距离的 $k+1$ 远的点的上限 $g$，下一次二分从 $r=g$ 开始。
5. 开 C++98。

然后就能过了！

### Code

```cpp
#include<bits/stdc++.h>
//#define int long long
#define ll long long
#define uint unsigned long long
#define ld long double
#define PII pair<int,int>
#define INF 0x3f3f3f3f
#define INFLL 0x3f3f3f3f3f3f3f3f
#define chkmax(a,b) a=max(a,b)
#define chkmin(a,b) a=min(a,b)
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
using namespace std;
void file_IO() {
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
}
const int N=2.5e5+5;
namespace IO {
	char Is[(1<<21)+10],Os[(1<<21)+10];
	int Ipt,Opt;
	inline char gc() {
		if(Ipt==1<<21)
			Ipt=0;
		if(!Ipt)
			Is[fread(Is,1,1<<21,stdin)]=0;
		return Is[Ipt++];
	}
	inline void flush() {
		fwrite(Os,1,Opt,stdout);
		Opt=0;
	}
	inline void pc(char x) {
		if(Opt==1<<21)
			flush();
		Os[Opt++]=x;
	}
	inline int read() {
		int x=0,f=1;
		char ch=gc();
		while(ch<'0'||ch>'9') {
			if(ch=='-')
				f=-1;			
			ch=gc();
		}
		while(ch<='9'&&ch>='0')
			x=x*10+ch-'0',ch=gc();
		return x*f;
	}
	void write(ll x) {
		if(x>9)
			write(x/10);
		pc(x%10+48);
	}
}
using namespace IO;
PII a[N];
int n,k,t[N],t1[N],p[N],len;
inline int get_id(int x) {
	return lower_bound(t+1,t+len+1,x)-t;
}
struct PSGT {
	struct node {
		int lson,rson,val;
	}; node tree[N*20];
	int p;
	inline int new_node(int k) {
		tree[++p]=tree[k];
		return p;
	}
	void update(int &k,int l,int r,int qx,int val) {
		k=new_node(k);
		tree[k].val+=val;
		if(l==r)
			return;
		int mid=l+((r-l)>>1);
		if(qx<=mid)
			update(tree[k].lson,l,mid,qx,val);
		else
			update(tree[k].rson,mid+1,r,qx,val);
	}
	int query(int kl,int kr,int l,int r,int ql,int qr) {
		if(!(tree[kr].val-tree[kl].val))
			return 0;
		if(ql<=l&&r<=qr)
			return tree[kr].val-tree[kl].val;
		int mid=l+((r-l)>>1),res=0;
		if(ql<=mid)
			res=query(tree[kl].lson,tree[kr].lson,l,mid,ql,qr);
		if(qr>=mid+1)
			res+=query(tree[kl].rson,tree[kr].rson,mid+1,r,ql,qr);
		return res;
	}
	int root[N],cnt;
	inline void ins(int x,int val) {
		++cnt;
		root[cnt]=root[cnt-1];
		update(root[cnt],1,len,x,val);
	}
	inline int query(int _l,int _r,int l,int r) {
		if(_l>_r||l>r)
			return 0;
		l=get_id(l); r=get_id(r+1)-1;
		return query(root[_l-1],root[_r],1,len,l,r);
	}
}; PSGT T;
map<ll,int> used;
inline int get_id(int x,bool op) {
	if(!op)
		return lower_bound(t1+1,t1+n+1,x)-t1;
	else
		return lower_bound(t1+1,t1+n+1,x+1)-t1-1;
}
ll f[N],g[N],h[N];
inline ll calc(int p,int k) {
	if(k>=n)
		return INFLL;
	int x=a[p].first,y=a[p].second;
	ll l=f[p],r=g[p],ans=INFLL;
	g[p]=h[p];
	h[p]=4e9;
	while(l<=r) {
		ll mid=(l+r)>>1;
		int val=T.query(get_id(max(x-mid,(ll)-2e9),0),get_id(min(x+mid,(ll)2e9),1),max(y-mid,(ll)-2e9),min(y+mid,(ll)2e9));
		if(val>=k+1) {
			if(val>k+1) {
				chkmin(g[p],mid);
				if(val>k+2)
					chkmin(h[p],mid);
			} else
				chkmax(f[p],mid);
			ans=mid,r=mid-1;
		} else
			l=mid+1;
	}
	chkmax(f[p],ans);
	return ans;
}
struct node {
	int p,k;
	ll val;
	bool operator > (const node &tmp) const {
		return val>tmp.val;
	}
}; priority_queue<node,vector<node>,greater<node> > heap;
void solve() {
	n=read(); k=read();
	rep(i,1,n) {
		int x=read(),y=read();
		a[i]={x+y,x-y};
		t1[i]=a[i].first;
		t[++len]=a[i].second;
		f[i]=0; g[i]=h[i]=4e9;
	}
	sort(t+1,t+len+1);
	sort(t1+1,t1+n+1);
	len=unique(t+1,t+len+1)-t-1;
	sort(a+1,a+n+1);
	rep(i,1,n)
		T.ins(get_id(a[i].second),1);
	rep(i,1,n)
		heap.push({i,1,calc(i,1)});
	while(true) {
		node t=heap.top(); heap.pop();
		if(!used[t.val]) {
			used[t.val]=true;
			write(t.val);
			pc('\n');
			if(!--k)
				break;
		} else
			used[t.val]=false;
		heap.push({t.p,t.k+1,calc(t.p,t.k+1)});
	}
	flush();
}
signed main() {
	//file_IO();
	int testcase=1;
	//scanf("%d",&testcase);
	while(testcase--)
		solve();
	return 0;
}
```
