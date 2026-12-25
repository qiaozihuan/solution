虽然这题的标签里面只有树上启发式合并，但是对于这样的颜色计数问题，莫队也同样可以做的。

## 分析
题中所说“子树中的每种颜色的结点个数都相同”其实可以翻译为：**“颜色的出现次数”的种类数为 $1$**。通俗来说，如果我们把“一种颜色的出现次数”也看成另一种颜色 $C'$，那么只需要这种颜色 $C'$ 的种类数为 $1$，就代表“子树中的颜色只有这一种出现次数”的意思，当然也就是“子树中的每种颜色的结点个数都相同”的意思了。

干讲可能有点抽象，我们结合题中给的样例来看：

|节点编号|$1$|$2$|$3$|$4$|$5$|$6$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|颜色|$2$|$2$|$1$|$3$|$3$|$1$|

对于整棵树，也就是以 $1$ 为根的子树中，颜色 $1,2,3$ 均出现了两次，那么“颜色的出现次数”就只有一种，所以这是一棵颜色平衡树。

而对于以 $4$ 为根的子树，它包含节点 $4,5,6$，其中颜色 $1$ 出现 $1$ 次，颜色 $3$ 出现 $2$ 次，那么“颜色的出现次数”就有两种，所以这不是一棵颜色平衡树。

|节点编号|$1$|$2$|$3$|$4$|$5$|$6$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|子树中“颜色的出现次数”的种类数|$1$|$2$|$1$|$2$|$1$|$1$|

同理得出，编号为 $1,3,5,6$ 的 $4$ 个结点对应的子树，“颜色的出现次数”的种类数为 $1$，所以它们都是颜色平衡树。

这样，代码就很好写了。先 $\text{dfs}$ 一遍，把子树查询转化为 $\text{dfs}$ 序上的区间查询。开两个桶，`cnt[i]` 记录颜色 $i$ 的出现次数，`ccnt[i]` 记录“颜色出现次数为 $i$ ”的出现次数，然后把莫队的板子套上去就可以了。需要注意一下 `add` 和 `del` 函数中的一些细节。

时间复杂度：$O(n\sqrt n)$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 10;
inline int read(){
    int x = 0, neg = 1;
    char c = getchar();
    while(!isdigit(c)){
        if(c == '-') neg = -1;
        c = getchar();
    }
    while(isdigit(c)){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * neg;
}
int n, m, B, root, col[N], a[N], cnt[N], ccnt[N], ans, sum;
struct edge{
    int nex, to;
} e[N << 1];
int tot, head[N], siz[N], dfn[N], idx;
void add(int u, int v){
	e[++tot] = {head[u], v};
	head[u] = tot;
}
void dfs(int u, int f){
	siz[u] = 1;
    dfn[u] = ++idx;
    a[idx] = col[u];
	for(int i = head[u]; i; i = e[i].nex){
		int v = e[i].to;
		if(v == f) continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
}
struct dat{
	int l, r;
	bool operator < (const dat &A) const{
		if(l / B != A.l / B) return l < A.l;
		if((l / B) & 1) return r < A.r;
		else return r > A.r;
	}
} q[N];
void add(int x){
    if(cnt[x]){
        ccnt[cnt[x]]--;
        if(!ccnt[cnt[x]]) sum--;
    }
    cnt[x]++;
    if(!ccnt[cnt[x]]) sum++;
    ccnt[cnt[x]]++;
}
void del(int x){
    ccnt[cnt[x]]--;
    if(!ccnt[cnt[x]]) sum--;
    cnt[x]--;
    if(cnt[x]){
        if(!ccnt[cnt[x]]) sum++;
        ccnt[cnt[x]]++;
    }
}
int main(){
    n = read();
    B = (int)sqrt(n);
    for(int i = 1; i <= n; i++){
        col[i] = read();
        int f = read();
        if(!f){
            root = i;
            continue;
        }
        add(f, i), add(i, f);
    }
    dfs(root, 0);
    for(int i = 1; i <= n; i++) q[i] = {dfn[i], dfn[i] + siz[i] - 1};
    sort(q + 1, q + n + 1);
    int l = 1, r = 0;
    for(int i = 1; i <= n; i++){
        while(l > q[i].l) add(a[--l]);
        while(r < q[i].r) add(a[++r]);
        while(l < q[i].l) del(a[l++]);
        while(r > q[i].r) del(a[r--]);
        if(sum == 1) ans++;
    }
    printf("%d", ans);
    return 0;
}
```
