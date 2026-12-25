回忆同构的定义：对于两个树 $T_1$ 和 $T_2$，如果能够把树 $T_1$ 的所有点重新标号，使得树 $T_1$ 和树 $T_2$ 完全相同，那么这两个树是同构的。

这说明我们需要一种不论怎么换掉树根都不会变的东西——重心。

于是先求出树的重心，将重心作为这课树的根。

接下来需要判断相等，使用以下哈希方式：

- 叶子节点表示为 `()`
- 对于非叶子节点，将其所有子树的字符串表示拼接，外面再套一层括号。

考虑到可能有多个重心，需要把所有重心的哈希值均记下来。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=55;
int m,n;
vector<int> adj[N];
int sz[N],sub[N];
vector<int> cen;

void subtree(int u,int pa){
	sz[u]=1,sub[u]=0;
	for(int v:adj[u])
		if(v!=pa){
			subtree(v,u);
			sz[u]+=sz[v];
			sub[u]=max(sub[u],sz[v]);
		}
	sub[u]=max(sub[u],n-sz[u]);
	if(sub[u]<=n/2) cen.push_back(u);
}

string hashing(int u,int pa){
	vector<string> suh;
	for(int v:adj[u])
		if(v!=pa)
			suh.push_back(hashing(v,u));
	sort(suh.begin(),suh.end());
	string res="(";
	for(string s:suh) res+=s;
	res+=")";
	return res;
}

vector<string> tree[N];

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	cin >> m;
	for(int t=1;t<=m;t++){
		cin >> n;
		for(int i=1;i<=n;i++) adj[i].clear();
		cen.clear();
		for(int u=1;u<=n;u++){
			int v;
			cin >> v;
			if(v){
				adj[u].push_back(v);
				adj[v].push_back(u);
			}
		}
		subtree(1,0);
		for(int i:cen) tree[t].push_back(hashing(i,0));
		sort(tree[t].begin(),tree[t].end());
	}
	
	for(int i=1;i<=m;i++){
		int res=i;
		for(int j=1;j<i;j++){
			bool flag=false;
			for(string h1:tree[i]){
				for(string h2:tree[j])
					if(h1==h2){
						flag=true;
						break;
					}
				if(flag) break;
			}
			if(flag){
				res=j;
				break;
			}
		}
		cout << res << "\n";
	}
	return 0;
}
```
