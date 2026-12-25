模拟赛题，无法战胜。我还是一个 sub 一个 sub 想吧。

由于题目并不是对合法的投法计数而是对最终树上点所在位置的不同计数，于是考虑最终树的形态。

也就是说，我们考虑所有点已经放完之后的最终位置，然后如果这些位置可以被一种投法合法投出来就计数。

# Sub2 链

考场上想到的分。考虑这些球的最终位置 $end_i$ 有什么限制：

* 由于是链，合法情况下最后 $K$ 个球一定在树最深的 $K$ 个节点中。
* 设 $pos_x$ 为球 $x$ 的投放节点，因为只能向下走，所以必须满足 $dep_{end_x}\ge dep_{pos_x}$。

发现这两个限制都是限制 $end_i$ 大于某个数。

于是转化为以下问题：第 $i$ 个球可以放在深度 $\ge a_i$ 的节点，问合法方案数。将 $a_i$ 降序排序，第一个随便放，第二个因为第一个球少一个位置可放，以此类推。

```cpp
dep[1]=1;
init(1);//计算dep
F(i,1,K) a[i]=MAX(n-K+1,dep[pos[i]]);//深度限制
sd sort(a+1,a+1+K,sd greater<int>());
int ans=1;
F(i,1,K)
{
	int k=n-a[i]+1-(i-1);
	if(k<=0)
	{
		ans=0;
		break;
	}
	(ans*=k)%=P;
}
put(ans);
```

# Sub3 $pos_i$ 互不相同

和正解其实差不多。会sub3基本就会正解了。

# Sub4 一般情况

考虑 Sub2 限制能否拓展到一般情况。

* $end_i$ 为 $pos_i$ 子树中的点。
* 对于一个点 $u$，假设在 $u$ 子树内的 $end_i$ 的集合为 $S_u$，则 $S_u$ 中一定不存在点 $x$ 使得 $y\in son_x$ 且 $y\not \in S_u$。

考虑如何计数。设 $f_u$ 为单独考虑子树 $u$ 的贡献是多少。

转移时我们想知道 $S_u$ 的大小，而 $S_u$ 中的数包含两部分：$pos_i$ 在 $u$ 子树的，以及从其祖先处滚下来的。

前者可知，设 $d_u$ 为 $pos_i=u$ 的数量，$cnt_u$ 表示在 $u$ 子树内的 $pos_i$ 个数。

设 $ma_u=siz_u-cnt_u$，表示其祖先能够滚下来的最多小球数。

我们并不知道后者的数量，于是 dp 多写一维：$f_{u,i}$ 表示单独考虑子树 $u$ 的贡献，其祖先处滚下来了 $i$ 个节点。需要满足 $i\le ma_u$。

一个儿子的情况比较简单。只说两个儿子的。

现在点 $u$ 处有 $d_u$ 个可以分配到两个儿子的，以及 $i$ 个只能在同向儿子满的情况下分配到另一个儿子的。

假设同向儿子是左儿子。枚举 $d_u$ 个球中中有 $k$ 个进入左儿子（$k\le \min(ma_{ls},d_u)$）。则此时会出现两种情况：

* $i+k\le ma_{ls}$，此时祖先处滚下来的球全部进入左儿子：

$$f_{u,i}\gets f_{ls,i+k}\times f_{rs,d_u-k}\times \binom{d_u}{k}$$
* 否则，祖先处滚下来的球中有一些会进入另一个子节点：

$$f_{u,i}\gets f_{ls,ma_{ls}}\times f_{rs,d_u+i-ma_{ls}}\times \binom{i}{ma_{ls}-k}\times \binom{d_u}{k}$$


注意如果 $i=ma_u$，则会因为子树满了，留一个在 $u$ 节点处，剩下的分配到子树中。

$$f_{u,ma_u}\gets f_{u,ma_u-1}\times (ma_u+d_u)$$

这里还有一个需要注意的地方，如果 $ma_u=0$，则无法从 $f_{u,ma_u-1}$ 转移。则枚举 $d_u-1$（因为有一个要留在 $u$） 中的 $k$ 个球进入左子树，其他进入右子树。$k\le ma_{ls}$。

$$f_{u,0}\gets f_{ls,k}\times f_{rs,d_u-1-k}\times \binom{d_u-1}{k}$$

最后需要 $f_{u,0}\gets f_{u,0}\times d_u$，代表选择一个点留在 $u$ 的方案数。


叶节点需要初始化，若没有点则 $f_{u,0}=f_{u,1}=1$，否则 $f_{u,0}=1$。答案为 $f_{1,0}$。



