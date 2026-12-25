### [篱莘龙](https://www.luogu.com.cn/problem/P13842)

#### solution

考虑维护将奶龙 $(a_1,b_1)$ 作为所有奶龙中攻击力最大的奶龙时，最多能够选择多少只奶龙。

考虑另一只奶龙 $(a_2,b_2)$，它需要满足 $a_2<a_1<b_2\land a_2<b_1$ 才能和 $(a_1,b_1)$ 共存，又因为 $(a_1,b_1)$ 攻击力最大，所以它与其他选中的奶龙必然可以共存。

先考虑如何加入一只奶龙 $(a_2,b_2)$ 对原有的 $(a_1,b_1)$ 的贡献。

若 $a_1<b_1$，则将这只奶龙挂到 $a_1$ 上，考虑到奶龙 $(a_2,b_2)$ 时对 $[a_2,b_2]$ 区间加即可。

否则 $b_1<a_1$，此时需要满足的是 $a_2<b_1<a_1<b_2$，直接维护二维平面肯定不可行，由于只需要维护选择奶龙数量最大值，所以如果有 $b_1<a_2<a_1<b_2$ 则 $(a_2,b_2)$ 一定优于 $(a_1,b_1)$，因为所有能够给 $(a_1,b_1)$ 带来贡献的奶龙必然能够给 $(a_2,b_2)$ 带来贡献，那么加入 $(a_2,b_2)$ 贡献时，找出所有满足 $b_1<a_2<a_1<b_2$ 的奶龙 $(a_1,b_1)$ 并将其删除，不计入后续的贡献，那么将奶龙 $(a_1,b_1)$ 挂在 $a_1$ 上，对 $[a_2,b_2]$ 区间加即可。

再考虑如何加入一只新的奶龙 $(a_1,b_1)$，记录每个位置被 $[a_2,b_2]$ 贡献的次数，挂到 $a_1$ 上时激活这个位置的贡献即可，注意插入 $b_1<a_1$ 的奶龙时需要考虑曾经是否有一只奶龙 $(a_2,b_2)$ 满足 $b_1<a_2<a_1<b_2$，若有则不能加入。

整理一下，我们需要用线段树维护：已经激活的位置的贡献最大值，未激活位置的贡献，当前节点 $b_1<a_1$ 的 $b_1$ 最小值（用于删除 $b_1<a_1$ 的奶龙），当前节点被 $(a_2,b_2)$ 覆盖中 $a_2$ 的最大值（用来防止不能加入的 $b_1<a_1$ 的奶龙被加入）。

每只奶龙最多被删除一次，时间复杂度 $O(n\log n)$，代码挺好写的就是常数有点大。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
constexpr int N=2e6+10;
constexpr int inf=1e9+10;

inline void read(int &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

struct Segment_Tree1 {
	int mn[N<<2],mx1[N<<2],mx2[N<<2],mx3[N<<2],tg[N<<2];
	inline int ls(int x) {return x<<1;}
	inline int rs(int x) {return x<<1|1;}
	
	inline void build(int n) {f(i,1,(n<<2))mx1[i]=-inf,mn[i]=inf;}
	inline void modify(int x,int k) {mx1[x]+=k;mx2[x]+=k;tg[x]+=k;}
	
	inline void push_down(int x) {
		if (!tg[x]) return;
		int k=tg[x];tg[x]=0;
		modify(ls(x),k);
		modify(rs(x),k);
	}
	
	inline void update(int x,int y,int l,int r,int now) {
		if (x<=l&&y>=r) mx3[now]=max(mx3[now],x);
		if (x<=l&&y>=r&&mn[now]>x) return modify(now,1);
		if (l==r) return mx1[now]=-inf,mn[now]=inf,void();
		push_down(now);
		int mid=l+r>>1;
		if (x<=mid) update(x,y,l,mid,ls(now));
		if (y>mid) update(x,y,mid+1,r,rs(now));
		mx1[now]=max(mx1[ls(now)],mx1[rs(now)]);
	}
	
	inline void insert(int x,int l,int r,int now,int k) {
		if (k<mx3[now]) return;
		if (l==r) return mn[now]=k,mx1[now]=mx2[now]+1,void();
		push_down(now);
		int mid=l+r>>1;
		if (x<=mid) insert(x,l,mid,ls(now),k);
		else insert(x,mid+1,r,rs(now),k);
		mx1[now]=max(mx1[ls(now)],mx1[rs(now)]);
		mn[now]=min(mn[ls(now)],mn[rs(now)]);
	}
}tr1,tr2;

int main() {
	int n;read(n);read(n);
	tr1.build(n*2);
	tr2.build(n*2);
	const int L=1,R=n*2;
	f(i,1,n) {
		int a,b;read(a);read(b);
		if (a<b) {
			tr1.update(a+1,b,L,R,1);
			tr2.update(a,b,L,R,1);
			tr1.insert(a,L,R,1,inf);
		}
		else tr2.insert(a,L,R,1,b);
		printf("%d\n",max(tr1.mx1[1],tr2.mx1[1]));
	}
	return 0;
}
```

:::
