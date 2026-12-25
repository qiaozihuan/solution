## 题面解释：
对于一颗二叉树，先序遍历时输出每个点左子树大小（叶子节点除外），得到一个序列（序列第 $1$ 个表示点数）。二叉树与序列一一对应，序列大小按字典序排列，求出一个合法序列中比给定序列大的最小序列。
## 思路分析：
首先既然是一棵树了，不妨先把树建出来。递归时传递子树大小，由于序列是先序遍历给出的，我们直接先序遍历即可非常方便。设 $a$ 为序列当前到哪一项，$sz_{ls}=a,sz_{rs}=sz_u-a-1$，非常显然。

然后开始修改这颗树。首先有点数相同时，每个非叶子节点都只有右儿子的树字典序最小，对应序列全为 $0$，定义这种树为**右链**。对于每个点，增大右儿子优于增大左儿子优于增大本身，依次考虑是否可行。

- 增大右儿子，左儿子不能变，右儿子直接往下递归。这里要求有右儿子。
- 增大左儿子，左儿子往下递归，那么字典序已经变大了，右儿子越小越好，直接将右儿子变为右链。这里要求有左儿子。
- 增大自身，最少也得 $+1$，即将左子树大小增加 $1$，那么右子树大小减少 $1$，这时左右儿子都越小越好，都改为右链。这里要求有右儿子，同时若没有左儿子则新建一个点为左儿子。

如果所有情况都不合法，则将点数增加 $1$，即变为 $n+1$ 的右链。

实现方面，由于 $m$ 个点的右链就是 $m-1$ 个 $0$，直接打标记代表是否被改为右链即可。最后先序遍历改完的数输出即可。

时间复杂度 $O(n)$，不理解数据范围，如果复杂度算错欢迎指出。
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e3+10;
int n,tot,cnt,a[N],sz[N],ls[N],rs[N];
bool bk[N];
void build(int u,int w){
 	sz[u]=w;if(w==1)return;
	int l=a[++cnt],r=w-l-1;
	if(l)ls[u]=++tot,build(tot,l);
	if(r)rs[u]=++tot,build(tot,r);
}
bool dfs(int u){
	if(rs[u]&&dfs(rs[u]))return 1;
	if(ls[u]&&dfs(ls[u])){bk[rs[u]]=1;return 1;}
	if(rs[u]){if(!ls[u])ls[u]=++tot;sz[ls[u]]++,sz[rs[u]]--;bk[ls[u]]=bk[rs[u]]=1;return 1;}
	return 0;
}
void print(int u){
	if(sz[u]<=1)return;
	if(bk[u])for(int i=1;i<sz[u];i++)cout<<"0 ";
	else cout<<sz[ls[u]]<<' ',print(ls[u]),print(rs[u]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
    cin>>n;int i=0;
	while(cin>>a[++i]);
	build(tot=1,n);
	if(dfs(1))cout<<n<<' ',print(1);
	else{
		cout<<n+1<<' ';
		for(int i=1;i<=n;i++)cout<<"0 ";
	}
	return 0;
}
```
完结撒花！！！
