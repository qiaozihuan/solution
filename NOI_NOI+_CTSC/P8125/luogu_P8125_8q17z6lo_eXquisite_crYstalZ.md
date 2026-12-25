> 题意：有一排 $1 \sim N$ 的炸弹，每个炸弹预计在 $t_i$ 秒爆炸，如果一个炸弹爆炸了，且它的右边没有挡板，它会让右边的炸弹在下一秒爆炸。你有 $D$ 个挡板，问合理分配挡板后 $T$ 秒及以前最少爆炸几个炸弹。

做这道题之前建议做一下 [AT_abc369_g](https://www.luogu.com.cn/problem/AT_abc369_g)。这两道题看起来完全不一样可是经过转化后是类似的题。

首先满足 $t_i \le T$ 的炸弹 $i$ 一定会爆炸，所以我们只需要计算有可能不爆炸的最多保住几个。

如果我们想保住一个炸弹 $i$，设 $i$ 左边最靠右的能导致 $i$ 被炸掉的炸弹编号为 $l_i$，那 $[l_i, i]$ 之间至少要放一个挡板才行。

首先先把 $l_i$ 预处理出来。显然可以使用单调栈，因为一个炸弹 $i$ 能炸掉的是一个区间 $[i, r_i]$，所以单调栈只需要满足 $i<j$ 则 $r_i>r_j$ 即可。

然后再看怎么转化成之前那道题。

首先我们发现任意 $[l_i, i]$ 和 $[l_j, j]$ 一旦相交一定是包含关系。如果 $l_i<l_j<i<j$，那么 $l_i$ 应该是 $l_j$ 才对嘛。

若 $[l_i, i]$ 包含 $[l_j, j]$，我们给 $i$ 到 $j$ 连一条边，这样会形成一棵树或者一个森林，满足如果将一个挡板放在一个孩子对应区间上，同时挡板也会落在它的所有祖先的区间内。建树同样可以用单调栈。

然后就变成选 $D$ 条不相交的链，让链长度之和最大。将树长链剖分并且排序之后选前 $D$ 条即可。

```cpp
#include <cstdio>
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>

using namespace std;

typedef long long LL;

const int N = 2000010;

int n, d, T;
int t[N], l[N];
int stk[N], top;
vector<int> e[N];
int fa[N], son[N], dep[N], maxdep[N];
int len[N], cnt;
int ans;

void add(int u, int v){
    e[u].push_back(v);
}

void dfs1(int u){
    maxdep[u] = 1;
    for(int v : e[u]){
        dep[v] = dep[u] + 1;
        dfs1(v);
        maxdep[u] = max(maxdep[u], maxdep[v] + 1);
        if(maxdep[v] > maxdep[son[u]]) son[u] = v;
    }
}

void dfs2(int u, int t){
    if(son[u]) dfs2(son[u], t);
    else len[++cnt] = dep[u] - dep[t] + 1;
    for(int v : e[u])
        if(v != son[u])
            dfs2(v, v);
}

int main(){
    scanf("%d%d%d", &n, &d, &T);
    for(int i = 1; i <= n; i++)
        scanf("%d", &t[i]);
    ans = n;
    for(int i = 1; i <= n; i++){
        if(t[i] <= T){
            while(top && i + T - t[i] >= stk[top] + T - t[stk[top]]) top--;
            // 一个炸弹如果比左边的炸弹炸得更远，那么左边的炸弹就没用了
            stk[++top] = i;
        }else{
            while(top && i > stk[top] + T - t[stk[top]]) top--;
            // 这个炸弹炸不到 i，那 i 右边的也炸不到，所以也没用了
            if(top) l[i] = stk[top];
            else ans--; // 就算不放挡板也不会炸
        }
    }
    top = 0;
	for(int i = n; i >= 1; i--){
		if(l[i] == 0) continue; // 排除掉一定不会爆炸的炸弹和一定会爆炸的炸弹
		while(top && l[i] < l[stk[top]]) top--; // 和之前的区间不相交，弹掉之前的区间
		if(top) add(stk[top], i), fa[i] = stk[top];
		stk[++top] = i;
	}
	for(int i = 1; i <= n; i++){
		if(l[i] != 0 && fa[i] == 0){ // 一棵树的根
            dfs1(i);
            dfs2(i, i);
		}
	}
	sort(len + 1, len + cnt + 1);
	for(int i = cnt; i >= max(1, cnt - d + 1); i--)
        ans -= len[i]; // 这条链上的炸弹都能保住
    printf("%d\n", ans);
    return 0;
}
```
