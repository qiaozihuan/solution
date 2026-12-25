# Solution

简单的题目，~~随便想一想就会了。~~

考虑我们解锁了一些方块，如何操作使得答案最小。

显然这些方块应该叠在一起，所以我们只需要考虑最长的方块。

分类讨论：

1. 所有方块中最长的没有被解锁。那么其他所有被解锁的方块都可以移动到这个方块的上方而不产生额外影响，所以设 $dp_{i,j}$ 表示前 $i$ 个数，要求 $j$ 个位置的激光最终存在的最小代价（特别的，第 $i$ 个激光必须存在）。很容易写出转移：$dp_{i,j} = \min_{k<i} dp_{k,j-1} + f(k+1,j)$。其中 $f(a,b)$ 表示所有 $a \le l_i \le b \le r_i$ 的 $c_i$ 之和。容易使用线段树优化。

2. 所有方块中最长的被解锁了。设其长度为 $l$，只需要最终的结果中有连续 $l$ 个激光被挡住即可。在 $dp$ 中再开一维 $0/1$ 记录即可。

复杂度 $O(n^2 \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2000+10;
int ans,n,m,k,L[MAXN],R[MAXN],C[MAXN],bl;
vector<int> occl[MAXN],occr[MAXN];
int f[MAXN],g[MAXN],F[MAXN][2],G[MAXN][2];
struct Seg {
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid ((l+r)>>1)
	//支持区间加，区间求最大值的 segment tree /se
	vector<int> tag,mn;
	void push_down(int k,int l,int r) {return tag[lson]+=tag[k],tag[rson]+=tag[k],mn[lson]+=tag[k],mn[rson]+=tag[k],tag[k]=0,void();}
	void build(int k,int l,int r) {mn[k]=0x3f3f3f3f3f3f3f3f,tag[k]=0;if(l!=r) build(lson,l,mid),build(rson,mid+1,r);return ;}
	void init(void) {return tag.clear(),mn.clear(),tag.resize(4*m+10),mn.resize(4*m+10),build(1,0,m),void();}
	void update(int k,int l,int r,int x,int y,int v) {
		if(x<=l&&r<=y) return tag[k]+=v,mn[k]+=v,void();
		push_down(k,l,r);
		if(x<=mid) update(lson,l,mid,x,y,v);
		if(y>mid) update(rson,mid+1,r,x,y,v);
		return mn[k]=min(mn[lson],mn[rson]),void();
	}
	int query(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return mn[k];
		push_down(k,l,r);
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return min(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));
	}
	void assign(int k,int l,int r,int pos,int v) {
		if(l==r) return mn[k]=v,void();
		push_down(k,l,r);
		if(pos<=mid) assign(lson,l,mid,pos,v);
		else assign(rson,mid+1,r,pos,v);
		return mn[k]=min(mn[lson],mn[rson]),void();
	}
};
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	pair<int,int> mx;
	ffor(i,1,n) cin>>L[i]>>R[i]>>C[i],occl[L[i]].push_back(i),occr[R[i]].push_back(i);
	ffor(i,1,n) mx=max(mx,{R[i]-L[i]+1,i});
	//没有解锁 mx，一定要注意中间不能放东西
	bl=mx.second;
	memset(f,0x3f,sizeof(f)),f[0]=0;
	Seg sg;
	ffor(cnt,1,m) {
		sg.init();
		sg.assign(1,0,m,0,f[0]);
		memset(g,0x3f,sizeof(g));
		ffor(i,1,m) {
			for(auto id:occl[i]) sg.update(1,0,m,0,m,C[id]);
			for(auto id:occr[i-1]) sg.update(1,0,m,0,L[id]-1,-C[id]);
			if(i<L[bl]||i>R[bl]) g[i]=sg.mn[1];
			sg.assign(1,0,m,i,f[i]);
		}
		ffor(i,0,m) {
			f[i]=g[i];
			if(f[i]<=k) ans=max(ans,cnt);
		}
	}
	//解锁了 mx，只需要中间有一个长度为。。的连续断
	//注意我们假装 mx 不存在即可
	Seg sg1,sg2;
	memset(F,0x3f,sizeof(F)),F[0][0]=0;
	ffor(cnt,1,m) {
		memset(G,0x3f,sizeof(G));
		sg1.init(),sg2.init();
		sg1.assign(1,0,m,0,F[0][0]),sg2.assign(1,0,m,0,F[0][1]);
		ffor(i,1,m) {
			for(auto id:occl[i]) if(id!=bl) sg1.update(1,0,m,0,m,C[id]),sg2.update(1,0,m,0,m,C[id]);
			for(auto id:occr[i-1]) if(id!=bl) sg1.update(1,0,m,0,L[id]-1,-C[id]),sg2.update(1,0,m,0,L[id]-1,-C[id]);
			G[i][0]=sg1.mn[1];
			G[i][1]=sg2.mn[1];
			if(i>=R[bl]-L[bl]+2) G[i][1]=min(G[i][1],sg1.query(1,0,m,0,i-R[bl]+L[bl]-2));
			sg1.assign(1,0,m,i,F[i][0]);
			sg2.assign(1,0,m,i,F[i][1]);
		}
		ffor(i,0,m) {
			F[i][0]=G[i][0],F[i][1]=G[i][1];
			if(F[i][1]+C[bl]<=k) ans=max(ans,cnt);
			if(F[i][0]+C[bl]<=k&&m-i>=R[bl]-L[bl]+1) ans=max(ans,cnt);
		}
	}
	cout<<ans;
	return 0;
}
```
