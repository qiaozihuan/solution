两年前一点也不会的。现在会了就留题解权当纪念吧。

---

套路地对每个点维护其儿子的信息。父亲单独处理。

至于怎么维护单点修改/全局加一/全局异或和？考虑对于每个点为其所有儿子建立**低位到高位**的 01 Trie，然后全局加一相当于如下过程：

+ 从 Trie 树的根开始 dfs。
+ 对于当前点的 $0$ 儿子，考虑**在这一位加一**，即将其存到 $1$ 儿子上。
+ 对于当前点的 $1$ 儿子，考虑**加一后会进位**，故将其存到 $0$ 儿子上，并**递归处理为这个 $0$ 儿子子树加一**。
+ 注意到上述过程仅涉及**交换儿子，改变 Trie 树形态**，不涉及**新建/删除节点**。

然后单点修改暴力做，全局异或和套路地拆位，对于每个二进制位维护 Trie 树中**有多少这一位为 0/1 的数**。注意到全局加一操作时要**动态修改维护的信息**。这时考虑换一个点的 0/1 儿子时发生了什么（这个子树产生的**这一位的 0/1 贡献**互换了）。而这个贡献就是**它的 0/1 儿子分别的子树大小**，随便维护即可。

代码不难写。注意叶子节点不用维护儿子信息，根节点不在我们维护的范畴（即 $a_1$ 不在 Trie 树上）要分开维护。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

int n,m,a[N],fa[N],pos[N];
int rt[N],C[2][40 * N],F[40 * N],S[2][20][N],T[40 * N],tot;
vector<int> G[N];

int ins(int x,int u){
	int p = rt[u];
	for(int i = 0,j;i < 20;++i){
		if(!C[j = x >> i & 1][p]) F[C[j][p] = ++tot] = p;
		++T[p = C[j][p]],++S[j][i][u];
	}
	return p;
}

void ers(int p,int u){
	for(int i = 19;~i;--i)
		--S[p == C[1][F[p]]][i][u],--T[p],p = F[p];
}

void add(int u){
	T[0] = 0; 
	for(int i = 0,p = rt[u];p && i < 20;++i)
		S[0][i][u] += T[C[1][p]] - T[C[0][p]],
		S[1][i][u] += T[C[0][p]] - T[C[1][p]],
		swap(C[0][p],C[1][p]),p = C[0][p];
}

int ask(int p,int s = 0){
	for(int i = 19;~i;--i)
		s |= (p == C[1][F[p]]) << i,p = F[p];
	return s;
}

int qry(int u,int s = 0){
	for(int i = 0;i < 20;++i)
		s |= (S[1][i][u] & 1) << i;
	return s;
}

void dfs(int u,int ft){
	if(!ft || G[u].size() != 1) rt[u] = ++tot;
	for(int v : G[u]) if(v != ft)
		pos[v] = ins(a[v],fa[v] = u),dfs(v,u);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1,u,v;i < n;++i)
		scanf("%d%d",&u,&v),
		G[u].push_back(v),G[v].push_back(u);
	for(int i = 1;i <= n;++i) scanf("%d",a + i);
	dfs(1,0);
	for(int o,p,x;m--;){
		scanf("%d%d",&o,&p);
		if(o == 1){
			if(rt[p]) add(p);
			if(x = fa[p]){
				if(x == 1) ++a[1];
				else {
					a[x] = ask(pos[x]) + 1;
					ers(pos[x],fa[x]);
					pos[x] = ins(a[x],fa[x]);
				}
			}
		} else if(o == 2){
			scanf("%d",&x);
			if(p == 1) a[1] -= x;
			else {
				a[p] = ask(pos[p]) - x;
				ers(pos[p],fa[p]);
				pos[p] = ins(a[p],fa[p]);
			}
		} else {
			int s = rt[p] ? qry(p) : 0;
			if(p == 1 || fa[p] == 1) printf("%d\n",s ^ a[fa[p]]);
			else printf("%d\n",s ^ ask(pos[fa[p]]));
		}
	}
	return 0;
}
```
