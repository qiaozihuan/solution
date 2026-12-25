平均放 $\sqrt n$ 个点，每个点的位置分别是 $s_1 \sim s_n$。

开 $\sqrt n$ 个 bitset，$bs_1 \sim bs_n$，第 $i$ 个 bitset 记录 $a_1 \sim a_{s_i}$ 的数的奇偶性。比如说，如果 $bs_{i_j}$ 为 $1$ 代表 $a_1 \sim a_{s_i}$ 中 $j$ 出现了**奇数**次。

然后每次询问 $l,r$，找两个 $posl,posr$ 满足 $s_{posl}+1 \leq l$ 且 $r \leq s_{posr}$，并且 $posl$ 最大，$posr$ 最小。我们通过异或 bitset 可以在 $\mathcal O({n\over\omega})$ 内得出 $a_{s_{posl}+1} \sim a_{s_{posr}}$ 的数的奇偶性。

考虑一种类似莫队的思路，记 $L=s_{posl}+1,R=s_{posr}$，通过移动指针 $L,R$ 到 $l,r$，同步更新 bitset，可以得到 $a_l \sim a_r$ 的数的奇偶性。

此时这个 bitset 的 popcount 是 $a_l \sim a_r$ 中出现次数为奇数的数的个数，记这个为 $cnt_1$。

记 $[1,V]$（$V$ 为值域）中没有在 $a_l \sim a_r$ 中出现的数的个数为 $cnt_2$。

那询问的答案，即区间内出现次数为**正**偶数的数的个数就是 $V-cnt_1-cnt_2$，因为去除出现次数为奇数的数和没有出现的数的个数，就是出现次数为**正**偶数的数的个数。

现在考虑求区间没有出现的数的个数，这个直接上可持久化线段树即可。

做完了，时间复杂度 $\mathcal O(n\sqrt n+{n^2\over\omega}+n\log n)$。

Code:

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i(a);i<=(b);++i)
#define req(i,a,b) for(int i(a);i>=(b);--i)
#define sort stable_sort
using namespace std;
char buf[1<<23],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
template<typename TP> inline TP read(TP &num)
{
	TP x=0;
	int f=0;
	char ch=getchar();
	while(ch<48||ch>57) f|=ch=='-',ch=getchar();
	while(48<=ch&&ch<=57) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return num=f?-x:x;
}
template<typename ...Args> inline void read(Args &...args)
{
	(read(args),...);
}
template<typename TP> inline void write(TP x)
{
	(x<0)?(putchar('-'),x=-x):0;
	(x>9)?(write(x/10),0):0;
	putchar((x%10)^48);
}
template<typename TP> inline void writeln(TP x)
{
	write<TP>(x);
	puts("");
}
int n,c,q,a[100001],siz,num,bl[401],br[401];
bitset<100001> odd[401];
struct node
{
	int l,r,sum;
	node():l(0),r(0),sum(0){}
	node(int _l,int _r,int _sum):l(_l),r(_r),sum(_sum){}
} T[6000001];
int tot;
inline int newnode(){return ++tot;}
int update(int pre,int l,int r,int pos,int val)
{
	int cur=newnode();
	T[cur]=T[pre],T[cur].sum+=val;
	if(l==r) return cur;
	int mid=(l+r)>>1;
	if(pos<=mid) T[cur].l=update(T[pre].l,l,mid,pos,val);
	else T[cur].r=update(T[pre].r,mid+1,r,pos,val);
	return cur;
}
int query(int cur,int l,int r,int ql,int qr)
{
	if(!cur||ql>r||qr<l) return 0;
	if(ql<=l&&r<=qr) return T[cur].sum;
	int mid=(l+r)>>1,ans=0;
	if(ql<=mid) ans+=query(T[cur].l,l,mid,ql,qr);
	if(qr>mid) ans+=query(T[cur].r,mid+1,r,ql,qr);
	return ans;
}
int rt[100001],lstt[100001];
signed main()
{
	read(n,c,q),siz=max(1ll,(int)sqrt(n)),num=(n-1)/siz+1;
	rep(i,1,n) read(a[i]);
	rt[0]=update(0,1,n+1,1,100000);
	rep(i,1,n)
	{
		rt[i]=rt[i-1];
		rt[i]=update(rt[i],1,n+1,lstt[a[i]]+1,-1);
		rt[i]=update(rt[i],1,n+1,i+1,1);
		lstt[a[i]]=i;
	}
	rep(i,1,num)
	{
		bl[i]=br[i-1]+1,br[i]=min(bl[i]+siz-1,n);
		rep(j,1,br[i]) odd[i].flip(a[j]);
	}
	int lst=0;
	rep(_,1,q)
	{
		int l,r; read(l,r);
		l=(l+lst)%n+1,r=(r+lst)%n+1;
		if(l>r) swap(l,r);
		int cntl=l/siz+1;
		while(br[cntl]+1>l) --cntl;
		while(br[cntl]+1<l) ++cntl;
		--cntl;
		int cntr=r/siz+1;
		while(br[cntr]<r) ++cntr;
		while(br[cntr]>r) --cntr;
		++cntr;
		cntr=min(cntr,num);
		int curl=br[cntl]+1,curr=br[cntr];
		auto bs=odd[cntr]^odd[cntl];
		while(curl<l) bs.flip(a[curl++]);
		while(curr>r) bs.flip(a[curr--]);
		writeln(lst=100000-query(rt[r],1,n+1,1,l)-bs.count());
	}
	return 0;
}
```