```cpp
#include<bits/stdc++.h>
#define sd std::
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define ff(i,a,b) for(int i=(a);i>=(b);i--)
#define MIN(x,y) (x<y?x:y)
#define MAX(x,y) (x>y?x:y)
#define me(x,y) memset(x,y,sizeof x)
#define pii sd pair<int,int>
#define X first
#define Y second
#define Fr(a) for(auto it:a)
#define dbg(x) sd cout<<#x<<":"<<x<<" "
#define dg(x) sd cout<<#x<<":"<<x<<"\n"
int read(){int w=1,c=0;char ch=getchar();for(;ch>'9'||ch<'0';ch=getchar()) if(ch=='-') w=-1;for(;ch>='0'&&ch<='9';ch=getchar()) c=(c<<3)+(c<<1)+ch-48;return w*c;}
void printt(int x){if(x>9) printt(x/10);putchar(x%10+48);}
void print(int x){if(x<0) putchar('-'),printt(-x);else printt(x);}
void put(int x){print(x);putchar('\n');}
void printk(int x){print(x);putchar(' ');}
const int N=8010,M=4010,P=1e9+7;
int n,ls[N],rs[N],K,pos[N],cnt[N],siz[N],d[N],ma[N],op[N];//op[u]=-1 代表为左儿子,=1为右儿子 
int f[M][M];
void dfs1(int u)
{
	siz[u]=1;cnt[u]=d[u];
	if(ls[u]) dfs1(ls[u]),siz[u]+=siz[ls[u]],cnt[u]+=cnt[ls[u]],op[ls[u]]=-1;
	if(rs[u]) dfs1(rs[u]),siz[u]+=siz[rs[u]],cnt[u]+=cnt[rs[u]],op[rs[u]]=1;
	ma[u]=siz[u]-cnt[u];
	if(ma[u]<0)
	{
		put(0);
		exit(0);
	}
	if(siz[u]==1) f[u][0]=1,f[u][1]=!d[u];//如果叶节点处有球，则祖先的球不能滚下来
}
int jc[N<<1],inv[N<<1];
void prework(int n)
{
    inv[0]=jc[0]=inv[1]=1;
    F(i,1,n) jc[i]=jc[i-1]*i%P;
    F(i,2,n) inv[i]=(P-P/i)*inv[P%i]%P;
    F(i,1,n) inv[i]=inv[i-1]*inv[i]%P;
}
int C(int n,int m)
{
    if(n<m)return 0;
    return jc[n]*inv[m]%P*inv[n-m]%P;
}
void dfs(int u)
{
	if((ls[u]|rs[u])==0) return;//叶节点，计算过
	if(ls[u]) dfs(ls[u]);
	if(rs[u]) dfs(rs[u]);
	if(!ls[u]||!rs[u])//一个儿子
	{
		int son=ls[u]|rs[u];
		F(i,0,ma[u]-1)
		{
			f[u][i]=f[son][d[u]+i];//全部分配给儿子
		}
		if(ma[u]==0) f[u][0]=f[son][d[u]-1]*d[u]%P;
		else f[u][ma[u]]=f[u][ma[u]-1]*(d[u]+ma[u])%P;
		return;
	}
	
	int l=(op[u]==-1?ls[u]:rs[u]),r=(op[u]==-1?rs[u]:ls[u]);//设定 l 为同向节点
	F(i,0,ma[u]-1)
	{
		F(k,0,MIN(d[u],ma[l]))
		{
			if(i+k<=ma[l])//i全部进入同向节点 
			{
				(f[u][i]+=f[l][i+k]*f[r][d[u]-k]%P*C(d[u],k)%P)%=P;
			}
			else//i个球中多出来了一些去另一个子树 
			{
				(f[u][i]+=f[l][ma[l]]*f[r][d[u]+i-ma[l]]%P*C(i,ma[l]-k)%P*C(d[u],k)%P)%=P;
			}
		}
	}
	if(ma[u]!=0) f[u][ma[u]]=f[u][ma[u]-1]*(ma[u]+d[u])%P;
	else
	{
		F(k,0,d[u]-1) (f[u][0]+=f[l][k]*f[r][d[u]-1-k]%P*C(d[u]-1,k)%P)%=P;
		f[u][0]=f[u][0]*d[u]%P;
	}
}
void solve()
{
	prework(8000);
	n=read(),K=read();
	F(i,1,K)
	{
		pos[i]=read();
		d[pos[i]]++;
	}
	F(i,1,n) ls[i]=read(),rs[i]=read();
	dfs1(1);
	dfs(1);
	put(f[1][0]);
}
signed main()
{
	int T=1;
//	T=read();
	while(T--) solve();
    return 0;
}
```
