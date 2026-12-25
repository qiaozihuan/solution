## 思路
首先发现当人与人之间的关系形成环的时候可以发现他们所在的连通块的中的所有人都能确定有电脑，因为这种情况下说明这个连通块中有 $k$ 个人的同时有 $k$ 个电脑。

然后根据观察发现就算这个连通块里有人的电脑坏了也不影响其他人有电脑，但是对于一个树形的连通块 ，我们可以分两种情况讨论一下：
- $n=2$ 则我们一定能确定另一个人没有电脑 。
- $n>2$ 则我们仍然不能确定这个连通块中哪一个人没有电脑 。

所以我们可以将删除的一个点对应到一个新的点上面去。

那么我们只需要维护一个并查集并记录每一个连通块是否有环就行了。
## 代码
::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=13e5+5;//注意数组开大一点，因为可能要新建很多的点
char op;
int n,m,cnt;
int fa[N],siz[N],ph[N],dy[N];
int find(int x){return fa[x]==x?fa[x]:fa[x]=find(fa[x]);}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;cnt=n;
	for(int i=1;i<=n;i++){
		dy[i]=fa[i]=i;
		siz[i]=1;
	}
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>op;
		if(op=='?'){
			cin>>u;
			if(ph[find(dy[u])]) cout<<"1";
			else if(siz[find(dy[u])]>=2) cout<<"?";
			else cout<<"0";
		}
		else if(op=='+'){
			cin>>u>>v;
			u=find(dy[u]);
			v=find(dy[v]);
			if(u==v) ph[u]=1;
			else{
				fa[u]=v;
				siz[v]+=siz[u];
				ph[v]=max(ph[u],ph[v]); 
			}
		}
		else if(op=='-'){
			cin>>u;
			siz[find(dy[u])]--;
			dy[u]=++cnt;
			fa[cnt]=cnt;siz[cnt]=1;
		}
	}
}
```
::::
