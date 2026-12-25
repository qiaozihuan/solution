特别提醒：这个题必须判重边！必须判！

### 思路：根号分治+暴力维护

我们考虑到每次修改，都要涉及与自己连边的点，因此我们自然想到对点的度数进行根号分治。

经典的小块暴力：我们在修改度数小于阈值 $B$ 的点时，可以直接把边都扫一遍，然后直接修改，这些点我们称为小点。

同样经典的大块特殊性质：度数大于 $B$ 的点只有 $\frac{m}{B}$ 个，因此我们可以维护这 $\frac{m}{B}$ 个点之间的关系。这些点我们称为大点。

具体维护方案：

- 修改小点，涉及小点：开 $6$ 个 multiset，维护这些边的边权，每次修改就通过找点找到边权，然后修改这条边存在的集合。

- 修改小点，涉及大点：每个大点开 $6$ 个 $multiset$ 维护每种颜色连接的点的编号和它们之间的边权，然后我们在找到的大点中修改编号和边权所在的集合。

- 修改大点：我们修改大点所在的集合时，只能对其他大点有影响，因此我们枚举其他大点，如果相连，则修改当前被修改的点及它们之间的边权在这个点所包含的集合中的位置。

时间复杂度 $O(B\log m+\frac{m}{B}\log m)$。

查询方案：
- 查询小点之间：直接从对应集合中找最小边权即可

- 查询与大点相连的边：枚举每个合法大点所对应的另一个集合，答案对这个集合中边权最小的边取 $\min$。

时间复杂度 $O(n/B)$。

取 $B=\sqrt m$ 时，总时间复杂度为 $O(q\sqrt m\log m)$，可以通过此题。

### 细节补充
一开始说到的重边问题，如果有多条重边可能在修改点的时候要全部移动，但是我们取最小的话一定有最优解，所以我们可以处理成对多条重边取最小。

### 源代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
#define mp make_pair
#define fi first
#define se second
using namespace std;

int n,m,q,ix[N],id[N];
map<int,int> g[N];
vector<int> gd[N],ik;
multiset<int> t[3][3];
multiset<int> in[N][3];
multiset<int> e[N][3];

signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		int lst=g[u][v];
		if(!lst){
			g[u][v]=w;
			g[v][u]=w;
		    t[0][0].insert(w);
	    }
	    else{
	    	g[u][v]=min(lst,w);
			g[v][u]=min(lst,w);
		    t[0][0].erase(t[0][0].find(lst));
		    t[0][0].insert(min(lst,w));
		}
	}
	int lim=sqrt(m);
	//cout<<lim;
	for(int i=1;i<=n;i++){
		if(g[i].size()>lim){
			id[i]=1;ik.push_back(i);
		}
	}
	for(int i=1;i<=n;i++){
		if(id[i]){
			for(auto k:g[i]){
				int j=k.fi,v=k.se;
				if(j>i&&id[j]||!id[j])t[0][0].erase(t[0][0].find(v));
				in[i][0].insert(j);
				e[i][0].insert(v);
				if(id[j])gd[i].push_back(j);
			}
		}
	}
	cin>>q;
    for(int x=1;x<=q;x++){
    	string s;int i;
    	cin>>s;
    	if(s[0]=='M'){
    		cin>>i;int to=s[4]-'A';
    		if(!id[i]){
    			for(auto k:g[i]){
    				int j=k.fi,v=k.se;
    				if(id[j]){
    					in[j][ix[i]].erase(in[j][ix[i]].find(i));
    					e[j][ix[i]].erase(e[j][ix[i]].find(v));
    					in[j][to].insert(i);
    					e[j][to].insert(v);
					}
    				if(!id[j]){
	    				int l1=min(ix[i],ix[j]),l2=max(ix[i],ix[j]);
	    				int l3=min(to,ix[j]),l4=max(to,ix[j]);
	    				t[l1][l2].erase(t[l1][l2].find(v));
						t[l3][l4].insert(v);
				    }
				}
			}
			if(id[i]){
				for(auto j:gd[i]){
					if(!id[j])continue;
					in[j][ix[i]].erase(in[j][ix[i]].find(i));
    				e[j][ix[i]].erase(e[j][ix[i]].find(g[i][j]));
    				in[j][to].insert(i);
    				e[j][to].insert(g[i][j]);
				}
			}
			ix[i]=to;
	    }
	    if(s[0]=='A'){
	    	int p1=s[3]-'A',p2=s[4]-'A',ans=1145141919810;
	    	if(t[p1][p2].size())ans=*t[p1][p2].begin();
	    	for(auto i:ik){
	    		if(ix[i]!=p1)continue;
	    		if(e[i][p2].size())ans=min(ans,*e[i][p2].begin());
			}
			for(auto i:ik){
	    		if(ix[i]!=p2)continue;
	    		if(e[i][p1].size())ans=min(ans,*e[i][p1].begin());
			}
			if(ans==1145141919810)cout<<"No Found!";
			else cout<<ans;
			cout<<"\n";
		}
	}
}

```
