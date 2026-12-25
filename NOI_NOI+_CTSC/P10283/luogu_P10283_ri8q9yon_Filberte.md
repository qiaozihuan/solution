看到二进制，再看到前缀，不难想到 0-1 trie，在树上解决此题。题意转化为给定一棵二叉树，有一些点上有标记，每次可以把一个标记把一个标记下移到其儿子节点，要使得任意一个标记所在子树内只存在它自己这个标记的最小次数。

这类问题无非就是贪心或者动态规划，贪心比较好想（也比较好写），先考虑贪心。手玩一下发现自底向上把每个标记放到合法的位置，这个策略肯定是最优的。

维护一个数组 $f_u$ 表示目前已有的标记都放好了，若再往 $u$ 放一个标记，最少需要多少操作可以把它变成合法状态。这棵树中，所有叶节点必然都是已经有标记的，否则创建这个无标记的叶节点没有任何意义。所以若 $u$ 为叶节点，则 $f_u = 2$，把本来有的标记和新的标记分别移到左儿子和右儿子即可。若 $u$ 只有左儿子或右儿子，那么直接把当前比较移动到空的那一侧即可，$f_u = 1$。剩下的情况，说明这个点左子树和右子树都有标记了，那么往哪一侧下移就取决于哪一侧操作数少， $f_u = \min(f_{lc},f_{rc}) + 1$。

先把字典树建出来，在树上处理标记。到达一个节点，应该先处理其儿子的标记。若当前点 $u$ 有标记，先用 $f_u$ 更新答案，再维护 $f_u$ 即可。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 2e6 + 100; 
const int inf = 1e9;
int n, cnod = 1, res, ch[N][2];
int f[N], ed[N];
void upd(int u){
    f[u] = min(f[ch[u][0]], f[ch[u][1]]) + 1;
	if((!ch[u][0] && ch[u][1]) || (!ch[u][1] && ch[u][0])) f[u] = min(f[u], 1);
	if(!ch[u][0] && !ch[u][1]) f[u] = min(f[u], 2);
}
inline void add(int u){
	if(!ch[u][0] && !ch[u][1]){
        ch[u][0] = ++cnod, ch[u][1] = ++cnod;
        f[ch[u][0]] = f[ch[u][1]] = 2;
        upd(u);
        return ;
    } 
	if(!ch[u][0]){
        ch[u][0] = ++cnod;
        f[ch[u][0]] = 2;
        upd(u);
        return ;
    }
    if(!ch[u][1]){
        ch[u][1] = ++cnod;
        f[ch[u][1]] = 2;
        upd(u);
        return ;
    }
	if(f[ch[u][0]] <= f[ch[u][1]]) add(ch[u][0]);
	else add(ch[u][1]);
	upd(u);
}
inline void dfs(int u){
	if(ch[u][0]) dfs(ch[u][0]);
    if(ch[u][1]) dfs(ch[u][1]);
	if(ed[u] && !ch[u][0] && !ch[u][1]) ed[u]--;
	upd(u);
	for(int _t = 1;_t <= ed[u];_t++) res += f[u], add(u);
}
char s[N];
void ins(){
    int len = strlen(s + 1);
    int u = 1;
    for(int j = 1; j <= len; ++j){
        int v = s[j] - '0';
        if(!ch[u][v]) ch[u][v] = ++cnod;
        u = ch[u][v];
    }
    ++ed[u];
}
int main(){
    scanf("%d",&n);
	for(int i = 1; i <= n; ++i){
		scanf("%s", s + 1);
        ins();
	}
    f[0] = inf;
	dfs(1);
	printf("%d\n",res);
	return 0;
}
```
