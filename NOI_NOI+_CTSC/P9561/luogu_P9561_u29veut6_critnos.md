非常难写的 dp 题。

容易想到这个思路：离散化，$dp_{i,0/1}$ 表示对于前 $i$ 个位置最后一个选的是红/蓝色。为了不重不漏地转移，枚举的是最后一段连续的同色段所包含的区间。即在 $i$ 处枚举区间 $[l,i]$，$l$ 和 $i$ 处必须有线段覆盖，且所有线段都在 $[l,i]$ 区间中。

考虑 $i$ 处的转移（不妨考虑在转移 $dp_{i,0}$），即考虑所有 $r=i$ 的线段。钦定某条线段是选的线段中左端点最小的，设其为 $l$。那么对于 $[l,i]$ 这个区间，已经满足 $l,i$ 被覆盖了。这里的贡献就是 $dp_{l-1,1}\times 2^{cnt-1}$（钦定选择了这条线段），$cnt$ 是 $[l,i]$ 区间中线段的数量。对于 $l_0<l$ 的区间 $[l_0,i]$，左右端点处的选择是无关的，贡献是 $dp_{l_0-1,1}\times 2^{cnt}\times (2^{cnt_0}-1)\times (2^{cnt_1}-1)$。$cnt$ 是 $[l_0+1,i-1]$ 区间中线段的数量，$cnt_0$ 是右端点为 $i$ 可选可不选的线段数量，$cnt_1$ 是左端点位于 $l$ 的线段数量。

发现上面的 $2^{cnt_1}-1$ 不是很能维护，所以拆开维护即可，这样共要用三个线段树。

最后十五分钟过了两个题，总算还是切了十二个。这是两者之一。

