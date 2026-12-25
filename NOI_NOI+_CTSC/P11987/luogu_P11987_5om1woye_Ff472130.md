### [[JOIST 2025] 集邮比赛 4 / Collecting Stamps 4](https://www.luogu.com.cn/problem/P11987)

#### solution

签到题，切了。

先考虑固定一个起点。

考虑每种颜色，由于这种颜色第二次出现时前面的颜色种类数一定不少于第一次出现，所以这种颜色作为盖章卡右侧颜色最多能盖的盖章卡个数为其第二次出现位置前的颜色数，最终能盖的盖章卡个数即为每种颜色最多能盖的个数之和。

对于一次交换操作，交换了 $i$ 和 $i+1$ 位置，当 $i$ 上的颜色为第二次出现且 $i+1$ 位置颜色为第一次出现时，能使能盖的盖章卡数量增加 $1$，不难发现当当前盖章卡个数不为 $n^2$ 时必然存在一种交换方式能使盖章卡个数增加 $1$。

所以对于一个起点 $i$，计算出初始能盖的盖章卡个数 $w_i$，那么对于一个询问 $k$，该起点的最小成本即为 $c_i+\max(0,X\times (k-w_i))$。

考虑快速求出每个起点对应的 $w_i$，只需要考虑将第一个位置移到最后一个位置后盖章卡个数变化量为多少，破环为链，令第一个位置颜色出现位置为 $L$，第二次出现位置为 $R$，那么在 $[L,R)$ 内的所有颜色贡献会减少 $1$，即减去 $[L,R)$ 内的颜色数，再加上第一个位置颜色的变化量，即减去 $[L,R]$ 内颜色数并加上 $n$，由于每种颜色的出现次数为 $2$，所以用数据结构维护每种颜色第二次出现位置即可。

对于每个询问，答案为 $\min\limits_{i=1}^{n\times 2}(c_i+\max(0,X\times (k-w_i)))$，对 $w$ 排序并离线询问同时按照 $k$ 排序，对于 $k\le w_i$ 和 $k>w_i$ 单独维护贡献，双指针即可。

时间复杂度 $O(n\log n+q\log q)$。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
#include<vector>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
constexpr int N=2e6+10;
constexpr ll inf=(ll)(3e18)+10;

inline void read(int &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

inline void readl(ll &x) {
	x=0;
	char ch=getchar();
	while (ch<48) ch=getchar(); 
	while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

int n,m,X;
int a[N];
ll c[N],w[N];

struct Segment_Tree {
	int s[N<<2];
	inline int ls(int x) {return x<<1;}
	inline int rs(int x) {return x<<1|1;}
	
	inline void update(int x,int l,int r,int now,int k) {
		if (l==r) return s[now]=k,void();
		int mid=l+r>>1;
		if (x<=mid) update(x,l,mid,ls(now),k);
		else update(x,mid+1,r,rs(now),k);
		s[now]=s[ls(now)]+s[rs(now)];
	}
	
	inline int query(int x,int y,int l,int r,int now) {
		if (x<=l&&y>=r) return s[now];
		int mid=l+r>>1,res=0;
		if (x<=mid) res=query(x,y,l,mid,ls(now));
		if (y>mid) res+=query(x,y,mid+1,r,rs(now));
		return res;
	}
}tr;

inline void solve_w() {
	static int lst[N],L[N],R[N];
	ll sum=0,num=0;
	f(i,1,n) {
		int x=a[i];
		if (lst[x]) {
			tr.update(i,1,n*2,1,1);
			R[x]=i;sum+=num;
		}
		else L[x]=i,num++,lst[x]=1;
	}w[1]=sum;
	f(i,1,n-1) {
		int x=a[i];
		sum-=tr.query(L[x],R[x]-1,1,n*2,1);
		sum-=R[x]-1-tr.query(1,R[x]-1,1,n*2,1)-(i-1);
		tr.update(R[x],1,n*2,1,0);
		tr.update(i+n,1,n*2,1,1);
		L[x]=R[x];R[x]=i+n;sum+=n/2;
		w[i+1]=sum;
	}
}

ll ans[N],ed[N];
struct Node {ll c,w;}p[N],q[N];
inline bool cmp(Node x,Node y) {return x.w>y.w;}

int main() {
	read(n);read(X);n*=2;
	f(i,1,n) read(a[i]),a[i+n]=a[i];
	f(i,1,n) readl(c[i]),c[i+n]=c[i];
	solve_w();
	f(i,1,n) p[i]={c[i],w[i]};ed[n+1]=inf;
	sort(p+1,p+1+n,cmp);
	F(i,n,1) ed[i]=min(ed[i+1],p[i].c-X*p[i].w);
	read(m);
	f(i,1,m) readl(q[i].w),q[i].c=i;
	sort(q+1,q+1+m,cmp);
	int now=1;ll mn=inf;
	f(i,1,m) {
		while (now<=n&&q[i].w<=p[now].w) {
			mn=min(mn,p[now].c);
			now++;
		}
		ans[q[i].c]=min(mn,ed[now]+q[i].w*X);
	}
	f(i,1,m) printf("%lld\n",ans[i]);
	return 0;
}
```

:::
