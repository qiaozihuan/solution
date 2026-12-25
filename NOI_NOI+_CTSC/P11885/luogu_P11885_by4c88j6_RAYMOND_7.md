这是一个比较暴力的做法。

考虑从后往前扫描线，维护当前 $i$ 到后面所有 $j$ 的距离 $\text{dis}_j$，那么从 $i+1\to i$ 时，对于 $j\in(i,v_i)$，$\text{dis}_j$ 会增加 $1$，对于 $j\in [v_i,n]$，$\text{dis}_j$ 会减去原来的 $i+1$ 到 $v_i$ 的距离，即**修改前的** $\text{dis}_j$，这是因为加入 $i$ 之后两部分之间没有边，是独立的。

注意到这需要一个能够维护后缀加（可能负数），单点查询，单点修改，求后缀 $\le$ 某个值个数的数据结构。

想到分块，整块打标记并维护排序后的数组，询问时二分，但是朴素实现是 $O(n(B+\frac{n}{B})\log n)$ 的，平衡后 $O(n\sqrt n\log n)$，我的朴素实现甚至跑不过 $10^5$。

加点剪枝，对于整块询问，二分前先判断一下是否满足全部合法或者全部不合法，然后二分，这样能过 $10^5$ 且没有 $A$ 性质，$43$ 分。

然后把修改时暴力重新排序改成归并，做到 $O(n(B+\frac{n}{B}\log B))$，平衡得到 $O(n\sqrt {n\log n})$，但是严重跑不满，所以能过。

```cpp
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <string>
#include <iostream>
#include <vector>
#include <queue>
#include <cassert>

using namespace std;

#define PII pair<int,int>
#define x first
#define y second
#define For(i, l, r) for(int i = l; i <= r; i ++)
#define Rep(i, l, r) for(int i = l; i >= r; i --)

bool START;

void in(int &x)
{
	char c = getchar(); int op = 1;
	while(c > '9' || c < '0') op *= (c == '-' ? -1 : 1), c = getchar();
	for(x = 0; c >= '0' && c <= '9'; c = getchar()) x = x * 10 + c - '0'; x *= op;
}

const int N=3e5+50;

int n,m,f[N],g[N],F[N],K,a[N],v[N];
int bel[N],B,tag[N],b[N];
int L[N],R[N];
int ts=0;
int nlgn(int n){return (__lg(n)+1)*n;}
int O[N];
int p[N],q[N];
void reb(int u,int w)
{
	int x=bel[u],idx=L[x]-1,I=0;
	For(j,L[x],R[x])if(b[j]==u){I=j;break;}
	int flag=0;f[u]=w;
	For(i,L[x],I-1)
	{
		if(!flag&&f[u]<=f[b[i]])O[++idx]=u,flag=1;
		O[++idx]=b[i];
	}
	For(i,I+1,R[x])
	{
		if(!flag&&f[u]<=f[b[i]])O[++idx]=u,flag=1;
		O[++idx]=b[i];
	}
	For(i,L[x],R[x])b[i]=O[i];
}
bool vis[N];
void upd(int l,int w)
{
	int x=bel[l];
	For(i,L[x],R[x])vis[i]=0;
	For(i,l,R[x])f[i]+=w;
	For(i,l,R[x])vis[i]=1;
	p[0]=q[0]=0;
	For(i,L[x],R[x])if(vis[b[i]])p[++p[0]]=b[i];else q[++q[0]]=b[i];
	int idx=L[x]-1,i=1,j=1;
	while(i<=p[0]&&j<=q[0])
	{
		if(f[p[i]]<=f[q[j]])O[++idx]=p[i++];else O[++idx]=q[j++];
	}
	while(i<=p[0])O[++idx]=p[i++];while(j<=q[0])O[++idx]=q[j++];
	For(i,L[x],R[x])b[i]=O[i];
	For(i,x+1,bel[n])tag[i]+=w;
}

int bound(int c,int w)
{
	w-=tag[c];
	if(f[b[L[c]]]>w)return 0;if(f[b[R[c]]]<=w)return R[c]-L[c]+1;
	int o=L[c]-1,l=L[c],r=R[c];
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(f[b[mid]]<=w)o=mid,l=mid+1;else r=mid-1;
	}
	return o-L[c]+1;
}

int query(int l,int w)
{
	int x=bel[l];
	int ans=0;
	For(i,l,R[x])ans+=(tag[x]+f[i]<=w);
	For(i,x+1,bel[n])ans+=bound(i,w);
	return ans;
}

bool ENDPOS = 0;
int main()
{
	in(n);in(K);
	B=__builtin_sqrt(n)/2+1;B=min(B,n);B=max(B,2);
	For(i,1,n-1)in(v[i]);
	For(i,1,n)bel[i]=(i-1)/B+1;
	For(i,1,n)R[bel[i]]=i;Rep(i,n,1)L[bel[i]]=i;
	For(i,1,n)f[i]=N+N;f[n]=0;
	For(i,1,n)b[i]=i;
	For(i,1,bel[n])sort(b+L[i],b+R[i]+1,[&](int x,int y){return f[x]<f[y];});
	F[n]=1;
	int Tag=0;
	Rep(i,n-1,1)
	{
		int D=f[v[i]]+tag[bel[v[i]]]+Tag;
		Tag++;
		reb(i,-Tag-tag[bel[i]]);
		upd(v[i],-D);
		F[i]=query(i,K-Tag);
	}
	For(i,1,n)printf("%d ", F[i]);
	cerr<<ts<<endl;
	cerr << "Memory = " << (&ENDPOS - &START) * 1.0 / 1024 / 1024 << " Mib" << endl;
	return 0;
}
```