```cpp
#include<bits/stdc++.h>
#define Yukinoshita namespace
#define Yukino std
using Yukinoshita Yukino;
int read()
{
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9') w=ch=='-'?-1:1,ch=getchar();
	while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
	return s*w;
}
const int mxn=5e5+5;
const int mod=998244353;
int qpow(int a,int p)
{
	int mul=1;
	for(;p;p>>=1)
	{
		if(p&1) mul=1ll*mul*a%mod;
		a=1ll*a*a%mod;
	}
	return mul;
}
inline void getmod(int &x)
{
	x-=(x>=mod)*mod;
}
int h[mxn];
int pw2[mxn];
struct segment_tree
{
	struct seg
	{
		int l,r,tag,sum;
	}t[mxn*4];
	#define ls w<<1
	#define rs ls|1
	void pushup(int w)
	{
		getmod(t[w].sum=t[ls].sum+t[rs].sum);
	}
	void ad(int w,int v)
	{
		t[w].tag=1ll*t[w].tag*v%mod;
		t[w].sum=1ll*t[w].sum*v%mod;
	}
	void pushdown(int w)
	{
		if(t[w].tag!=1)
			ad(ls,t[w].tag),ad(rs,t[w].tag),t[w].tag=1;
	}
	void build(int w,int l,int r)
	{
		t[w].l=l,t[w].r=r,t[w].sum=0,t[w].tag=1;
		if(l<r)
		{
			int mid=l+r>>1;
			build(ls,l,mid);
			build(rs,mid+1,r);
		}
	}
	void add(int w,int l,int r,int v)
	{
		if(l>r) return;
		if(t[w].l>=l&&t[w].r<=r)
		{
			ad(w,v);
			return;
		}
		pushdown(w);
		if(t[ls].r>=l) add(ls,l,r,v);
		if(t[rs].l<=r) add(rs,l,r,v);
		pushup(w);
	}
	void add(int w,int x,int v)
	{
		if(t[w].l>=x&&t[w].r<=x)
		{
			t[w].sum=v;
			return;
		}
		pushdown(w);
		if(t[ls].r>=x) add(ls,x,v);
		if(t[rs].l<=x) add(rs,x,v);
		pushup(w);
	}
	int ask(int w,int l,int r)
	{
		if(l>r) return 0;
		if(t[w].l>=l&&t[w].r<=r) return t[w].sum;
		int s=0;
		pushdown(w);
		if(t[ls].r>=l) s=ask(ls,l,r);
		if(t[rs].l<=r) getmod(s+=ask(rs,l,r));
		return s;
	}
}T[2],T2[2],T3[2];
/*
1
7
1 9 1
3 10 1
0 8 0
6 7 0
8 9 1
3 4 1
6 7 1

38
*/
int sum[mxn][2],sum2[mxn];
int dp[mxn][2];
vector<int> pos[mxn][2];
struct node
{
	int l,r,c;
}a[mxn];
int main()
{
//	system("fc out out2");
//	freopen("in","r",stdin);
//	freopen("out2","w",stdout);
	int Ti=read();
	while(Ti--)
	{
		int n=read(),i,j,k,cnt=0;
		pw2[0]=1;
		for(i=1;i<=n;i++)
			getmod(pw2[i]=pw2[i-1]*2);
		for(i=1;i<=n;i++)
			a[i].l=read(),a[i].r=read(),a[i].c=read(),h[++cnt]=a[i].l,h[++cnt]=a[i].r;
		sort(h+1,h+1+cnt);
		cnt=unique(h+1,h+1+cnt)-h-1;
		for(i=1;i<=n;i++)
			a[i].l=lower_bound(h+1,h+1+cnt,a[i].l)-h,
			a[i].r=lower_bound(h+1,h+1+cnt,a[i].r)-h;	
		for(i=1;i<=cnt;i++)
			pos[i][0].clear(),pos[i][1].clear(),sum2[i]=0;
		for(i=1;i<=n;i++)
			pos[a[i].r][a[i].c].push_back(a[i].l);
		dp[0][0]=dp[0][1]=1;
		T[0].build(1,0,cnt+1);
		T[1].build(1,0,cnt+1);
		T2[0].build(1,0,cnt+1);
		T2[1].build(1,0,cnt+1);
		T3[0].build(1,0,cnt+1);
		T3[1].build(1,0,cnt+1);
		T[0].add(1,1,1);
		T[1].add(1,1,1);
		T2[0].add(1,1,1);
		T2[1].add(1,1,1);
		T3[0].add(1,1,1);
		T3[1].add(1,1,1);
		for(i=1;i<=cnt;i++)
		{
			for(j=0;j<2;j++)
			{
				dp[i][j]=dp[i-1][j];
				sort(pos[i][j].begin(),pos[i][j].end());
				for(k=0;k<pos[i][j].size();k++)
				{
					int w=pos[i][j][k];
					
					dp[i][j]=(dp[i][j]+1ll*T3[!j].ask(1,w,w)*pw2[pos[i][j].size()-k-1])%mod;
					dp[i][j]=(dp[i][j]+1ll*(T[!j].ask(1,1,w-1)-T2[!j].ask(1,1,w-1)+mod)*pw2[pos[i][j].size()-k-1])%mod;
//					cout<<i<<' '<<w<<','<<!j<<':'<<1ll*(T[!j].ask(1,1,w-1)-T2[!j].ask(1,1,w-1)+mod)*pw2[pos[i][j].size()-k-1]%mod<<' '<<1ll*T2[!j].ask(1,w,w)*pw2[pos[i][j].size()-k-1]<<endl;
				}
			}
			for(j=0;j<2;j++)
			{
				for(k=0;k<pos[i][j].size();k++)
				{
					int w=pos[i][j][k];
//					cout<<"add "<<!j<<' '<<w-1<<endl;
					T[!j].add(1,1,w-1,2);
					T2[!j].add(1,1,w-1,2);
					T[!j].add(1,w,w,2);
					T3[!j].add(1,1,w,2);
//					sum2[w]++;
				}	
				T[j].add(1,i+1,dp[i][j]);
				T2[j].add(1,i+1,dp[i][j]);
				T3[j].add(1,i+1,dp[i][j]);
			}
//			cout<<i<<':'<<dp[i][0]<<' '<<dp[i][1]<<endl;
		}	
		printf("%d\n",(dp[cnt][0]+dp[cnt][1]-1ll+mod)%mod);
	}
}
/*
2
3
1 5 0
2 5 0
1 2 0
*/
```
