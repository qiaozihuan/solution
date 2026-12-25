有更好的做法，可以问 @Yao_yx。

---

考虑在 Trie 上 dp。

定义关键节点为作为表示某个完整字符串的节点。

首先有结论：每次按 tab 只会在空串的时候按。

可以交换法简单证明。~~或者观察大样例输出~~

因为保证了字符串互不相同，题目转化为到达所有关键节点并且标记，然后回退到根。

此时操作变成：

- 向下走一步。
- 向上走一步。
- 当前节点是关键节点时标记，回到根。
- 关键节点回到根后跳回同一个关键节点。

可以 dp。

设 $f_u$ 表示当前在节点 $u$，标记完子树所有节点，最后回到根的最少步数。

设 $g_u$ 表示当前在节点 $u$，标记完子数所有节点，不回到根，**步数加最后节点的深度的最小值**，这是为了方便转移。

对于 $u$ 的儿子 $v$：

如果不是最后一个节点，则需要回到 $u$。

步数要么执行 $f_v$ 后从根回来，要么执行 $g_v$ 然后跳父亲回来。写出来就是：

$$
\min(1+g_v-dep_u,1+f_v+dep_u)
$$

如果是最后一个节点，则不需要回来，对 $f_u$ 贡献 $1+f_v$，对 $g_u$ 贡献 $1+g_v$。

初始状态是简单的。直接转移就是 $O(n)$。

记录一下转移位置，倒着搜索一下就做完了。

具体地，设 $\operatorname{out}(u,0/1)$ 表示从 $u$ 开始，最后是否需要回到根的输出。然后分情况递归到 $\operatorname{out}(v,0/1)$ 即可。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=1e6+5,inf=1e9;
int n,tr[MAXN][26],tot,hav[MAXN];
inline void add(string S){
	int now=0;
	for(int i=0;i<S.size();i++){
		int k=S[i]-'a';
		if(!tr[now][k])tr[now][k]=++tot;
		now=tr[now][k];
	}
	hav[now]=1;
}
int f[MAXN],g[MAXN],dep[MAXN],pl1[MAXN],pl2[MAXN],fa[MAXN],fe[MAXN];//f g
void dfs(int u){
	vector<int>bk,nb1,nb2,Son;
	for(int k=0;k<26;k++)if(tr[u][k]){
		int v=tr[u][k];
		dep[v]=dep[u]+1;fa[v]=u;fe[v]=(k+'a');
		dfs(v);Son.push_back(v);
	}
	if(hav[u]){
		if(Son.empty()){
			f[u]=1,g[u]=2+dep[u];
			return ;
		}
		else{
			f[u]=g[u]=2;
		}
	}
	bk.resize(Son.size());
	nb1.resize(Son.size());
	nb2.resize(Son.size());
	int sum=0;
	for(int i=0;i<Son.size();i++){
		int v=Son[i];
		bk[i]=min(1+g[v]-dep[u],1+f[v]+dep[u]);
		nb1[i]=1+f[v];nb2[i]=1+g[v];
		sum+=bk[i];
	}
	int mn1=inf,mn2=inf;
	for(int i=0;i<Son.size();i++){
		if(mn1>sum-bk[i]+nb1[i]){
			pl1[u]=Son[i];
			mn1=sum-bk[i]+nb1[i];
		}
		if(mn2>sum-bk[i]+nb2[i]){
			pl2[u]=Son[i];
			mn2=sum-bk[i]+nb2[i];
		}
	}
	f[u]+=mn1,g[u]+=mn2;
}
int output(int u,int nd){
    vector<int>Son;
    for(int k=0;k<26;k++)if(tr[u][k])Son.push_back(tr[u][k]);
	if(nd==0){
		int guan=pl1[u];
		if(hav[u]){
			if(Son.empty()){
				cout<<"E";return 0;
			}else{
				cout<<"ET";
			}
		}
        for(int v:Son)if(v!=guan){
			cout<<(char)fe[v];
			if(1+g[v]-dep[u]<1+f[v]+dep[u]){
				int now=output(v,1);
				while(now!=u)cout<<'B',now=fa[now];
			}else{
				output(v,0);
				vector<char>del;int x=u;
				while(x)del.push_back(fe[x]),x=fa[x];
				reverse(del.begin(),del.end());
				for(char c:del)cout<<c;
			}
		}
		cout<<(char)fe[guan];
		output(guan,0);
		return 0;
	}else{
		int guan=pl2[u];
		if(hav[u]){
			if(Son.empty()){
				cout<<"ET";return u;
			}else{
				cout<<"ET";
			}
		}
        for(int v:Son)if(v!=guan){
			cout<<(char)fe[v];
			if(1+g[v]-dep[u]<1+f[v]+dep[u]){
				int now=output(v,1);
				while(now!=u)cout<<'B',now=fa[now];
			}else{
				output(v,0);
				vector<char>del;int x=u;
				while(x)del.push_back(fe[x]),x=fa[x];
				reverse(del.begin(),del.end());
				for(char c:del)cout<<c;
			}
		}
		cout<<(char)fe[guan];
		return output(guan,1);
	}
}
signed main(){
    cin.tie(0);
    cout.tie(0);
    ios::sync_with_stdio(false);
    cin>>n;
    for(int i=1;i<=n;i++){
    	string S;cin>>S;
    	add(S);
    }
    dfs(0);
    cout<<f[0]<<"\n";
    output(0,0);
}
```
