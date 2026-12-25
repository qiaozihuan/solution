> 给定 $n$ 个选手，编号为 $1\sim n$，选手 $i$ 在时刻 $x$ 的焦虑值为 $a_i+xb_i$。
>
> 你可以选择和前 $k$ 个人聊天，设和第 $i$ 个人聊天的时刻为 $t_i$，有 $0\le t_i<i$，要求 $t_1\le t_2\le \cdots\le t_k$。
>
> 然后有数组 $p$，对于 $p_i\not =-1$，要求 $i$ 时刻前**恰好**和前 $p_i$ 个人聊天，保证 $p_i\ge i\land \forall 1\le i<j\le n,p_i\not=-1,p_j\not =-1,p_i\le p_j$，即 $t_{p_i}< i\land \forall p_i<j\le k,t_j\ge i$。
>
> 求 $\max\Big(\displaystyle\sum_{i=1}^ka_i+t_i\cdot b_i\Big)$。
>
> $1\le n\le 10^6,-10^9\le a_i\le 10^9,-10^6\le b_i\le 10^6$。

首先可以写出 $\mathcal{O}(n^3)$ 的朴素 dp，

令 $sa_i=\sum_{j=1}^ia_j,sb_i=\sum_{j=1}^i b_j$

枚举 $i,j,k$：
$$
dp_{j}=\max\{dp_{k}+(sa_j-sa_k)+i\cdot (sb_j-sb_k)\}
$$
然后我们考虑把限制转化到每个人，显然每个人会有可以聊天的时间 $t_i\in [L_i,R_i]$。

首先因为 $t_i<i$，所以有 $R_i\to i-1$，

然后考虑 $p_x=q$ 的影响：

- $\forall j\le q,R_j\to\min(R_j,x-1)$。
- $\forall j>q,L_j\to \max(L_j,x)$。

根据上式求出 $L_i,R_i$ 是容易的。

我们假设当前在时刻 $t$，时刻 $t$ 前已经聊了 $c$ 个人，发现刻画 $ans=\max\Big(\displaystyle\sum_{i=1}^c a_i+t_i\cdot b_i\Big)$ 是困难的，因为我们要关心每个时刻 $t$ 聊的人的编号区间。

于是我们定义 $Ans=\displaystyle\sum_{i=1}^c \big(a_i+tb_i\big),\Delta =ans-Ans$，发现如果我们选择和编号在 $[c+1,d]$ 里的人聊天，那么 $c\to d$ 时 $ans$ 和 $Ans$ 都会加上 $(sa_d-sa_c)+t\cdot (sb_d-sb_c)$，此时差值 $\Delta$ 不变，而当 $t\to t+1$ 时，$Ans$ 的增加量只和 $c$ 有关，也就是 $sb_c$，差值减少 $sb_c$，所以我们只需要关注每个时刻的 $c$ 的 $sb_c$ 的和即可。

假设我们固定了 $k$，考虑如何计算 $ans$，首先我们直接令 $Ans=\displaystyle\sum_{i=1}^k \Big(a_i+R_k\cdot b_i\Big)$，然后定义 $c_t$ 表示 $t$ 时刻**前**聊完的人数，那么差值就是 $\displaystyle\Delta=-\sum_{t=1}^{R_k} sb_{c_t}$，我们要最大化 $ans=Ans+\Delta$，相当于最大化 $\Delta$，也相当于最小化 $-\Delta=\displaystyle\sum_{t=1}^{R_k}sb_{c_t}$。

然后 $c_t$ 同样是有范围的，不妨记为 $[pL_t,pR_t]$。

有 $pL_t=\max\{j|R_j<t\} ,pR_t=\max\{i|L_i<t\}$。

那么固定 $k$ 后 $c_t$ 的范围就是 $c_t\in [pL_t,\min(pR_t,k)]$。

那么对于固定的 $k$ 我们肯定希望选择 $sb$ 的一些**后缀区间最小值**，发现 $pL_t,pR_t$ 随着 $t$ 增大都**单调不降**，所以选择每个 $sb$ 的时刻 $t$ 的编号都是连续的（因为在之前的时刻变得不合法的 $c$ 在之后的时刻不会重新变得合法）。

因为上界和 $k$ 相关，我们枚举 $k$ 然后扫一遍 $1\sim R_k$ 即可求出答案，此时时间复杂度 $\mathcal{O}(n^2)$。

考虑能不能每次不重新扫，

我们从小到大枚举 $k$，我们将时刻分为两类，第一类上界由 $pR_t$ 决定（即 $pR_t\le k$），第二类上界由 $k$ 决定。

显然第一类的对差值的贡献已经固定，考虑第二类的维护：

