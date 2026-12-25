## 题目分析
以下“第 $\mathsf X$ 位”均指非负整数二进制表示中 $2^\alpha$ 的系数。

先考虑没有 $\min(\cdot,\cdot)$ 的时候怎么求。记 $P(a_i)=\sum_{k=0}^m a_i\oplus k$，要求 $P(a_i)$，可以将区间 $[0,m+1)$ 拆分成若干个区间 $[0,2^{\alpha_1}),[2^{\alpha_1},2^{\alpha_1}+2^{\alpha_2}),\dots,[\sum_{i=1}^{t-1}2^{\alpha_i},\sum_{i=1}^t2^{\alpha_i})$，满足 $\alpha_1>\alpha_2>\cdots>\alpha_t\ge0$，$\sum_{i=1}^t2^{\alpha_i}=m+1$，于是 $\alpha_1,\alpha_2,\dots,\alpha_t$ 分别对应 $m+1$ 的二进制表示中的 $1$，从高位到低位排列。

这样划分的依据是，第 $i$ 个区间上的 $n\oplus k$ 可以拆成最低 $\alpha_i$ 位和更高位两个部分，前者遍历区间 $[0,2^{\alpha_i})$，后者为定值，该区间的贡献可以借助等差数列求和公式，在 $O(1)$ 时间内计算，这样时间复杂度为 $O(\log m)$。
```
ll calc(ll x){
	ll res=0;
	for(int i=30;i--;){//i表示alpha_i
		if(m+1>>i&1)res+=((x^m+1^1<<i)>>i<<i+1)+(1<<i)-1<<i>>1;//等差数列求和
	}
	return res;
}
```
再考虑加上 $\min(\cdot,\cdot)$ 的时候怎么求。当 $a_i\ne a_j$ 时，要求 $\sum_{k=0}^m\min(a_i\oplus k,a_j\oplus k)$，设 $a_i,a_j$ 的二进制表示中第一处差异为第 $\alpha$ 位，不妨设 $a_i,a_j$ 的第 $\alpha$ 位分别为 $0,1$，则 $a_i\oplus k>a_j\oplus k$ 当且仅当 $k$ 的第 $\alpha$ 位为 $1$。记所有不大于 $m$ 且第 $\alpha$ 位为 $1$ 的非负整数 $k$ 构成集合 $M_\alpha$，$Q(a_i,\alpha)=\sum_{k\in M_\alpha}a_i\oplus k$，则

$$\sum_{k=0}^m\min(a_i\oplus k,a_j\oplus k)=P(a_i)+Q(a_j,\alpha)-Q(a_i,\alpha)\tag{tag}$$

问题就转化为怎么求 $Q(a_i,\alpha)$，而这只需对求 $P(a_i)$ 的过程作简单修改。对每个区间进行分类讨论：(1) $\alpha_i<\alpha$，该区间有贡献当且仅当 $m+1$ 的第 $\alpha$ 位为 $1$；(2) $\alpha_i=\alpha$，该区间无贡献；(3) $\alpha_i>\alpha$，将区间 $[0,2^{\alpha_i})$ 划分为第 $\alpha$ 位为 $0,1$ 的两个子集，它们的和为区间 $[0,2^{\alpha_i})$ 的和，差为 $2^\alpha\times2^{\alpha_i-1}$，解方程组，再根据 $a_i$ 的第 $\alpha$ 位决定取小还是取大，就得到了最低 $\alpha$ 位的贡献，而更高位的贡献是平凡的。时间复杂度为 $O(\log m)$。
```
ll calc(ll x,ll j){//j表示alpha
	ll res=0;
	if(x>>j&1)for(int i=30;--i>j;){//alpha_i>alpha
		if(m+1>>i&1)res+=(((x^m+1^1<<i)>>i<<i+1)+(1<<i)-1<<i-1)-(1ll<<i+j-1)>>1;
	}
	else for(int i=30;--i>j;){
		if(m+1>>i&1)res+=(((x^m+1^1<<i)>>i<<i+1)+(1<<i)-1<<i-1)+(1ll<<i+j-1)>>1;
	}
	if(m+1>>j&1)for(int i=j;i--;){//alpha_i<alpha
		if(m+1>>i&1)res+=((x^m+1^1<<i)>>i<<i+1)+(1<<i)-1<<i>>1;
	}
	return res;
}
```
要求 $a_i,a_j$ 第一处差异的位置，不难想到建立一棵 0-1 Trie，这样每个叶子节点代表至少一个 $a_i$。在 0-1 Trie 上跑一次 DFS，那么对于左、右子树上的叶子节点 $a_i,a_j$，它们二进制表示中第一处差异的位置可以由当前节点的深度决定。

答案分解为叶子节点内部（$a_i$ 全部相等）的贡献和跨过非叶子节点左、右子树的贡献。用结构体维护以下信息：以当前节点为根的子树中叶子节点的个数 $s$，叶子节点的 $P(a_i)$ 的和 $u$，叶子节点的 $Q(a_i,\alpha)$ 的和 $v_\alpha$。显然这些信息向上传递时可以直接相加。

叶子节点内部的贡献显然为 $u\times s$。要求跨过非叶子节点左、右子树的贡献，由 $(\rm tag)$ 式，显然同一边子树中的 $P(a_i),Q(a_i,\alpha)$ 的系数分别相同，于是只需考虑 $u,v_\alpha$ 的系数。设左、右孩子的结构体分别为 $\{s_l,u_l,v_{l\alpha}\},\{s_r,u_r,v_{r\alpha}\}$，当前节点的深度为 $\alpha$，那么该节点的贡献为 $(u_l\times s_r+v_{r\alpha}\times s_l-v_{l\alpha}\times s_r)\times2$。在 0-1 Trie 的 DFS 过程中，我们可以算出答案。记值域上界为 $V$，则时间复杂度为 $O(n\log^2V)$，可以通过本题。
## AC 代码
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+4,M=998244353;
int n,m,len=1,cnt,ans,t[N*30][2],w[N*30];
struct E{
	int s,u,v[30];
} d[N];
//calc函数，省略
void add(int x){
	int o=1;
	for(int i=30,d;i--;o=t[o][d]){
		if(!t[o][d=x>>i&1])t[o][d]=++len;
	}
	if(!w[o])w[o]=++cnt;
	d[w[o]].s++;
	d[w[o]].u=(d[w[o]].u+calc(x))%M;
	for(int i=0;i<30;i++)d[w[o]].v[i]=(d[w[o]].v[i]+calc(x,i))%M;
}
E dfs(int o,int dep){
	if(!o)return{};
	if(w[o]){
		ans=(ans+ll(d[w[o]].s)*d[w[o]].u)%M;
		return d[w[o]];
	}
	E l=dfs(t[o][0],dep-1),r=dfs(t[o][1],dep-1);
	ans=(ans+(ll(l.u-l.v[dep])*r.s+ll(l.s)*r.v[dep]<<1))%M;
	(l.s+=r.s)%=M;
	(l.u+=r.u)%=M;
	for(int i=dep+1;i<30;i++)(l.v[i]+=r.v[i])%=M;
	return l;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1,x;i<=n;i++)cin>>x,add(x);
	dfs(1,29);
	cout<<(ans+M)%M;
}
```
