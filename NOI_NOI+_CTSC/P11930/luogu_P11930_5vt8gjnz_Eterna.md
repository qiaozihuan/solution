前面奇数和偶数纯来搞笑的。合并到一起就是区间 $[1,a_i]$。

询问即要我们模拟以下过程：

>有一个数列 $\{ f_n \}$，将其全部置为 $0$。
>
>然后对于每一个 $1 \le i \le p$，将 $\{ f_n \}$ 的区间 $[1,a_i]$ 加上 $v_i$。
>
>求 $f_d$ 的值。

同时，我们还要支持 $\{ v_n \}$ 的前缀加。

我们当然不能真的模拟这个过程，考虑转换。

由于我们只关心 $f_d$，所以我们发现只有 $a_i \ge d$ 的 $v_i$ 才对答案有贡献。举个例子，区间 $[1,5]$ 里不管怎么加，都不会影响到第 $6$ 个元素。

所以加上上面 $1 \le i \le p$ 的前提，询问可以归为 $\displaystyle \sum _{i \in [1,p]} [a_i \ge d]v_i$。

时限比较大，考虑一个高复杂度的做法。分块。

对于每个块的所有 $x$ 维护一下 $\displaystyle \sum _{i \in [L,R]}[a_i \ge x]$，这是静态的，所以可以预处理出。

我们可以对每个块维护排序后的 $\{ a_n \}$，然后 $p_i$ 表示 $a_i$ 在原数列中的位置。

维护 $v_{p_i}$ 的后缀和，即可完成整块询问。散块基本暴力即可。

修改整块打标记，然后散块也可以暴力。时间复杂度 $O(n \sqrt{n})$。

但是空间 $O(n \sqrt{n})$ 太烂，虽然已经可过了。

离线逐块处理，空间降至 $O(n)$。这部分很典，所以不说了。


```cpp
#include<bits/stdc++.h>
#define N 1000005
#define int long long
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
using namespace std;
static char buf[100000], * pa(buf), * pb(buf);
inline int read()
{
	register unsigned int x=0,s=gc;
	while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
const int block=1300,V=1000000;
struct qu{int op,x,y;}q[N<<1];
int n,m,tot,G,a[N],p[N],L,R;
int tag,sum[N],v[N],ans[N<<1];
short cnt[N],s[N];
inline bool cmp(int x,int y){return a[x]<a[y];}
inline void build()
{
	n=rd,m=rd+rd;tot=(n-1)/block+1;
	for(register int i=1;i<=n;i++)p[i]=i,a[i]=rd;
	for(register int i=1;i<=m;i++)q[i]={rd,rd,rd};
}
inline void add(int x,int y){for(register int i=L;i<=x;i++)v[i]+=y;sum[R]=v[p[R]];for(int i=R-1;i>=L;--i)sum[i]=sum[i+1]+v[p[i]];}
inline int ask(int x,int y){G=0;for(int i=L;i<=x;i++)if(a[i]>=y)G+=(v[i]+tag);return G;}
inline int blkask(int i,int x){if(!cnt[x])return 0;return sum[R-cnt[x]+1]+tag*cnt[x];}
inline void solve(int x)
{
	tag=0;L=R+1,R=min(x*block,n);
	sort(p+L,p+R+1,cmp);
	for(register int j=L;j<=R;++j)++s[a[j]];
	for(register int j=V,S=0;j>=0;j--)S+=s[j],cnt[j]=S;
	for(register int j=L;j<=R;++j)s[a[j]]=0;
	for(register int i=1;i<=m;i++)
	{
		if(L>q[i].x)continue;
		if(q[i].op==1)
		{
			if(R<=q[i].x)tag+=q[i].y;
			else add(q[i].x,q[i].y);
		}
		else
		{
			if(R<=q[i].x)ans[i]+=blkask(x,q[i].y);
			else ans[i]+=ask(q[i].x,q[i].y);
		}
	}
}
signed main()
{
	build();
	for(register int i=1;i<=tot;i++)solve(i);
	for(register int i=1;i<=m;i++)if(q[i].op==2)cout<<ans[i]<<'\n';
	return 0;
}
```
