## 前言

我怎么又切蓝了？！

:::error[致歉]

之前解释写错了一点，已经修改，有错误可以联系我或者发工单让管理员批注。

又不小心出错了。

> 不对啊主播你这个复杂度不对啊——[lichenxi111](/user/750771)

我在遍历数组的时候不小心重复算了好几遍值域，现已更正，有错误可以联系我或者发工单让管理员批注。

:::

## 题目分析

注意到第二个限制条件非常奇怪，考虑从这里入手。

这个限制条件最奇怪的地方就是 $S_1$，这引导我们考虑 $b_1$。

经过发现，我们发现如下性质：
1. $d_{b_1}\le d_{b_i}(1\le i\le k)$；
2. 假设 $S_i$ 中最小的数是 $l_i$，最大的数是 $r_i$：
   1. 对于 $\forall j\in[l_i,r_i]$ 满足 $j\in S_i$；
   2. $l_i=d_{b_i}$；
   3. $1\le l_i\le l_1$，$r_1\le r_i\le \max\limits_{j=1}^{n} d_j$。 

把 $d_{b_i}=l_i$ 带入 $l_i\le l_1$，我们得到一组不等式 $\begin{cases}d_{b_1}\le d_{b_i}\\d_{b_i}\ge d_{b_1}\end{cases}$。

解得 $d_{b_i}=d_{b_1}$，我们发现所有选中的点都在一层。

:::info[层]
这里称两个在树上深度相同的点为“在同一层”。
:::

注意到我们每一个子树一定是完整的被选中，所以 $r_i=\max\limits_{j\in \operatorname{subtree}(i)}d_i$。我们不妨把这个数定为每个点的权值。

我们对每一层分开处理，问题转化为有一个长度为 $n$ 的序列 $a$（$a$ 是这一层点的权值序列）。

显然 $n<k$ 不行；$n=k$ 时，以 $1$ 为根的联通块不合法。

我们需要选择有序的下标序列 $b$，使得 $a_{b_1}= \min(\min\limits_{i=2}^{k}a_{b_k},\max\limits_{i=1,i\notin b}^{n}a_{b_i})$。

我们考虑枚举 $b_1$，这样我们就知道了最小值。

不难发现比 $a_{b_1}$ 小的数必须扔到 $S_{k+1}$ 中，扔满了或者不够扔是不合法的，否则一定合法（不然会填上不小于 $a_{b_1}$ 的数）。

假设剩下 $x$ 个数，等于 $a_{b_1}$ 的有 $y$ 个。

如果 $y=1$，那一定找不到另一个，答案是 $0$。

剩下的可以排列组合 $A_{x-1}^{k-1}-A_{x-y}^{k-1}\times[y-1<x-k]$，这是总数减去不合法的。

时间复杂度 $O(n\log n)$，瓶颈在于排序。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ALL(x) x.begin(),x.end()
#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif
using namespace std;
constexpr int N=1e6+1,p=998244353,Inf=0x3f3f3f3f3f3f3f3fll;
void read(int&x){
    x=0;
    int f=1;
    char ch=getchar();
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    x*=f;
    return;
}
void write(int val){
    if(val>=10)
        write(val/10);
    putchar((val%10)^48);
    return;
}
int n,k,fac[N],inv[N],dep[N],ans,maxdep[N];
vector<int>e[N],curdep;
vector<int>question[N];
int qpow(int a,int b){
    int ret=1;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
void init(int nn){
    fac[0]=1;
    for(int i=1;i<=nn;i++)
        (fac[i]=fac[i-1]*i)%=p;
    inv[nn]=qpow(fac[nn],p-2);
    for(int i=nn-1;i>=0;i--)
    	(inv[i]=inv[i+1]*(i+1))%=p;
    return;
}
int A(int a,int b){
    if(a<b)
        return 0;
    return fac[a]*inv[a-b]%p;
}
int dfs(int u,int fa){
    maxdep[u]=dep[u]=dep[fa]+1;
    for(auto v:e[u]){
        if(v==fa)
            continue;
        maxdep[u]=max(maxdep[u],dfs(v,u));
    }
    return maxdep[u];
}
int solve(vector<int>&a,int k){
	static int f[N];//dont forget check static is all 0
	int n=a.size()-1,ans=0;/*
	for(int i=1;i<=n;i++)
		cerr<<a[i]<<" \n"[i==n];*/
	if(n<=k)
		return 0;
	for(int i=1;i<=n;i++)
		f[a[i]]++;
	sort(ALL(a));
	for(int i=1,minv=0,curv=0,nn;i<=n;i++){
		if(a[i]!=a[i-1])
            minv=curv,curv+=f[a[i]];
		nn=n-minv;
//		cout<<nn<<'\n';
		if(minv>=(n-k))
			break;
		if(minv==curv)
			continue;
		int curvv=curv-minv;
		ans+=A(nn-1,k-1)-A(nn-curvv,k-1)*(curvv-1<nn-k);
	}
	//clearing
	for(int i=1;i<=n;i++)
		f[a[i]]=0;
	return ans%p;
}
signed main(){
    read(n),read(k);
    init(n);
    for(int i=2,fath;i<=n;i++){
        read(fath);
        e[i].push_back(fath),e[fath].push_back(i);
    }
    dfs(1,0);
    for(int i=0;i<maxdep[1];i++)
    	question[i].push_back(0);
    for(int i=1;i<=n;i++)
    	question[dep[i]-1].push_back(maxdep[i]);
    for(int i=0;i<maxdep[1];i++)
    	ans+=solve(question[i],k);
    write((ans%p+p)%p);
    return 0;
}
```
