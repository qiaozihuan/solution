[题目链接](https://www.luogu.com.cn/problem/P13525)

## 解题思路
我们优先看到这道题的描述，其中一对分手的情侣可以看作为区间 $[L_{i},R_{i}]$。
> 不存在满足 $L_{i}<L_{j}<R_{i}<R_{j}$的情况。（$1\le i,j\le N$）

这样也就说明了这几对分手情侣所对应的区间之间是满足一个嵌套的关系，其中多个小区间都被包含在一个大区间内。这样的关系就会让我们十分自然地想到树的父节点与子节点的关系，所以我们就可以把题目中描述的情况看作是一个森林。
![](https://cdn.luogu.com.cn/upload/image_hosting/jyz0pqmu.png)
接下来我们继续看原本的题目条件，会发现这里让我们计算配对方式总数最棘手的麻烦就是“每个人都必须与不是自己原配的人配对”。

我们考虑使用容斥原理，也就是说先暂时忽略掉这一项条件，看有多少种匹配的方式，接下去再考虑如果强行让一对原本的情侣匹配时候的情况相加减。

我们可以从左至右考虑每一个女性 $R_i$，能和他匹配的男性就是根到原本伴侣 $L_{i}$ 的路径节点个数，比如说，上图中 $4$ 号的原本伴侣是 $3$ 号，那么可以和他匹配的就是 $1$、$2$、$3$ 号这三个人， 所以用公式化的语言来表示，一棵树里面所有女性的配对方案数共有 
$$\prod_{u\in T} dep(u)$$
然后再次把森林里每棵树的情况相加。

考虑完这一部分之后，再去考虑容斥原理，假设集合 $S$ 中的所有男女都必须和原本的伴侣配对，那么最终的答案就是 
$$\sum_{S\subseteq V} (-1)^{|S|} F(S)$$
其中 $F(S)$ 表示集合 $S$ 以外的所有人都合法配对的方案数。

我们发现，当 $S$ 中的所有人选择都已经固定的时候，那么对于剩下的情侣来说，就根本不需要考虑这一些 $S$ 中的人，所以把他们直接从树上删除就可以。

例如，对于下图中 $S = \{2\}$ 的情形而言，整张图就变成了这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/9wm7txm1.png)
神奇的是，我们发现对于一个满足 $u\not\in S$ 的女性 $u$，在她之前可以选择的合法方案的男性数量根到 $u$ 路径上不属于 $S$ 的节点数。

接下来我们来证明这个命题。首先我们会发现，对于这样一个女性 $R_{u}$ 来说，在她之前可以选择的男性符合以下三个条件：
- 不在集合 $S$ 中
- 没有被 $R_{u}$ 之前的女性匹配过
- $L_{x}<R_{u}$（注：因为不存在两对分手的情侣 $(i,j)$ 满足 $L_{i}<L_{j}<R_{i}<R_{j}$，故满足 $L_{x}<R_{u}$ 的男性 $L_{x}$ 一定不是 $R_{u}$ 的原配）
  
设 $A_u=\#\{x\notin S\mid L_x<R_u\}$，$B_u=\#\{x\notin S\mid R_{x}<R_u\}$，前一个集合表示在她之前的未被确定的男性个数，后一个表示了在她之前未被确定的女性个数， 所以说对于她而言，可以选择的男性数量就是 $A_{u}-B_{u}$。我们考虑将两个集合进行相减之后，还有哪些是满足条件的，发现当且仅当 $L_{x}<R_{u}<R_{x}$ 时，$L_{x}$ 是他可以选择男性。我们发现要满足这个条件，也就意味着区间 $[L_{x},R_{x}]$ 覆盖区间 $[L_{u},R_{u}]$ ，就对应着上图中的树上的祖先节点。

所以，
$$F(S)=\prod_{u\not\in S} A_{u}-B_{u}$$
不过我们考虑到集合 $S$ 还是有 $2^n$ 种情况，因此不能直接粗暴地枚举，而需要考虑一种非常巧妙的、能够直接把容斥和计算出来的工具。对于这样一个各子节点会相互影响的问题，我们只需要知道祖先节点中有多少个是会选入集合 $S$，以及当前节点 $u$ 是否会选入集合 $S$ 就可以转化这个问题了，所以就会自然而然地想到用树形 DP。

那么状态 $dp_{u,i}$ 就呼之欲出了，表示节点 $u$ 到根的路径上，不在集合 $S$ 中的节点共有 $i$ 个的容斥和。

我们不妨把问题分成两种情况考虑，第一种情况是 $u\in S$，那么集合 $S$ 中多了一个数，所以容斥的系数就要再乘以 $-1$，并且因为不在集合 $S$ 中的节点数量没有发生变化，所以这一部分的和为 
$$-\prod_{v\in son(u)} dp_{v,i}$$
 接下来考虑 $u\not\in S$ 的情况，照样是从子节点中进行转移，但是不再集合 $S$ 中的节点数量多了一个，并且根据上述的结论，女性 $R_u$ 可以选择的对象共有 $i +1$ 个所以这一部分的和为 
 $$(i+1)\prod_{v\in son(u)} dp_{v,i+1}$$
 所以，综上所述，转移方程就是 
 $$dp_{u,i}=(i+1)\prod_{v\in son(u)} dp_{v,i+1}-\prod_{v\in son(u)} dp_{v,i}$$
 其中，如果 $u$ 是一个只有一个节点的树，则 $dp_{u,0}=0$；如果 $u$ 是一个叶子节点，则 $dp_{u,i}=i$。
 
 那么状态的总数是 $O(N^2)$，转移时间复杂度最高也是 $O(N^2)$。
## 代码
[AC Submission](https://www.luogu.com.cn/record/290951689)
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 3000 + 10,mod = 1e9 + 7;
int t,n,m;
pair<int,int> a[maxn];
int rt[maxn];
int dp[maxn][maxn];
vector<int> son[maxn];

int f(int u,int i){
    if(son[u].size() == 0)    return i;
    if(dp[u][i] != -1)    return dp[u][i];
    int res1 = 1,res2 = 1;
    for(auto v: son[u]){
        res1 = (1LL * res1 * f(v,i + 1)) % mod;
        res2 = (1LL * res2 * f(v,i)) % mod;
    }
    dp[u][i] = (1LL * (i + 1) * res1 % mod - res2 + mod) % mod;
    return dp[u][i];
}

int main(){
	cin >> t;
	while(t --){
        int ans = 1;
        m = 0;
        for(int i = 1;i <= n;i ++){
            son[i].clear();
        }
        memset(dp,-1,sizeof(dp));
		cin >> n;
		for(int i = 1;i <= n;i ++){
			cin >> a[i].first >> a[i].second;
		}
        sort(a + 1,a + n + 1);
		stack<int> st;
		for(int i = 1;i <= n;i ++){
			while(!st.empty() && a[st.top()].second < a[i].first)	st.pop();
			if(st.empty())	rt[++ m] = i;
			else	son[st.top()].push_back(i);
            st.push(i);
		}
        for(int i = 1;i <= m;i ++){
            if(son[rt[i]].size() == 0)    ans = 0;
            else    ans = (1LL * ans * f(rt[i],0)) % mod;
        }
        cout << ans << endl;
	}
	return 0;
}
```