- 我们会新加入一些 $R_{k-1}<t\le R_k$ 的时刻 $t$，然后因为 $pL_t$ 的定义是 $\max\{j|R_j<t\}$，所以对于时刻 $t$，它开始贡献的最小的 $k$ 就是 $pL_t+1$，如果其加入时 $pR_t\le k$，将其加入第一类，贡献固定为 $\min_{i\in[pL_t,pR_t]}\{sb_i\}$，否则加入第二类，贡献为 $[pL_t,k]$ 区间内的**后缀区间最小值**。
- 然后对于第二类中 $pR_t=k$ 的时刻 $t$，其对差值的贡献变为固定值，即 $[pL_t,pR_t]$ 区间中最小的 $sb_i$，将其加入第一类。

最后 $ans=\max_{k}\{Ans+\Delta\}$，时间复杂度 $\mathcal{O}(n\log n)$，瓶颈在 st 表的预处理以及每次加入单调栈时的二分。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define i128 __int128
using namespace std;
const int MAXN = 1e6 + 10;
const int inf = 0x3f3f3f3f;
const ll infll = 0x3f3f3f3f3f3f3f3f;

int n,mx=0;
i128 ans=-((i128)1<<64),nw=0,prv=0;
ll a[MAXN],b[MAXN];
ll sa[MAXN],sb[MAXN];
ll lg[MAXN],mn[20][MAXN];
int p[MAXN],L[MAXN],R[MAXN],pL[MAXN],pR[MAXN];
vector<int>Add[MAXN],Del[MAXN];
int top=0;

struct Dat{
	int id;
	ll tot,val;
}st[MAXN];

ll Qry_mn(int l,int r){
	int k=lg[r-l+1];
	return min(mn[k][l],mn[k][r-(1<<k)+1]);
}

void print(i128 x){
	if(x<0) putchar('-'),x=-x;
	if(x>9) print(x/10);
	putchar((char)(x%10+'0'));
}

int main(){
	freopen("anxiety.in","r",stdin);
	freopen("anxiety.out","w",stdout);
	scanf("%d",&n);
	lg[0]=-1;
	FL(i,1,n+1) lg[i]=lg[i>>1]+1,L[i]=0,R[i]=inf;
	FL(i,1,n) scanf("%lld%lld",&a[i],&b[i]);
	FL(i,1,n) sa[i]=sa[i-1]+a[i],sb[i]=sb[i-1]+b[i];
	FL(i,0,n) mn[0][i]=sb[i];
	FL(i,1,n) scanf("%d",&p[i]),mx=max(mx,p[i]);
	FL(j,1,19)
		FL(i,0,n-(1<<j)+1)
			mn[j][i]=min(mn[j-1][i],mn[j-1][i+(1<<j-1)]);
	FL(i,1,n)
		if(p[i]!=-1&&p[i]+1<=n)
			L[p[i]+1]=max(L[p[i]+1],i);
	FL(i,1,n) L[i]=max(L[i],L[i-1]);
	FL(i,1,n)
		if(p[i]!=-1)
			R[p[i]]=min(R[p[i]],i-1);
	FL(i,1,n) R[i]=min(i-1,R[i]);
	FR(i,n,1) R[i]=min(R[i],R[i+1]);
	int ps=0;
	FL(t,1,n){
		while(ps+1<=n&&R[ps+1]<t) ps++;
		pL[t]=ps;
	}
	ps=0;
	FL(t,1,n){
		while(ps+1<=n&&L[ps+1]<=t-1) ps++;
		pR[t]=ps; 
	}
	FL(t,1,n)
		Add[pL[t]+1].push_back(t);
	if(!mx) ans=0;
	st[++top]={0,0,0};
	FL(k,1,n){
		ll tot=0;
		while(top&&st[top].val>=sb[k]){
			tot+=st[top].tot;
			nw-=(i128)st[top].tot*st[top].val;
			top--;
		}
		st[++top]={k,tot,sb[k]};
		nw+=(i128)tot*sb[k];
		for(int id:Add[k]){
			if(pR[id]<=k) prv+=Qry_mn(pL[id],pR[id]);
			else{
				int l=1,r=top,ps=-1;
				while(l<=r){
					int mid=(l+r)>>1;
					if(st[mid].id>=pL[id]) ps=mid,r=mid-1;
					else l=mid+1;
				}
				assert(ps!=-1);
				st[ps].tot++,nw+=st[ps].val;
				Del[pR[id]].push_back(id);
			}
		}
		for(int id:Del[k]){
			int l=1,r=top,ps=-1;
			while(l<=r){
				int mid=(l+r)>>1;
				if(st[mid].id>=pL[id]) ps=mid,r=mid-1;
				else l=mid+1;
			}
			assert(ps!=-1);
			st[ps].tot--,nw-=st[ps].val,prv+=st[ps].val;
		}
		if(k>=mx) ans=max(ans,(i128)sa[k]+(i128)R[k]*sb[k]-(nw+prv));
	}
	print(ans);
	puts("");
}
```
