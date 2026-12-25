> 船上有 $n$ 个座位，第 $i$ 个座位上的乘客属于组 $s_i$，最多有 $g$ 个组，用不同的大写字母表示。
>
> 你可以决定 $g$ 个组之间的登船顺序，以及每个乘客是从前面还是后面登船。
>
> 每次只有一个组的乘客上船，同一组内部的乘客登船顺序等概率随机，一个乘客走到自己座位的代价为路上经过的已坐下的乘客的数量。
>
> 要求最小化总代价的期望，并输出这个最小期望。
>
>  $1\le g\le 15,1\le n\le 10^5$。

发现 $g$ 很小，考虑状压 dp。

考虑当组 $A$ 登船时，已经登船的组集合为 $S$，这时组 $A$ 的代价可以分为**组内代价**和**组间代价**，未登船的组不会影响 $A$，所以**组间代价**之和已登船的组集合 $S$ 有关。

令 $c=|A|$，$A_{1}<A_{2}<\cdots<A_{c}$，发现每组一定能找到分界点 $p$，使得 $A_{1}\sim A_p$ 从前面登船，$A_{p+1}\sim A_c$ 从后面登船。

考虑如果有 $A_i<A_j$，且 $j$ 从前面登船，$i$ 从后面登船，那么 $i,j$ 中后上船的会因为 $i,j$ 中前上船的而产生 $1$ 的代价，如果调整为 $i$ 从前面登船，$j$ 从后面登船则无贡献。

枚举分界点 $p$，考虑如何计算组内代价：

对于均从前面上船的 $x,y(x<y)$，如果 $x$ 先上船那么 $y$ 会经过 $x$ 产生 $1$ 的代价，否则 $y$ 先上船没有代价，而 $x$ 先上船的概率为 $\frac{1}{2}$，于是每一对 $(x,y)$ 的期望代价都为 $\frac12$，从后面上船的每对 $(x,y)$ 也是同理。

所以组内代价期望为：$\frac12\binom{p}{2}+\frac12\binom{c-p}{2}$。

考虑如何计算组间代价，当前要登船的为组 $A$，已经登船的某个组是 $B$，

如果 $A_i$ 从前面登船，组 $B$ 的贡献为 $|\{j|B_j<A_i\}|$，否则从后面登船，组 $B$ 的贡献为 $|\{j|B_j>A_i\}|$。

因此若分界点为 $p$，组 $B$ 对代价的贡献为 $\Big(\sum_{i=1}^p |\{j|B_j<A_i\}|\Big)+\Big(\sum_{i=p+1}^c|\{j|B_j>A_i\}|\Big)$。

于是定义 $prv_{i,j,k}/suf_{i,j,k}$ 表示座位 $1\sim k/k\sim n$ 中，组 $i$ 的乘客坐在组 $j$ 的乘客的左边/右边的有序对数量。

于是我们定义 $f_S$ 为当前已登船的组集合为 $S$ 的最小期望代价，然后每次加入组 $A$，枚举分界点 $p$ 找加入 $A$ 最小的期望代价转移到 $f_{S\cup A}$，时间复杂度 $\mathcal{O}(2^g\cdot gn)$。

考虑优化，发现当我们把分界点从 $p$ 移动到 $p+1$：

- 组内代价变化：$\frac12\Big(\binom{p+1}{2}-\binom{p}{2}+\binom{c-p-1}{2}-\binom{c-p}{2}\Big)=\frac12(p-(c-p-1))=\frac12(2p-c+1)$，这个随着 $p$ 增大单调不降。
- 组间代价变化，对于某个已上船的 $B$：$|\{j|B_j<A_{p+1}\}|-|\{j|B_j>A_{p+1}\}|$，这个也锁着 $p$ 增大单调不降。

所以 $\Delta$ 随着 $p$ 增大单调不降，所以加入 $A$ 的代价关于 $p$ 是一个下凸函数，可以三分。

时间复杂度 $\mathcal{O}(2^g\cdot g^2\log n)$。

以及代码为了避免小数，维护的是实际代价的两倍。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e5 + 10;
const int MAXM = 15 + 5;
const int MR = (1<<15) + 10;
const ll inf = 0x3f3f3f3f3f3f3f3f;

int n,m=0,U;
char s[MAXN];
int id[MAXN];
vector<int>P[MAXM];
ll prv[MAXM][MAXM][MAXN],suf[MAXM][MAXM][MAXN];
ll f[MR];

// ll Calc(int S,int id){
// 	ll ans=inf;
// 	for(int p=0;p<=(int)P[id].size();p++){
// 		int k=(p<(int)P[id].size()?P[id][p]:n+1);
// 		int sz1=p,sz2=(int)P[id].size()-sz1;
// 		ll res=1ll*sz1*(sz1-1)/2+1ll*sz2*(sz2-1)/2;
// 		FL(i,1,m)
// 			if((S>>i-1)&1)
// 				res+=2ll*(prv[i][id][k-1]+suf[i][id][k]);
// 		ans=min(ans,res);
// 	}
// 	return ans;
// }

ll check(int S,int id,int mid){
	int k=(mid<(int)P[id].size()?P[id][mid]:n+1);
	int sz1=mid,sz2=(int)P[id].size()-sz1;
	ll res=1ll*sz1*(sz1-1)/2+1ll*sz2*(sz2-1)/2;
	FL(i,1,m)
		if((S>>i-1)&1)
			res+=2ll*(prv[i][id][k-1]+suf[i][id][k]);
	return res;
}

ll Calc(int S,int id){
	int l=0,r=(int)P[id].size();
	ll ans=inf;
	while(r-l>5){
		int mid1=(2*l+r)/3,mid2=(l+2*r)/3;
		if(check(S,id,mid1)<check(S,id,mid2)) r=mid2;
		else l=mid1;
	}
	FL(i,l,r) ans=min(ans,check(S,id,i));
	return ans;
}

int main(){
	scanf("%s",s+1),n=strlen(s+1);
	FL(i,1,n)
		id[i]=(s[i]-'A'+1),P[id[i]].push_back(i),m=max(m,id[i]);
	FL(i,1,m){
		FL(j,1,m){
			if(i==j) continue;
			int nw=0;
			FL(k,1,n)
				nw+=(id[k]==i),prv[i][j][k]=prv[i][j][k-1]+(id[k]==j)*nw;
			nw=0;
			FR(k,n,1)
				nw+=(id[k]==i),suf[i][j][k]=suf[i][j][k+1]+(id[k]==j)*nw;
		}
	}
	U=(1<<m)-1;
	memset(f,0x3f,sizeof(f));
	f[0]=0;
	FL(S,0,U){
		FL(i,1,m){
			if((S>>i-1)&1) continue;
			f[S|(1<<i-1)]=min(f[S|(1<<i-1)],f[S]+Calc(S,i));
		}
	}
	if(f[U]&1) printf("%lld.5\n",f[U]/2);
	else printf("%lld\n",f[U]/2);
}
```
