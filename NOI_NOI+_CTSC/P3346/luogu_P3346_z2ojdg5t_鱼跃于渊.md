## 1.题意：

给定一棵 $n$ 个结点的无根树，其最多有 $20$ 个叶子结点，点权为一个不超过 $c$ 的数。一条路径经过的结点权值依次相连可以形成一个字符串。求树上所有路径形成的本质不同的字符串数量。

## 2.做法：

如果你想到这题求的就是本质不同的字符串数量的话，那么你肯定能想到使用 SAM，毕竟这是经典求法。

但是我们发现有一点很麻烦：如果我们随便钦定一个点为根结点的话，一条路径的两个端点可能出现在其 $lca$ 的不同子树中。显然 SAM 无法胜任。  

仔细思考可以发现一个结论：任意一条路径都可以在以某个叶子结点为根的树上不出现上述情况。又注意到这棵无根树最多有 $20$ 个叶子结点。  

这启示我们可以把以每个叶子节点为根的树插入 SAM 中，建出广义 SAM，再求本质不同的子串个数。 

于是这题就愉快地做完了。

## 3.代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e6+5,S=10;
struct SAM{
	SAM(){tot=0;new_node();}
	void init(){tot=0;new_node();}
	int tot,a[N],siz[N],len[N],link[N],t[S][N];
	int new_node(){
		tot++;
		a[tot]=siz[tot]=len[tot]=link[tot];
		for(int i=0;i<S;i++) t[i][tot]=0;
		return tot;
	}
	void operate(const int c,int u,int v,int p,int q){
		len[v]=len[p]+1;
		link[v]=link[q];
		link[q]=link[u]=v;
		for(;p&&t[c][p]==q;p=link[p]) t[c][p]=v;
		for(int i=0;i<S;i++) t[i][v]=t[i][q];
	}
	int insert(const int c,int last){
		if(t[c][last]){
			int p=last,q=t[c][last];
			if(len[p]+1==len[q]) last=q;
			else operate(c,N-1,last=new_node(),p,q);
			return last;
		}
		int p=last,q,u=new_node(),v;
		len[u]=len[p]+1;siz[u]=1;
		last=u;
		for(;p&&!t[c][p];p=link[p]) t[c][p]=u;
		if(!p) link[u]=1;
		else{
			q=t[c][p];
			if(len[p]+1==len[q]) link[u]=q;
			else operate(c,u,new_node(),p,q);
		}
        return last;
	}
	void calc(){
		int *tub = new int[N];
		for(int i=1;i<=tot;i++) tub[len[i]]++;
		for(int i=2;i<=tot;i++) tub[i]+=tub[i-1];
		for(int i=1;i<=tot;i++) a[tub[len[i]]--]=i;
		for(int i=tot;i>=1;i--) siz[link[a[i]]]+=siz[a[i]];
		delete [] tub;
	}
	int query(){
		int res=0;
		for(int i=2;i<=tot;i++)
			res+=len[i]-len[link[i]];
		return res;
	}
}sam;
int n,c,du[N],col[N];
vector <int> e[N];
void dfs(int u,int fa,int last){
    last=sam.insert(col[u],last);
    for(auto v:e[u])
        if(v!=fa) dfs(v,u,last);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>c;
    for(int i=1;i<=n;i++) cin>>col[i];
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v);du[u]++;
        e[v].push_back(u);du[v]++;
    }
    for(int i=1;i<=n;i++){
        if(du[i]>1) continue;
        dfs(i,0,1);
    }
    sam.calc();
    cout<<sam.query()<<'\n';
	return 0;
}
```
